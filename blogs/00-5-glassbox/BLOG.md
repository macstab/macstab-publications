<!-- DEEP DIVE (EN). Companion of BLOG.medium.md, which links here.
     Medium topics (max 5): Java · Compilers · Software Testing · JVM · Software Engineering.
     No tables, so the file can be pasted into Medium unchanged (gist → markdowntomedium.com).
     Images use relative paths (images/…). -->

# Four Bits in a Class File: How GlassBox Lets Tests Call Private Code Without Reflection — and Proves It Never Ships

*A deep dive into javac, the class file format, JVM linking, virtual dispatch after JEP 181, javac plugins, Maven’s lifecycle and the compilers inside four IDEs.*

![GlassBox — test private code directly](images/header.png)

---

## Part I — The catch, in two minutes

Here is a private method:

```java
public class PriceCalculator {

    @GlassBox("discount rules are tested in isolation")
    private BigDecimal applyDiscount(BigDecimal price, RateKey key) {
        BigDecimal rate = "CHF".equals(key.currency) ? new BigDecimal("0.85") : new BigDecimal("0.9");
        return price.multiply(rate).setScale(2, RoundingMode.HALF_UP);
    }
}
```

Here is its test:

```java
@Test
void swissFrancsGetTheirOwnRate() {
    assertEquals(new BigDecimal("8.50"),
                 calculator.applyDiscount(BigDecimal.TEN, new PriceCalculator.RateKey("CHF")));
}
```

That compiles. It runs. Your IDE completes `applyDiscount` and shows no error. If someone renames the method, the test fails **at compile time, on that line**. And the jar you publish is byte-identical to the jar you would have built without any of this: `applyDiscount` is still `private` there, and the build checks it on every run.

The same works for code you do not own. A library’s private retry counter, opened for one test class only:

```java
class CheckoutTest {
    @GlassBoxFor(fields = "retries", reason = "retry rules")
    private final PaymentClient payments = new PaymentClient(failingGateway);

    @Test
    void stopsAfterTheConfiguredRetries() {
        payments.retries = 1;   // private in payments-4.2.jar
        ...
    }
}
```

When the library renames that field in its next release, you do not get a `NoSuchFieldException` in CI on Monday. You get a compile error before a single test runs.

Setup is one plugin and one dependency:

```kotlin
plugins { java; id("com.macstab.glassbox") version "1.1.0" }
dependencies {
    compileOnly("com.macstab.glassbox:glassbox-annotation:1.1.0")
    testImplementation("com.macstab.glassbox:glassbox-api:1.1.0")   // only for @GlassBoxFor
}
```

Maven uses `glassbox-maven-plugin` with `<extensions>true</extensions>`. The *why* (why “we don’t test private methods” is a slogan, and why reflection into libraries is a time bomb) is in the companion article. This one is the *how*, down to the bytes, including every trap we hit on the way.

---

## Part II — Who decides what “private” means?

To open a private member for tests only, you first have to know exactly **who enforces `private`**. There are two enforcers, and neither of them reads your source code the way you think.

### 1. javac, at compile time

JLS §6.6 defines accessibility. When javac compiles `calculator.applyDiscount(...)` in `PriceCalculatorTest`, it needs a symbol for `PriceCalculator.applyDiscount`. That symbol comes from one of two places:

- If `PriceCalculator.java` is part of the same compilation, javac builds the symbol from the source.
- If it is not, javac finds `PriceCalculator.class` on the classpath, and its `ClassReader` builds the symbol **from the class file**, including the modifiers, which it takes from the `access_flags` of the `method_info` structure.

Test compilation is always the second case. `compileTestJava` (Gradle) and `testCompile` (Maven) compile `src/test/java` against the *compiled* main classes. javac never sees `PriceCalculator.java` during test compilation. It sees bytes.

**This is the observation the whole design rests on.** If the class file that test compilation reads says `ACC_PUBLIC`, javac’s JLS §6.6 check passes, and from then on everything is ordinary Java: overload resolution, generics, type inference, checked exceptions, all of it.

There is one subtlety. For a **nested** class, javac does not take the access from the nested class’s own `access_flags`. It takes it from the `InnerClasses` attribute (JVMS §4.7.6). The reason is historical: before Java 11, a `private static class RateKey` was compiled to a top-level class file `PriceCalculator$RateKey.class` with package access, because the JVM had no notion of nested privacy. The real, source-level modifier survives only in `InnerClasses`. And that attribute is not stored once. It is repeated in the outer class, in the nested class itself, in every sibling, and in **every class file that refers to the nested type**. Widen it in one place and javac may still read `private` from another class file it happened to load first.

### 2. The JVM, at link time

The second enforcer runs when the test executes. When `PriceCalculatorTest` first executes its `invokevirtual PriceCalculator.applyDiscount(...)`, the JVM resolves the method reference (JVMS §5.4.3.3) and then applies access control (JVMS §5.4.4): a method is accessible if it is `public`, or `protected` with the right relationship, or package-private in the same runtime package, or `private` and the two classes are **nestmates** (Java 11+, JEP 181).

A test class is not a nestmate of the class under test. If the JVM loads the original `PriceCalculator.class`, linking fails with `IllegalAccessError`, even though javac was happy. That is exactly what you see when an IDE compiles the tests itself and then runs them against its own output: the compile-time and run-time views disagree.

So the requirement is precise: **test compilation and test execution must both see the same class files, with widened `access_flags`. Nothing else may see them.**

---

## Part III — Rewriting the class file, and nothing else

![What GlassBox rewrites in a class file, and what it leaves byte-identical.](images/gb-03-classfile.png)
*Only access flags change. The constant pool, the code and the stack map frames are copied verbatim.*

### The rewriter

The core of GlassBox is a hundred lines of ASM. Shortened:

```java
public static byte[] rewrite(byte[] bytes, Plan plan) {
    ClassReader reader = new ClassReader(bytes);
    ClassWriter writer = new ClassWriter(reader, 0);          // no COMPUTE_FRAMES, no COMPUTE_MAXS
    reader.accept(new AccessVisitor(writer, plan), 0);
    return writer.toByteArray();
}

// in AccessVisitor
@Override
public MethodVisitor visitMethod(int access, String name, String descriptor,
                                 String signature, String[] exceptions) {
    int newAccess = plan.method(new Plan.MemberKey(className, name, descriptor))
        .map(change -> change.target().applyTo(access))
        .orElse(access);
    return super.visitMethod(newAccess, name, descriptor, signature, exceptions);
}
```

Fields, the class header, `InnerClasses` entries and `PermittedSubclasses` get the same treatment. Two decisions here matter more than they look.

**`new ClassWriter(reader, 0)`.** Passing the reader to the writer turns on ASM’s copy optimization: the writer starts with the reader’s constant pool, and a method whose visitor chain passes through unchanged has its `Code` attribute copied as a raw byte block instead of being decoded and re-encoded. GlassBox never touches an instruction, so every `Code` attribute, every `StackMapTable`, every `LineNumberTable` stays byte for byte identical.

**No `COMPUTE_FRAMES`.** Recomputing stack map frames sounds harmless and is not. To merge two frames, ASM must know the common superclass of two types, and its default `getCommonSuperClass` *loads classes* to find out. In a build tool that means class loading in the wrong class loader, nondeterminism, and frames that can differ from what javac emitted. Since access flags have no influence on frames, there is nothing to recompute. Not recomputing is both faster and provably neutral.

Class files that contain no planned element are not even parsed. They are copied as files. That is why the transformation handles 10,000 classes in under two seconds, and why the task is cacheable in Gradle’s build cache.

### What “opening” means per element

The JVMS constrains what flags are legal where, so “make it public” is not one rule but a dozen:

- **Top-level types** can only be `public` or package-private (JVMS §4.1). Opening one as `PROTECTED` is rejected with `GB0103`.
- **Nested types**: the nested class’s own flags *and* every `InnerClasses` entry for it, in every class file of the output. `NestHost` and `NestMembers` (JEP 181) are left alone; nestmate relationships do not change. A nested type is reachable only where its enclosing types are: a public `Inner` in a package-private `Outer` is still usable from same-package tests only.
- **Fields**: only the visibility bits. `final` and `static` stay, and so does a `ConstantValue` attribute.
- **Record components**: the private backing field becomes public. The accessor was public already.
- **Private interface methods**: interface methods may only be `public` or `private` (JVMS §4.6), so an opened private interface method always becomes `ACC_PUBLIC`. A non-abstract public instance method in an interface *is* a default method. That has consequences for dispatch, which we come back to below.
- **Sealed types with `unseal = true`**: the `PermittedSubclasses` attribute is dropped in the copy. Both javac (at compile time) and the JVM (at class load, `IncompatibleClassChangeError`) read that attribute, so dropping it is what allows a test to declare `class FakeShape implements Shape`. The published class stays sealed. Tests that `switch` over the type then need a `default` branch, because exhaustiveness no longer holds.
- **Multi-release jars**: copies under `META-INF/versions/<n>/` are rewritten with the same plan as their base class.

And some things are never opened, with a compile-time error rather than a silent skip:

- **Enum constructors** (JLS §8.9: an enum class has no instances other than its constants),
- **local and anonymous classes** (they have no stable name to refer to),
- **synthetic members, bridges and lambda bodies** (`lambda$price$0` is not API, not even private API),
- `<clinit>` and `package-info`.

### A trap: compile-time constants

```java
@GlassBox private static final int MAX_RETRIES = 3;
```

This is a constant variable (JLS §4.12.4). javac inlines its value at every use site (JLS §13.1), so production code never reads the field at runtime. Opening it lets a test *name* `MAX_RETRIES`; it does not let a test *change* behaviour, and no amount of bytecode rewriting can. GlassBox documents this instead of pretending otherwise.

### A trap: implicit constructors

`@GlassBox` on a class does not open its implicit default constructor, or a record’s implicit canonical constructor. Those are not written in your source, so “open the type” silently widening a constructor would be a surprise. The javac plugin tells you (`GB0111`), and `constructors = true` opts in.

---

## Part IV — Two directories, and who gets which

![One compilation, two class directories. Only tests see the opened one.](images/gb-01-two-worlds.png)
*The compiler output is what ships. The opened copy exists only for test compilation and test execution.*

The rewritten classes go to `build/glassbox/classes/main` (Gradle) or `target/glassbox-classes` (Maven). That directory is **never an output of the main source set**. This was a deliberate rejection of the obvious alternative, rewriting in place and restoring afterwards: an aborted build would leave widened classes in `build/classes`, and the next `jar` task would ship them.

### Gradle

The Gradle plugin registers `glassboxPolicy` (before compilation), `glassboxClasses` (after `compileJava`), `glassboxScan<Suite>` and `glassboxLibraries<Suite>` (before test compilation) and `verifyGlassBoxNoLeak` (a dependency of `check` and of every `publish*` task).

Then it rewires exactly two task types per configured suite (`suites`, default `["test"]`): the suite’s `JavaCompile` and its `Test` task. On their classpaths, the opened directory replaces the main class directories and the main jar; main resources stay. `jacoco<Suite>Report` and `jacoco<Suite>CoverageVerification` are pointed at the opened bytes as well, because JaCoCo matches execution data to class files by a CRC64 of the class bytes, and the tests executed the opened ones.

Everything else, `jar`, sources and javadoc jars, publications, other projects depending on this one, keeps the compiler output. A downstream module in a multi-module build compiles against the upstream module’s *original* classes; the `gradle-multimodule` example has a test that asserts the upstream member is still `private` from there.

During an IntelliJ Gradle sync (`idea.sync.active=true`), the suites get the plain classpath. If they did not, IntelliJ would index the opened copy, and *Go to Declaration* from a test would open a decompiled class file instead of your source.

### Maven

Maven was much harder, and the reason is instructive. Maven derives the test classpath from one property:

```
MavenProject.getTestClasspathElements() = target/test-classes, ${project.build.outputDirectory}, <dependencies>
```

`maven-compiler-plugin:testCompile` receives that list through a read-only parameter, and Surefire and Failsafe build their classpaths from the same model. The design document lists seven options. Each failure is a lesson about Maven:

- **Configure Surefire’s `classesDirectory`**: covers the test run but not test compilation.
- **Override `classpathElements` of `testCompile`**: it is read-only.
- **Add the opened directory as an extra dependency**: `target/classes` stays first on the classpath, and javac takes the first class it finds.
- **Swap `outputDirectory` in `process-classes`, restore it in `prepare-package`**: after `mvn test-compile` the lifecycle never reaches `prepare-package`, the reactor keeps the swapped value, and downstream modules compile against opened classes. A leak.
- **Swap the contents of `target/classes`**: an interrupted build leaves opened classes there. A leak.
- **Disable `default-testCompile` and compile tests in a GlassBox goal**: works, but re-implements the compiler plugin.
- **Swap `outputDirectory` per mojo execution from a build extension**: chosen.

![Maven: the output directory is switched for single mojo executions and always restored.](images/gb-07-maven-switch.png)
*An `ExecutionListener` swaps the output directory around exactly six goals, and restores it on success, failure and skip.*

`GlassBoxExtension` (hence `<extensions>true</extensions>`) wraps the session’s `ExecutionListener` in an `OutputDirectorySwitch`. `mojoStarted` fires *before* Maven configures the mojo, so expressions such as `${project.build.outputDirectory}` and `${project.testClasspathElements}` already resolve to the opened copy. For `testCompile`, `surefire:test`, `failsafe:integration-test` and the three JaCoCo report goals, the listener sets the output directory to `target/glassbox-classes` and swaps the `File` of each opened dependency artifact for its copy. `mojoSucceeded`, `mojoFailed` and `mojoSkipped` all restore. The saved state lives in an `IdentityHashMap<MojoExecution, …>` on the listener instance, not in statics, so `mvn -T 4` builds do not share it.

The result: `jar`, `install`, `deploy`, the `test-jar` and every other reactor module see `target/classes`, *even when the build dies in the middle of a test*. The invoker tests run this on Maven 3.9 and Maven 4.0.0-rc-7, including a `reactor` test that runs `test-compile` and then `verify` over two modules and asserts that the downstream module still sees `private`.

---

## Part V — The javac plugin: narrowing what was widened

Widening flags in a copy has an obvious problem: it is all or nothing. Once `applyDiscount` is `ACC_PUBLIC` in the copy, *every* test class could call it, including `InvoiceTest` in a different package, which has no business doing so. GlassBox narrows access again, at the source line, with a javac plugin.

The plugin implements `com.sun.source.util.Plugin`, is registered under the name `GlassBox` through the service loader, and is added by the build plugins with `-Xplugin:"GlassBox policy=file:… scope=test access=file:…"`. It does its work in a `TaskListener` on `ANALYZE` events. At that point javac has attributed the trees: every identifier and member select is bound to a symbol, every overload is resolved. The plugin walks the tree and looks at:

- identifiers and member selects (`read`, `write`, and both for `x++` or `x += 1`),
- method invocations (`call`),
- `new` expressions, `super(...)` and `this(...)` (`new`),
- method references (`reference`, or `new` for `Foo::new`),
- `extends` and `implements` clauses (`extend`).

The key rule: **only accesses that compile solely because of the opening are checked.** The `access=` file records each opened element’s *original* visibility, so the plugin can ask “would this access have compiled against the original class?” If yes (a same-package test using a package-private member, say), the access is none of GlassBox’s business. If no, the access is checked against:

- the project rules (`testPackages`, `testClasses`, `denyTestPackages`, `denyTestClasses`; `GB0202`),
- the element’s own rules (`@GlassBox(testClasses = "{outer}Test")` allows only `PriceCalculatorTest` to use it),
- the access kinds the element allows (`allow`/`deny`; `GB0206`: a field opened for `read` cannot be assigned).

Rules match the **top-level** class around the access. A lambda, an anonymous class or a `@Nested` JUnit class inside `PriceCalculatorTest` counts as `PriceCalculatorTest`. Placeholders such as `{outer}`, `{package}` and `{module}` are substituted as quoted regex literals, so a project-wide rule `testClasses = "{outer}Test"` gives each opened type exactly one test class.

`visibility = GlassBox.PACKAGE` needs none of this machinery: the copy gets package-private flags instead of public, and javac’s own JLS §6.6 check limits use to same-package tests.

The same plugin also runs on **main** compilation, where it only reports: an invalid annotation (`GB0101` to `GB0111`), a main class using the test-only `glassbox-api` (`GB0212`), an expired `until` (`GB0502`). Its presence must not change main output, and that is tested: `GlassBoxPluginTest` compares the class files compiled with and without the plugin, per `--release`.

Why a javac plugin and not an annotation processor? Annotation processors see declarations, not method bodies, and they run before attribution. They cannot see that line 42 of a test assigns a field. And why not a post-compile bytecode check? It would find the violation but lose the source position, and an error without a file and line is an error nobody reads.

---

## Part VI — Dispatch: how opening a method can change which code runs

![GB0301: since JEP 181, opening a private method can make a subclass method override it.](images/gb-04-dispatch.png)
*Before Java 11 this could not happen. Since JEP 181 it happens silently, unless something checks for it.*

This is the most subtle part of the design, and the one that would have made GlassBox dangerous without it.

Before Java 11, javac compiled a call to a private method with `invokespecial`. `invokespecial` does not do virtual lookup: it calls exactly the named method. Widening the flags of a private method could never change what a call site in the same class invoked.

JEP 181 (nest-based access control, Java 11) changed this. javac now compiles calls to private instance methods, including `this.m()` and the method reference `this::m`, to **`invokevirtual`** (`invokeinterface` in interfaces). The JVM’s method selection (JVMS §5.4.6) has a special case: if the resolved method is `private`, it is selected directly, with no overriding. That is what keeps the behaviour unchanged.

Now remove `ACC_PRIVATE`:

```java
class Order {
    public BigDecimal total() { return net().add(fee()); }   // invokevirtual Order.fee()
    @GlassBox private BigDecimal fee() { return FLAT_FEE; }
}

class ExpressOrder extends Order {
    BigDecimal fee() { return EXPRESS_FEE; }   // unrelated method in production
}
```

In production, `ExpressOrder.fee()` does not override `Order.fee()`: private methods are not inherited (JLS §8.4.8). In the test copy, `Order.fee()` is public, so JVMS §5.4.5 says `ExpressOrder.fee()` overrides it, and `new ExpressOrder().total()` now calls `EXPRESS_FEE`. **The test is green, and it tested code that production never runs.**

`DispatchAnalyzer` exists to make that impossible. For every opened non-static method that was `private` or package-private, it searches the copy *and* the classpath for:

- a subclass that declares an instance method with the same name and descriptor, where virtual call sites to the opened method exist,
- a package-private method that a subclass in *another* package would start to override (package-private methods are only overridable from the same runtime package),
- a subclass that inherits a `default` method from an interface the opened class does not implement, which the newly public class method would now beat (class methods win over defaults, JLS §8.4.8),
- an implementer of an interface whose private method became a default method, and which declares or inherits a method with the same signature,
- a conflict with an unrelated default method of the same signature.

Call sites include `invokevirtual` and `invokeinterface` instructions, plus `REF_invokeVirtual` and `REF_invokeInterface` method handles in `invokedynamic` bootstrap arguments and `ldc`: `this::fee` inside a lambda is a call site too. Class files for Java 10 and older use `invokespecial` and are skipped.

Any finding is `GB0301`, an **error** by default. The javac plugin adds one more case: a *test* class that declares a method with the signature of an opened method it could not override before, for example a test double subclass. If the override is intended, you write it down:

```java
@GlassBox(value = "fee rules tested per order type",
          accept = GlassBox.OVERRIDE)
private BigDecimal fee() { ... }
```

`accept` without a reason is `GB0110`, and `allowAccept = false` in the policy forbids accepting altogether. The design rule behind this: **a test run must never differ from production behaviour without a written reason.** That is why these are errors and not warnings. The behaviour change itself is silent at runtime; a warning nobody reads would be equally silent.

### Frameworks: the same problem, one level up

Framework proxies are virtual dispatch with extra steps. A Spring CGLIB proxy overrides public methods to apply `@Transactional`, `@Cacheable` or `@Async`; a private method is never intercepted. Open a private `@Transactional` method and your test suddenly runs it inside a transaction that production never opens. Jackson and JSON-B pick up public fields; JPA providers and CDI containers scan members by visibility.

`FrameworkAnalyzer` reports `GB0302` when an opened element, or its declaring class, carries an annotation whose binary name starts with a framework prefix: by default `org.springframework.`, `jakarta.persistence.`, `javax.persistence.`, `jakarta.transaction.`, `javax.transaction.`, `jakarta.ejb.`, `jakarta.json.bind.`, `com.fasterxml.jackson.`, `tools.jackson.`, `io.micronaut.`, `io.quarkus.`, `jakarta.enterprise.`, `jakarta.inject.` and `javax.inject.`. The list is configurable; a single case is accepted with `accept = GlassBox.FRAMEWORK` and a reason.

### Mockito: a feature, if you know it

GlassBox has no Mockito integration and needs none. An opened method is public in the copy, so `when(spy.applyDiscount(any(), any())).thenReturn(...)` works. Note the consequence of `invokevirtual`: the class’s own internal calls to the formerly private method now go through the mock too. A stub of a private helper applies *inside* the class. That is often exactly what you want for a spy, but it is a different semantics than production, and you should know it. Runtime-generated mock classes are outside `GB0301`, because they do not exist when the analyzer runs.

---

## Part VII — `@GlassBoxFor`: opening code you do not own

![@GlassBoxFor: the dependency jar is copied and opened for the test classpath only, and access is scoped to the declaring test class.](images/gb-05-glassboxfor.png)
*Library internals, opened for one test class, with every upgrade checked at compile time.*

You cannot put `@GlassBox` on a class in `payments-4.2.jar`. So the declaration moves to the consumer: a field, parameter or local variable in a test (its declared type is opened), or the test class itself with `type = X.class` or `typeName = "com.acme.sdk.Client$Session"`. Members are selected with full-match regexes: `methods = {"setEndpoint", "reset.*"}`, `fields = "retryCount"`, `constructors = "\\(java\\.lang\\.String\\)"`. With no selector, all declared members and direct nested types are opened.

The interesting engineering problem is **ordering**. The opened jar must exist *before* the tests compile, because javac has to read it. But the declarations live *in the tests*. You cannot compile the tests to find out what to open for compiling the tests.

So `glassboxScan<Suite>` (or `glassbox:transform` on Maven) **parses** the test sources without compiling them and resolves type names the way javac would: types in the same file, single-type imports, the same package, on-demand imports, `java.lang`, qualified names. This is why `@GlassBoxFor` values must be literals (`GB0205`: there is no constant folding without attribution) and why the declared type must be written out (`var` has no type until inference runs). Declarations the scanner cannot read are left to the javac plugin, which sees them later with full attribution and reports what the scanner missed.

Then `glassboxLibraries<Suite>` copies each classpath entry that declares a named type **as a whole**: jar to jar, directory to directory. Only the access flags of matching members change. Copying the whole entry rather than single classes keeps package-private relationships, resources and service files intact. Three side effects need handling:

- **Signatures.** A signed jar whose class bytes change no longer verifies. `META-INF/*.SF`, `*.RSA` and friends and the `*-Digest` manifest attributes are removed from the copy, reported as `GB0304` (a warning; raise it to `error` to forbid opening signed jars). Code that verifies its own signature at runtime will fail in tests.
- **Modules.** The file name stays, so an automatic module keeps its name. For a named module, the copy’s `module-info.class` exports every package with an opened element, because under JPMS a public member of an unexported package is still inaccessible from another module (JEP 261). The same applies to your own main module for black-box test modules; white-box tests patched into the module with `--patch-module` need only the flags.
- **Union.** The suite classpath holds each class once, so one copy serves all test classes, and it contains the union of all declarations. A dispatch or framework conflict in the union is accepted only if *every* declaration accepts it.

Since one copy serves everybody, scoping is again done by the javac plugin: an element opened by `@GlassBoxFor` may be used only by the declaring test class, classes nested in it, and its subclasses. Anyone else gets `GB0201`, and the message names the classes that did declare it. A shared abstract base test can declare the internals once for its subclasses. What you cannot do is depend on an internal *silently* because another test happened to open it.

Now the upgrade. The library renames `retries` to `maxRetries`:

1. `glassboxLibrariesTest` matches `"retries"` against the new jar and finds nothing: **`GB0203`**, with the file and line of the declaration. If it finds the name only in a superclass, that is `GB0207` (`inherited = true` opts in).
2. Fix the pattern, and javac reports **`cannot find symbol`** at every line that still says `payments.retries`.

![Same upgrade, two outcomes.](images/gb-02-rename-timeline.png)
*Reflection finds out at runtime, or never. GlassBox finds out at compile time, at the line.*

The same holds for a changed type (`int` to `Duration`: “incompatible types”), a changed method signature, or a removed constructor. Every change in the library’s internals that would have broken a reflective test at runtime now breaks it in the compiler, where it is cheap.

Some types are not openable at all (`GB0204`): JDK classes (`java.*` belongs to the platform, and opening it would require patching `java.base`), classes of your own project (use `@GlassBox` there), annotation types, local and anonymous classes, arrays and primitives.

---

## Part VIII — Release safety is a check, not an assumption

![LeakVerifier: three rules over every class in every produced archive.](images/gb-08-leak-verify.png)
*The wiring is designed not to leak. The verifier does not trust the wiring.*

Everything above is wiring, and wiring has bugs: a shadow-jar plugin that collects all class directories it can find, a custom assembly, a Spring Boot repackage step that reads from an unexpected place. So GlassBox does not trust its own wiring. On every build, `verifyGlassBoxNoLeak` (Gradle) or `glassbox:verify` (Maven, phase `verify`) runs `LeakVerifier` over every archive the build produced:

- Gradle: every `Jar` task of the project, including `war`, `bootJar` and `shadowJar`,
- Maven: the main artifact, every attached artifact (`test-jar`, assemblies) and any `additionalArtifacts`.

For every `.class` entry (with `BOOT-INF/classes/` and `WEB-INF/classes/` prefixes stripped):

1. If its bytes equal an opened class: **leak**.
2. If it has the name of an opened class, its bytes differ from the original, and its access flags are wider than the original’s: **leak**. This catches relocated, shaded or otherwise repackaged copies.
3. If it is in the main jar and the compiler output has a class of that name, the bytes must be identical. Only `module-info.class` is exempt, because packaging tools add attributes such as `ModulePackages`.

A leak is `GB0601`, and its severity **cannot** be lowered: `PolicySettings` rejects `none`, `info` and `warn` for it. The only switch is `failOnLeak = false`, which turns errors into warnings and logs `GB0602` on every build; on Gradle the task is then never up to date, so the warning cannot scroll away into a cached build. The same task runs `TestApiVerifier`, which reports GlassBox’s test API or engine on the main runtime classpath or inside an archive (`GB0212`). Only `glassbox-annotation`, with `CLASS` retention and attributes typed as strings, booleans and string arrays (so that projects compiling against your jar without GlassBox never see a missing enum class warning), belongs in main code.

How do we know the guarantee holds? Golden tests build every example with and without GlassBox and require byte-identical main, sources and javadoc jars: `GoldenReleaseTest` with Gradle TestKit, `MavenGoldenTest` with `-Dglassbox.skip=true` as the baseline.

---

## Part IX — Four IDEs, three compilers, one set of rules

![Each editor compiles with its own front end; GlassBox teaches each one the same access rules.](images/gb-06-ide.png)
*IntelliJ has an extension point. ECJ and nb-javac do not, so a Java agent weaves their access checks.*

An IDE does not compile your tests against `build/glassbox/classes/main`. It compiles them against your **source**, with its own compiler, while you type. Without help, every `calculator.applyDiscount(...)` in a test is red: *“applyDiscount(BigDecimal, RateKey) has private access in PriceCalculator”*. The build is green, the editor is red, and the developer stops trusting one of them.

The access decision belongs to whatever compiler the editor runs. There are three.

### IntelliJ IDEA: an extension point

IntelliJ’s Java highlighting has an extension point for exactly this: `com.intellij.lang.java.javaErrorFilter`. `GlassBoxErrorFilter` implements `JavaErrorFilter` and drops the `ACCESS_*`, inaccessible-type and `CLASS_EXTENDS_SEALED_*` errors that the policy allows, for files in test roots only. Fixes arrive through `JavaErrorFixProvider`; a `useScopeEnlarger` makes *Find Usages* and *Rename* reach the tests that use an opened member. No agent, nothing to configure: install the plugin (IntelliJ 2025.2 or later), and the red disappears.

On top of that, the plugin offers:

- **Alt+Enter** on an inaccessible member: *Open ‘Calc.state’ for tests with @GlassBox*, *Open ‘Calc.state’ only for CalcTest with @GlassBox* (adds `testClasses`), or, for a library class, *Open ‘Client.reset()’ for this test class with @GlassBoxFor*. A new declaration gets a reason to refine (“used directly by CalcTest”); a `@GlassBoxFor` on a name like `password`, `token` or `secret` additionally gets `risk = Risk.HIGH`.
- **Completion** of private members that are not opened yet, which opens them when you pick one.
- A **gutter icon** on every opened member; clicking it lists the tests that use it.
- **Inspections** with the same rule ids as the build, `GB0101` to `GB0212`, while you type.
- The **reflection rewrite**, the migration tool: an intention and an inspection that turn `ReflectionTestUtils.setField/getField/invokeMethod`, commons-lang3 `FieldUtils`, `MethodUtils`, `ConstructorUtils`, Mockito’s and PowerMock’s `Whitebox`, and raw `getDeclaredField(...)` plus `setAccessible(true)` into plain Java. It opens the target in the same edit, drops casts that became needless, unwraps `try`/`catch` blocks that existed only for `NoSuchFieldException` and `IllegalAccessException`, and removes unused imports.

### Eclipse and VS Code: weaving ECJ

Eclipse compiles with ECJ, and so does VS Code through jdt.ls (*Language Support for Java by Red Hat*). ECJ has no extension point for access decisions. Hiding the error marker afterwards is not enough: completion would not offer the member, and navigation would not resolve it, because ECJ’s *binding* still says “not visible”.

So `glassbox-jdt` is a Java agent that wraps the decision itself as ECJ’s classes load: `canBeSeenBy(...)` on the bindings, `SourceTypeBinding.isNestmateOf`, and `ProblemReporter.sealedSupertypeDoesNotPermit` for `unseal = true`. The Eclipse plugin asks once and then adds `-javaagent:` to `eclipse.ini`; the VS Code extension (`macstab.glassbox-java`) offers *For All Projects*, *This Workspace Only*, *Not Now* or *Never* and writes `java.jdt.ls.vmargs`.

The agent ships with a guard for an ECJ bug it ran into (eclipse-jdt/eclipse.jdt.core#5821, present in 3.46 and 3.47): a local or anonymous subclass of a sealed type that was compiled earlier in the same run throws a `NullPointerException` inside `setSuperClass`. The guard completes the binding, and ECJ reports a normal problem instead of crashing.

### NetBeans: weaving javac

NetBeans compiles with nb-javac, a fork of javac. `glassbox-javac-agent` wraps `Resolve.isAccessible`, javac’s own access check, and `Log.report(JCDiagnostic)` for the sealed-type diagnostics. NetBeans hides `javax.lang.model`, `javax.tools` and `com.sun.source` from nb-javac and gives it its own copies, so the agent defines its access logic again in a class loader *below* the compiler’s.

### The class loader problem

All three woven compilers live in class loaders that do not delegate to the system class loader where the agent lives: an OSGi bundle in Eclipse, `jdk.compiler` or a NetBeans module class loader. The woven code cannot simply call the agent’s classes.

The solution, `HookLoader`, writes a static initializer into each woven class:

```java
// generated, conceptually
static {
    try {
        glassbox$hooks = (MethodHandle[]) Class
            .forName(HOOK, false, ClassLoader.getSystemClassLoader())
            .getMethod("handles").invoke(null);
    } catch (Throwable t) {
        glassbox$hooks = null;       // compiler keeps its own answer
    }
}
```

Reflection crosses the class loader boundary once; afterwards the compiler calls plain `MethodHandle`s with no delegation and no module readability required. An earlier version passed the handles through a system property. It worked in Eclipse and broke NetBeans, which copies every system property as a `String`: the `MethodHandle[]` value failed `DefaultPlatformImpl.create` with a `ClassCastException`, and NetBeans could no longer create its default Java platform. Today the system property is only a `"true"` marker the IDE plugins check to see whether the agent is active.

### The invariants

The weaving is constrained by three rules, held in every hook:

- it only ever turns a **rejected** access into an allowed one, never the other way,
- only for files under the build’s **test source roots**, read from `policy.json` (main code keeps every access error),
- on **any** failure, it returns the compiler’s own answer.

Because the woven classes are compiler internals, integration tests pin each supported compiler: ECJ 3.47 in a headless Eclipse and in jdt.ls 1.63.0, javac on JDK 17, 21, 25 and 27, nb-javac `jdk-27+26` and NetBeans 32.

### The one rule that is not negotiable

**Run tests through Gradle or Maven, in every IDE.** The editor’s compiler now *accepts* the access, but the editor’s compiler output is not opened. If IntelliJ’s own runner, Eclipse’s JUnit launcher or VS Code’s *Test Runner for Java* runs the tests against that output, the JVM’s link-time check from Part II fires: `IllegalAccessError`. In IntelliJ: *Build and run using: Gradle* (the default), or *Delegate IDE build/run actions to Maven*. In Eclipse: Buildship or *Run As → Maven test*.

---

## Part X — Bad practices, and the honest limits

### What not to do

- **`all = true` everywhere.** That is `public` with extra steps. Open what carries logic worth testing in isolation.
- **Direct tests instead of behaviour tests.** Direct tests pin the edge cases of a unit; behaviour tests pin how units compose. Removing the second because you have the first is the opposite mistake of the slogan you just escaped.
- **No reasons.** The reason string is stored in the class file and in `build/glassbox/reports/main.json`. In a review, `@GlassBox("retry delay rules")` is a decision; a bare `@GlassBox` on `apiToken` is a question.
- **No policy.** Put secrets and public API out of reach once, for the whole project:

```kotlin
glassbox {
    targets { deny(".*\\.api\\..*") }
    members {
        deny("(?i).*(password|secret|token|privateKey).*")
        denyTypes("char\\[\\]", "javax\\.crypto\\..*")
    }
    access { testClasses.add("{outer}Test") }
}
```

- **Downgrading `GB0301` or `GB0302` to warnings.** They exist because the behaviour change is invisible at runtime. Accept the single case, with a reason.
- **`failOnLeak = false`.** If something packages the opened classes, find it. The message names the archive and the class.
- **Keeping the reflection.** Every remaining `setAccessible(true)` in your tests is a future runtime failure scheduled for your next dependency upgrade. The reflection rewrite turns each one into plain Java with one keystroke.
- **Forgetting the expiry.** Internals you open as scaffolding for a refactoring can carry `until = "2.0.0"`. When the project version reaches it, `GB0502` reminds you; with `closeExpired = true` the element simply stops being opened.

### Honest limits

- **Kotlin tests are not supported.** kotlinc reads visibility from Kotlin metadata (`@kotlin.Metadata`), not from class file access flags, so widened flags change nothing for it.
- **`@GlassBoxFor` needs literals and written-out types**, because the scanner runs before attribution.
- **Signed jars lose their signature**, **constants** can be named but not changed, **enum constructors** stay closed (see Parts III and VII).
- **The bundled ASM reads class files up to major version 72 (Java 28)**. A newer class file is `GB0303` and no output is written; GlassBox has to be upgraded with the JDK.
- **In the editors, `@GlassBoxFor` is read from fields and the test class, and access kinds are left to the build** (IntelliJ also reads parameters and locals), so an editor can show fewer errors than the build. The build is the authority.

---

## Part XI — Why not the alternatives?

Each existing option fails one of three requirements: *checked by the compiler*, *nothing changed in what ships*, *works for libraries too*.

- **`@VisibleForTesting` and package-private members** (Guava, AndroidX) are checked by the compiler, but they change the production API, permanently, for every caller in the package.
- **`ReflectionTestUtils`, jOOR, `Whitebox` helpers** leave production untouched, but they use strings, fail at runtime after a rename or an upgrade, and need `--add-opens` under JPMS (JEP 403).
- **Manifold `@Jailbreak` and dp4j** offer nicer syntax but generate reflection underneath, with the same runtime failure mode.
- **A `-javaagent` on the test JVM** that widens flags at load time fixes the runtime, but the compiler never sees it, so the test source still does not compile.

GlassBox takes the one combination none of them offers: **the change happens in class files that only the test compiler and the test JVM ever read, the compiler checks every access, and the build verifies the bytes that ship.**

---

## The short version, for the next design review

- javac compiles tests against class files and reads access from `access_flags` and `InnerClasses`. Change those bits in a copy that only tests see, and tests are ordinary, type-checked Java; the JVM links them against the same copy.
- JEP 181 made private calls virtual, so opening a method can change dispatch. That is a build error, not a surprise.
- A javac plugin narrows access back down per test class, `@GlassBoxFor` extends all of it to libraries, and the build proves on every run that the shipped bytes are the compiler’s bytes.

**GitHub:** [github.com/macstab/glassbox](https://github.com/macstab/glassbox) · Apache 2.0 · Maven Central · JDK 17, 21, 25, 27 · Gradle 8.13+ and 9 · Maven 3.9 and 4 · IntelliJ IDEA, Eclipse, VS Code, NetBeans

The documentation goes further than this article in four places: [semantics](https://github.com/macstab/glassbox/blob/main/docs/semantics.md) (every element and every dispatch case), [rules](https://github.com/macstab/glassbox/blob/main/docs/rules.md) (every diagnostic, its trigger and its fix), [release safety](https://github.com/macstab/glassbox/blob/main/docs/release-safety.md) (the threat model) and [design decisions](https://github.com/macstab/glassbox/blob/main/docs/design/decisions.md) (what was rejected, and why).

---

## About the Author

**Christian Schnapka** has spent 30 years on backend systems: Java, C++, cloud, and the architecture underneath all three. He has been the technical lead in very nearly every team along the way, from embedded work to large distributed platforms.

He publishes under **[Macstab](https://macstab.com)**, the company he works for. Based in Wentorf bei Hamburg, Germany.

- **GitHub:** [github.com/macstab](https://github.com/macstab)
- **YouTube:** [Macstab Engineering](https://www.youtube.com/@MacstabEngineering)
- **LinkedIn:** [Christian Schnapka](https://www.linkedin.com/in/christian-schnapka/)
- **Website:** [macstab.com](https://macstab.com)

*If any of this does not work on your project, open an issue. The examples are meant to run.*
