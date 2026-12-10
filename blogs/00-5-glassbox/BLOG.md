<!-- DEEP DIVE (EN), PART 2 OF 2. Part 1 (BLOG.medium.md) links here.
     Medium topics (max 5): Java · JVM · Compilers · Software Testing · Software Architecture.
     No tables, so the file pastes into Medium unchanged (gist → markdowntomedium.com).
     Images use relative paths (images/…). The Part 1 link points to GitHub; swap it for its Medium URL once live.
     Verified against GlassBox tag 1.1.0 (commit cb59959); all cited Java sources are identical at a18ea18.
     Byte-level data: examples/gradle-basic built on JDK 17 (class-file major version 61).
     Experiments (2026-12-10): Failsafe IT on examples/maven-basic; private-final override; Gradle compile avoidance. -->

# The Reflection Killer, Dissected: The Two Bits That Open Private Java Code to Your Tests

*GlassBox, Part 2 of 2: how a build-time rewrite of access flags in a test-only copy gives tests compiler-checked access to private members; which JLS and JVMS rules make that work; which invariants survive, which do not; and exactly where the safety guarantees end.*

![The GlassBox logo, a teal glass cube with an amber crystal, bursting out of shattered glass panes engraved with reflection calls such as setAccessible and getDeclaredField.](images/header.png)

> **Part 2 of 2.** [Part 1, *The Reflection Killer*](https://github.com/macstab/macstab-publications/blob/main/blogs/00-5-glassbox/BLOG.medium.md), introduces the problem, the usage and a verified quick start. This part assumes fluency with class files, linking and javac. *Disclosure: I am the author of GlassBox. Where this analysis found the library’s own documentation inaccurate, or found defects, it says so.*

---

## How to read this analysis

Each non-trivial statement carries its evidence class where the distinction matters:

- **[Spec]**: JLS, JVMS or the Java SE API specification (Java SE 21 editions), cited by section.
- **[Source]**: read in the GlassBox source at tag `1.1.0` (commit `cb59959`).
- **[Observed]**: seen in a build or experiment: `examples/gradle-basic` compared with `javap` and a class-file parser, and three experiments run for this article.
- **[Documented]**: stated in GlassBox’s documentation, not independently re-verified.
- **[External]**: JEPs and documentation of third-party tools (ASM, Maven, JaCoCo, Spring, Mockito, IDEs).
- **[Inferred]**: a conclusion from the above, stated as such.

---

## 0. At a glance: the API, and the life of one annotation

The API surface is two annotations. `@GlassBox` (artifact `glassbox-annotation`, compile-only) marks your own types and members; `@GlassBoxFor` (artifact `glassbox-api`, test scope) declares library internals a test depends on. Setup, IDE installation and the test-runner caveat are in Part 1’s *Quick start*.

```java
// Own code. Attributes are String, boolean or String[]; constants replace enums.
@GlassBox(value = "why tests need it",            // reason: build report and class file
          visibility = GlassBox.PACKAGE,           // PACKAGE | PROTECTED | PUBLIC (default)
          testClasses = "{outer}Test",             // which tests may use it
          until = "3.0.0",                         // expiry against the project version
          accept = GlassBox.OVERRIDE)              // accepted dispatch change; needs the reason
private BigDecimal applyDiscount(BigDecimal price, RateKey key) { ... }
// On types additionally: all, fields, methods, constructors, types, unseal.

// Library code: declared in the test, scoped to the declaring class.
@GlassBoxFor(fields = "retries", methods = "reset.*",
             deny = Access.WRITE, reason = "retry state is read, never written")
PaymentClient client = new PaymentClient(gateway);
```

**The life of `applyDiscount`, from source to release.** One annotation passes through eight stages; the rest of this article explains each. [Source + Observed]

1. **Policy.** `glassboxPolicy` writes `build/glassbox/policy.json`: deny rules, access rules, severities, and the test source roots that later components (javac plugin, IDE hooks) use to tell test code from main code.
2. **Main compilation.** javac compiles `PriceCalculator.java` unchanged. The GlassBox javac plugin runs with `scope=main` and only reports declaration errors; a golden test checks that it does not alter class files (§4).
3. **Plan.** `glassboxClasses` scans the compiler output, reads `@GlassBox` from the class file’s `RuntimeInvisibleAnnotations`, validates it against the policy and plans `PRIVATE → PUBLIC` (§2).
4. **Analysis.** `DispatchAnalyzer` and `FrameworkAnalyzer` check whether the widening would change which code runs (§5). On any error, the output stays empty.
5. **Rewrite.** `ClassRewriter` writes a copy of `PriceCalculator.class` to `build/glassbox/classes/main` with `0x0002` replaced by `0x0001`; untouched classes are copied as files (§2).
6. **Test compilation.** `compileTestJava` sees the copy instead of the compiler output (§3). javac accepts `calculator.applyDiscount(…)` because the class file says `public`; the plugin, now with `scope=test`, re-checks the access against the policy at the source line (§4).
7. **Test execution.** The test JVM links against the same copy, so JVMS §5.4.4 agrees with javac (§1).
8. **Packaging and verification.** `jar` packages the original compiler output. `verifyGlassBoxNoLeak` checks every archive of a checked task: no opened class, and every class of the main jar that exists in the compiler output is byte-identical to it (§7).

---

## 1. Three layers of “private”

**The language** ([JLS §6.6](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)). javac decides at compile time whether a name may be used. For a type that is not part of the current compilation, javac builds its symbol from the class file found on the class path. Test compilation compiles `src/test/java` against the compiled main classes, so for every main type, **javac’s access decision is a function of class-file bytes** [Spec + Inferred]. This holds because neither Gradle nor Maven puts the main sources on the test compilation’s source path; a custom setup that did would let javac compile `PriceCalculator.java` implicitly and see `private` again. [Inferred]

**The class file** ([JVMS §4](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html)). Visibility lives in 16-bit `access_flags` words: `ACC_PUBLIC` `0x0001`, `ACC_PRIVATE` `0x0002`, `ACC_PROTECTED` `0x0004`; package access is the absence of all three. A field or method may have at most one of them set (§4.5, §4.6). In class files of version 52.0 or above, “each method of an interface must have exactly one of its `ACC_PUBLIC` and `ACC_PRIVATE` flags set” (§4.6). A class itself knows only `ACC_PUBLIC` or nothing (§4.1). A nested class’s source-level modifier lives in the `inner_class_access_flags` of its entry in the `InnerClasses` attribute ([§4.7.6](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.7.6)), repeated in every class file that refers to it. [Spec]

**The JVM at link time** ([JVMS §5.4.4](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.4)). During resolution, after member lookup, access control applies: “a field or method R is accessible to a class or interface D if and only if” R is `public`; or `protected` with the subclass relation; or package-accessible within the same run-time package; or “R is `private` and is declared by a class or interface C that belongs to the same nest as D”. Class accessibility uses the class’s **own** `access_flags`, combined with module readability and exports. [Spec]

Two consequences:

1. javac takes a nested type’s visibility from `InnerClasses` [Documented + Inferred]; the JVM checks the nested class’s own flags [Spec]. To make both agree, a tool must rewrite **both**.
2. A test class is never a nestmate of the class under test. Against the original bytes, the JVM rejects the call with `IllegalAccessError` even if javac accepted it. Compile time and run time must see **the same** modified bytes.

Reflection works beside these layers. `AccessibleObject.setAccessible(true)` suppresses the checks of `java.lang.reflect`; for a package that its module does not open to the caller it throws `InaccessibleObjectException` unless `--add-opens` is given. `MethodHandles.privateLookupIn` (Java 9) obeys the same module rule. Neither is visible to javac. [Spec; JEP 261 and JEP 403 for the module rules: External]

Java access modifiers are **not a security boundary against code in the same JVM**. With the Security Manager deprecated for removal ([JEP 411](https://openjdk.org/jeps/411)) and permanently disabled ([JEP 486](https://openjdk.org/jeps/486)), any code that may call `setAccessible` on an open package can read private state. Encapsulation is an engineering boundary, enforced by compilers, tooling and the module system. [External + Inferred]

---

## 2. The transformation at bit level

### 2.1 The arithmetic

Widening is one function, `Visibility.applyTo` (`glassbox-rules/…/rules/Visibility.java`). The enum is ordered `PRIVATE, PACKAGE, PROTECTED, PUBLIC`; `isWiderThan` compares ordinals. [Source]

```java
public static final int ACC_PUBLIC = 0x0001;
public static final int ACC_PRIVATE = 0x0002;
public static final int ACC_PROTECTED = 0x0004;
private static final int VISIBILITY_MASK = ACC_PUBLIC | ACC_PRIVATE | ACC_PROTECTED;   // 0x0007

public int applyTo(int access) {
    int cleared = access & ~VISIBILITY_MASK;          // clear bits 0..2, keep everything else
    return switch (this) {
        case PUBLIC    -> cleared | ACC_PUBLIC;
        case PROTECTED -> cleared | ACC_PROTECTED;
        case PRIVATE   -> cleared | ACC_PRIVATE;
        case PACKAGE   -> cleared;
    };
}
```

The mask preserves the JVMS invariant that at most one visibility bit is set, and keeps every other bit (`ACC_STATIC`, `ACC_FINAL`, `ACC_SYNTHETIC`, `ACC_VARARGS`, …). Private to public flips exactly two bits per flag word (bit 1 off, bit 0 on); package to public flips one.

The class header uses `ElementFactory.classAccess`, because a class file only knows `ACC_PUBLIC` or nothing: `PUBLIC` and `PROTECTED` both yield `ACC_PUBLIC` (“javac writes ACC_PUBLIC for protected nested classes”), `PACKAGE` clears it. `InnerClasses` entries go through `applyTo`, so a nested type opened as `PROTECTED` keeps `ACC_PROTECTED` there. `Plan.Change` forces `PUBLIC` for members of interfaces and annotation types, because §4.6 allows only `public` or `private` there; an opened private interface instance method therefore becomes a public non-abstract interface method, which **is** a default method. [Source]

### 2.2 A real before/after

`examples/gradle-basic`, JDK 17 (major version 61, header `cafebabe 0000 003d`), compared with `javap -v` and a class-file parser [Observed]:

- `PriceCalculator.applyDiscount(BigDecimal, RateKey)`: `0x0002` → `0x0001` (binary `0000 0000 0000 0010` → `0000 0000 0000 0001`).
- `PriceCalculator.cache`: `0x0012` `ACC_PRIVATE | ACC_FINAL` → `0x0011` `ACC_PUBLIC | ACC_FINAL`.
- `PriceCalculator$RateKey` header: `0x0030` `ACC_FINAL | ACC_SUPER` → `0x0031` `ACC_PUBLIC | ACC_FINAL | ACC_SUPER`.
- `RateKey` entry in `InnerClasses`, in both class files: `0x001A` (`private static final`) → `0x0019` (`public static final`).
- `RateKey.currency`: `0x0012` → `0x0011`.
- `RateKey(String)` (opened by `constructors = true`): `0x0000` → `0x0001`.
- `lambda$price$0`: `0x1002` `ACC_PRIVATE | ACC_SYNTHETIC`, **unchanged**.

Unchanged: file size (2,636 and 619 bytes), the entire constant pool, every `Code` attribute (identical `javap -c` listings), and every attribute other than `InnerClasses`: `NestHost`, `NestMembers`, `BootstrapMethods`, `SourceFile`, `RuntimeInvisibleAnnotations`.

`GlassBoxTransformer`’s Javadoc says changed class files “differ from the original only in access flags”. There are three further differences. The bytes show that ASM emits the class-level attributes in a different **order** (`SourceFile, NestMembers, BootstrapMethods, InnerClasses` becomes `InnerClasses, SourceFile, BootstrapMethods, NestMembers`), which is semantically irrelevant: §4.7 defines no order. The source shows that for `unseal = true`, `PermittedSubclasses` is dropped, and that the `module-info.class` of packages with opened elements gains exports (§6). The last two are the point of those features. [Observed + Source; Inferred for the order]

![Diagram of the ClassFile structure: access_flags of the class, fields and methods and the InnerClasses attribute are rewritten; constant pool, Code and StackMapTable are copied unchanged.](images/gb-03-classfile.png)
*Only visibility bits, `InnerClasses` entries and, for `unseal = true`, `PermittedSubclasses` change; ASM may also reorder class-level attributes.*

### 2.3 The rewriter, and what the verifier sees

`ClassRewriter.rewrite` is a three-stage pipeline on ASM’s visitor API: `ClassReader` emits events, `AccessVisitor` replaces the `access` argument of `visit`, `visitInnerClass`, `visitField` and `visitMethod` and suppresses `visitPermittedSubclass` for unsealed types, `ClassWriter` serializes. [Source]

```java
ClassReader reader = new ClassReader(bytes);
ClassWriter writer = new ClassWriter(reader, 0);     // no COMPUTE_FRAMES, no COMPUTE_MAXS
reader.accept(new AccessVisitor(writer, plan), 0);
return writer.toByteArray();
```

Passing the reader to the writer copies the constant pool and enables ASM’s method-copy optimization: method bodies, including those of methods whose flags change, are transferred without being decoded (ASM’s copy check ignores the visibility bits). Frame computation is disabled deliberately: `COMPUTE_FRAMES` calls `getCommonSuperClass`, which loads classes through a class loader; inside a build tool that is the wrong loader, a source of nondeterminism, and a way to produce frames different from javac’s. [Source for the flags; External + Inferred for the rationale]

Access flags play no part in checking `StackMapTable` frames ([§4.7.4](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.7.4), [§4.10.1](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.10.1)), so javac’s frames stay valid. Two load-time rules do involve access [Spec]:

- The verifier’s `protected` check (§4.10.1.8) can only become looser when a member is widened.
- Final methods: a `private` method cannot be overridden (§5.4.5), so a `private final` method places no constraint on subclasses. Once it is opened, class derivation ([§5.3.5](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.3.5)) rejects any subclass that re-declares it as a non-private instance method: “if C is a class and some instance method declared in C can override (§5.4.5) a final instance method declared in a superclass of C, derivation throws an IncompatibleClassChangeError”. The verifier states the same constraint (`doesNotOverrideFinalMethod`, §4.10.1.5, applied to methods with code in §4.10.1.6), but derivation fails first. Experiment: `class A { private final int m() }` and `class B extends A { int m() }`, with `A.m` patched from `0x0012` to `0x0011`, fails with `IncompatibleClassChangeError: class B overrides final method A.m()I` in `ClassLoader.defineClass1`. [Observed + Spec] `GB0301` reports this only if virtual call sites exist (§5); otherwise the failure is loud, but in the test run.

### 2.4 The pipeline

`GlassBoxTransformer.transform(inputDirs, outputDir, options)` [Source]:

1. Rejects an output directory that overlaps an input directory, and relative paths that occur in two input directories.
2. **Pass 1, parallel:** every `.class` outside `META-INF/`, except `module-info` and `package-info`, is read, version-checked and scanned (`SKIP_FRAMES | SKIP_DEBUG`); results are sorted by path “so diagnostics and output stay deterministic”.
3. **Version gate:** `ClassFiles.MAX_SUPPORTED_MAJOR = 72` (Java 28, the limit of the bundled ASM 9.11.1; a contract test asserts ASM accepts 72 and rejects 73). A newer file is `GB0303`, and no output is written.
4. **Analysis, sequential:** `ClassIndex` (output classes plus lazily loaded class-path classes, read without code), `Planner`, `DispatchAnalyzer`, `FrameworkAnalyzer`. On any error the output stays empty.
5. **Pass 2, parallel:** planned files are rewritten; all others are copied as files (`Files.copy`).
6. Multi-release copies (`META-INF/versions/<n>/`, [JEP 238](https://openjdk.org/jeps/238)) are rewritten with their base class’s plan; module descriptors by `ModuleExports` (§6).

Concurrency is confined to stateless functions; `ClassIndex`’s mutable caches are used only in the sequential phase. `TransformerPerformanceTest` transforms 10,000 generated Java 17 classes in 50 packages, every tenth annotated, and asserts that the best of five runs stays under 2,000 ms with exactly 1,000 rewritten classes; it runs in a dedicated `performanceTest` task, and its Javadoc reports a GitHub-runner median of 901 ms (first run) and 461 ms (fifth). [Source]

### 2.5 Element rules

- **Never opened:** enum constructors ([JLS §8.9](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9): no instances beyond the constants), local and anonymous classes, synthetic members, bridges and lambda bodies (`GB0101` when annotated); `<clinit>` and `package-info` are never selected.
- **Top-level type as `PROTECTED`:** `GB0103`; §4.1 has no such flag. **No widening:** `GB0102` (warning).
- **Records** ([JEP 395](https://openjdk.org/jeps/395)): the private component field; the accessor is already public.
- **Sealed types** ([JEP 409](https://openjdk.org/jeps/409)), `unseal = true`: `PermittedSubclasses` ([§4.7.31](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.7.31)) is dropped, because javac and the JVM both read it. Tests can then construct states the type system excludes: a javac-compiled exhaustive `switch` over the type **in main code** throws `MatchException` when it receives a test-defined subclass ([JLS §14.11.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.11.3) for statements, [§15.28.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.28.2) and [§15.6](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.6) for expressions). [Spec + Inferred]
- **Implicit constructors** stay closed unless `constructors = true` (`GB0111`, info).
- **Constant variables** ([JLS §4.12.4](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.12.4)) are inlined at every use ([JLS §13.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-13.html#jls-13.1)); tests can name them, not change behaviour through them.

### 2.6 Invariants: what survives, what does not

Survives:

- **Class identity.** Binary names and defining loaders are unchanged; each class exists once on the test class path, because the build removes the original main outputs and main jar from it (§3: Gradle test tasks and Surefire; for Failsafe see §3.2). [Source + Inferred]
- **Initialization.** `<clinit>` is untouched, and the triggers of [JLS §12.4.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.1) do not depend on access. [Spec + Inferred]
- **Memory model.** `ACC_FINAL` and `ACC_VOLATILE` are outside the mask; the final-field semantics of [JLS §17.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.5) hold, and javac still rejects assignments to an opened `final` field. [Source + Spec]
- **Debugging.** `LineNumberTable` and `LocalVariableTable` are copied with the code. [Inferred from §2.2]

Does not survive, inside the test run:

- **Virtual dispatch** (§5), and the final-method rule above.
- **Default `serialVersionUID`.** The [Java Object Serialization Specification, §4.6](https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/class.html#stream-unique-identifiers) hashes the class name and modifiers, the interfaces, every field except `private static` and `private transient` ones (with its modifiers), the presence of `<clinit>`, and the non-private constructors and methods (with their modifiers). Opening any member changes an input: a hashed field’s modifiers change, or an opened method, constructor or `private static`/`transient` field enters the hash. In a `Serializable` class without an explicit `serialVersionUID`, the computed value therefore differs in tests; fixtures serialized by production code then fail with `InvalidClassException`. [Spec + Inferred]
- **Visibility-reflective consumers.** Anything that inspects visibility at run time in the test JVM sees the opened copy: ArchUnit rules such as “fields should be private”, `Class.getMethods()`/`getFields()`, `java.beans.Introspector` (an opened `getX()` becomes a bean property), Jackson’s default visibility on classes without Jackson annotations. `FrameworkAnalyzer` triggers on annotations only, so these are not reported. [External + Inferred]

---

## 3. The seam in the build

![Diagram: main sources compile once into build/classes/java/main; glassboxClasses copies them into build/glassbox/classes/main with opened flags, which only test compilation and tests read; jar reads the original, verifyGlassBoxNoLeak checks it before publish.](images/gb-01-two-worlds.png)
*The compiler output ships; the opened copy feeds test compilation and test execution.*

Stages 5 to 8 depend on one decision: where the opened bytes live, and who reads them. In Michael Feathers’ terms (*Working Effectively with Legacy Code*, 2004, ch. 4) this is a **link seam**: same source, different artifact, selected by the build’s class path. The opened copy lives in `build/glassbox/classes/main` or `target/glassbox-classes`, never in a main output. Widening in place and restoring afterwards was rejected because an aborted build would leave widened classes where packaging reads. [Documented + Source]

### 3.1 Gradle

`SuiteWiring` rewires exactly the `JavaCompile` and `Test` tasks of the configured suites (`suites`, default `test`): the class path becomes `opened classes + library copies + original class path`, with main outputs, main jar and replaced library entries removed from the original part. During an IntelliJ sync (`idea.sync.active=true`) it skips only the class-path rewiring, so the IDE indexes sources. `MainTransformation` points `jacoco<Suite>Report` and `jacoco<Suite>CoverageVerification` at the opened bytes, because JaCoCo identifies classes by a CRC64 of their bytes ([JaCoCo, *Class Ids*](https://www.jacoco.org/jacoco/trunk/doc/classids.html)). Aggregating reports (`jacoco-report-aggregation`, Maven’s `report-aggregate`) are **not** rewired and will report opened classes as not matching their execution data. [Source + External + Inferred]

`glassboxClasses`, `glassboxScan<Suite>` and `glassboxPolicy` are `@CacheableTask`; `glassboxLibraries<Suite>` (absolute paths in its output) and `verifyGlassBoxNoLeak` (“its result must not come from a cache”) are not; the README states configuration-cache compatibility [Documented]. Compile avoidance survives: after a change to the body of an opened method, `compileTestJava` stayed `UP-TO-DATE`, because opened members become part of the class’s ABI, their bodies do not. [Source + Observed]

### 3.2 Maven

Maven derives the test class path from `project.build.outputDirectory`; `testCompile` receives it read-only, and Surefire and Failsafe derive theirs from the same model. The design record lists seven candidates and why six were rejected: Surefire’s or Failsafe’s `classesDirectory` misses test compilation; `classpathElements` is read-only; an extra dependency stays behind `target/classes`; swapping in `process-classes` and restoring in `prepare-package` leaks into downstream reactor modules after `mvn test-compile`; swapping directory contents leaves opened classes in `target/classes` after an interrupted build; replacing `default-testCompile` works but re-implements the compiler plugin. [Documented]

The chosen design: `GlassBoxExtension`, an `AbstractMavenLifecycleParticipant` (hence `<extensions>true</extensions>`), wraps the session’s `ExecutionListener` in `OutputDirectorySwitch`. [Source]

```java
static final Set<String> SWITCHED_GOALS = Set.of(
    "org.apache.maven.plugins:maven-compiler-plugin:testCompile",
    "org.apache.maven.plugins:maven-surefire-plugin:test",
    "org.apache.maven.plugins:maven-failsafe-plugin:integration-test",
    "org.jacoco:jacoco-maven-plugin:report",
    "org.jacoco:jacoco-maven-plugin:report-integration",
    "org.jacoco:jacoco-maven-plugin:check");
private final Map<MojoExecution, Switched> originals = new IdentityHashMap<>();   // guarded by synchronized
```

`mojoStarted` fires before Maven configures the mojo, so `${project.build.outputDirectory}` already resolves to the opened copy. The listener sets the output directory, points each replaced dependency `Artifact` at its copy, and, for `testCompile`, rewrites the javac plugin argument `scope=main` to `scope=test`. `mojoSucceeded`, `mojoFailed` and `mojoSkipped` restore (in Kent Beck’s terms, **Execute Around** applied to a lifecycle [Inferred]), which is why an exception inside a test cannot leave the switch in place. State keyed by `MojoExecution` identity keeps parallel builds (`-T`) apart. Fifteen invoker tests run on Maven 3.9 and 4.0.0-rc-7. [Source]

![Sequence diagram: the ExecutionListener sets the output directory to target/glassbox-classes on mojoStarted for testCompile and surefire:test and restores target/classes on success, failure or skip; jar packages target/classes, glassbox:verify checks the archives, install and deploy follow.](images/gb-07-maven-switch.png)

**A defect, reproduced.** Failsafe is in `SWITCHED_GOALS`, but in an experiment on `examples/maven-basic` (GlassBox 1.1.0, Failsafe 3.5.2) the integration test failed with `IllegalAccessError … tried to access private method … applyDiscount`: it was compiled against the opened classes and run against the original ones. When `classesDirectory` is not configured (it has no default), Failsafe 3.5.2 puts the project artifact’s file on the class path if it is a `.jar` (after `package`, the main jar built from the original classes); only otherwise does it use the read-only `defaultClassesDirectory`, which GlassBox’s switch would redirect [External: `IntegrationTestMojo.getMainBuildPath`]. Setting `<classesDirectory>${project.build.directory}/glassbox-classes</classesDirectory>` on the Failsafe plugin makes the test pass, and the main jar remains byte-identical to the compiler output. No invoker test covers Failsafe. [Observed + Inferred]

---

## 4. Narrowing access again: the javac plugin

Stage 6 has a gap: flag widening is coarse. Once a method is `public` in the copy, every test could call it. GlassBox narrows access again inside javac, the one component with both attributed trees and source positions.

`GlassBoxPlugin` implements `com.sun.source.util.Plugin`. The plugin module imports only public compiler APIs (`com.sun.source.*`, `javax.lang.model.*`, `javax.tools.*`), no `com.sun.tools.javac` internals, so it needs no `--add-exports` and is not tied to javac’s internal classes. (`com.sun.source` is the exported, supported Compiler Tree API of module `jdk.compiler`; it is JDK-specific, not part of Java SE, whose compiler API is [JSR 199](https://jcp.org/en/jsr/detail?id=199), `javax.tools`.) It is discovered by `ServiceLoader` and enabled with `-Xplugin:"GlassBox policy=file:… scope=test access=file:…"`; `file:` URIs survive javac’s whitespace splitting. A `TaskListener` runs on `ANALYZE` events, when identifiers are bound and overloads resolved. Coexistence with other javac plugins and processors (Error Prone, NullAway, Lombok) is not covered by GlassBox’s test suite. [Source]

`AccessChecker` classifies each use as `read`, `write` (both for compound assignment and `++`), `call`, `new` (including `super(…)`, `this(…)`, `Foo::new`), `reference` or `extend`, then applies one filter: **an access is checked only if it would not have compiled against the original visibility.** The `access=` files list each opened element *before* the change, and `originallyAccessible` approximates JLS §6.6 (private: same outermost class; package: same package; protected: same package or a subtype relation through the accessing class or an enclosing class, without §6.6.2.1’s qualifier-type restriction). The approximation errs toward “accessible”: a protected access from a test subclass through a sibling-type qualifier, which would not have compiled before opening, is not rule-checked. [Source + Inferred]

Accesses that pass the filter are judged against the project’s `access` rules (`GB0202`), the element’s own rules such as `testClasses = "{outer}Test"`, and its allowed access kinds (`GB0206`). Rules bind to the top-level class around the access, so lambdas, anonymous and JUnit `@Nested` classes count as their outer test. For `PACKAGE` visibility no plugin logic is needed: the copy carries package access and javac’s §6.6 check enforces it. [Source]

On main compilation the plugin only reports. `GlassBoxPluginTest` compiles with and without it for `--release` 17, 21 and 25 (those the running JDK supports), plus the running JDK’s own release when it is newer than 25, and requires byte-identical class files. [Source]

An annotation processor ([JSR 269](https://jcp.org/en/jsr/detail?id=269)) was rejected because it cannot see attributed method bodies, a post-compile bytecode check because it loses source positions. [Documented]

---

## 5. Behaviour preservation

### 5.1 Virtual dispatch after JEP 181

![Sequence diagram: with fee() private, invokevirtual selects Order.fee directly; once opened, the subclass method ExpressOrder.fee overrides it; DispatchAnalyzer reports GB0301.](images/gb-04-dispatch.png)

Before Java 11, javac called private methods with `invokespecial`, which performs no virtual lookup. [JEP 181](https://openjdk.org/jeps/181) (nest-based access control) allowed `invokevirtual` and `invokeinterface` for private nestmate instance methods, and javac 11+ emits `invokevirtual` for `this.m()`. Method references such as `this::m` followed later: javac 11 still emits a `REF_invokeSpecial` handle, javac 16 and 21 emit `REF_invokeVirtual`; the change came in JDK 15, together with JEP 371 (hidden classes). [External for the rule and the JDK 15 attribution; Observed on javac 11, 16 and 21] In the `gradle-basic` build, `lambda$price$0` calls the private `applyDiscount` with `invokevirtual #64 // Method applyDiscount:(…)Ljava/math/BigDecimal;` [Observed]. Correct behaviour then rests on [JVMS §5.4.6](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.6): “If mR is marked ACC_PRIVATE, then it is the selected method.” [Spec]

Remove `ACC_PRIVATE`, and selection falls through to overriding ([§5.4.5](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.5)):

```java
class Order {
    public BigDecimal total() { return net().add(fee()); }   // invokevirtual Order.fee()
    @GlassBox private BigDecimal fee() { return FLAT_FEE; }
}
class ExpressOrder extends Order {
    BigDecimal fee() { return EXPRESS_FEE; }   // not an override in production (JLS §8.4.8)
}
```

In the opened copy, `new ExpressOrder().total()` adds `EXPRESS_FEE` instead of `FLAT_FEE`: the test exercises code production never runs, a fragile-base-class effect introduced by test tooling.

`DispatchAnalyzer` considers every planned non-static method that was private or package-private and not accepted, and reports `GB0301` (error) in three cases [Source]:

1. A subclass declares the same name and descriptor and would override **only after** opening (private, or package-private with the subclass in another package), **and** virtual call sites to the method exist.
2. A subclass inherits a default method of the same signature from an interface the opened class does not implement; the now-public class method would win ([JLS §8.4.8](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.8)). Skipped if a non-private method is declared in between.
3. A private interface instance method becomes a default method; an implementer that declares or inherits the signature overrides it, and a second interface with the same default conflicts.

Call sites are `INVOKEVIRTUAL` and `INVOKEINTERFACE` instructions and `H_INVOKEVIRTUAL`/`H_INVOKEINTERFACE` handles in `invokedynamic` bootstrap arguments and `ldc`; `INVOKESPECIAL` is not recorded. Because the analyzer runs before test compilation, test-side classes are covered by the javac plugin instead: `TestCodeChecker` reports `GB0301` for a test class that declares a method with the signature of an opened method it could not override before. [Source]

**A documentation gap.** `semantics.md` says class files for Java 10 and older produce no report because those compilers called private methods with `invokespecial`. `DispatchAnalyzer` has no version check (`ClassFiles.NESTMATES_MAJOR = 55` is unused), so the statement holds at most for case 1 with a private method, and only when no class calls a same-signature method on the owner or a subclass virtually: `hasVirtualCallSites` also counts `invokevirtual` sites whose owner is a subclass, such as `ExpressOrder.fee()`. Package-private methods are called with `invokevirtual` in every class-file version, so case 1 still fires for them; cases 2 and 3 do not depend on call sites at all. All three are reported for old class files too. [Source + Inferred]

### 5.2 Framework proxies

Proxy frameworks are dispatch one level up. Spring’s proxies never intercept private methods: JDK proxies intercept public interface methods, CGLIB proxies also protected and, if necessary, package-visible methods, and since Spring 6.0 `@Transactional` applies to the latter by default. Serializers bind public fields; JPA and CDI scan by visibility. `FrameworkAnalyzer` reports `GB0302` when an opened element or its declaring class carries an annotation under `Policy.DEFAULT_FRAMEWORK_PACKAGES`: `org.springframework.`, `jakarta.persistence.`, `javax.persistence.`, `jakarta.transaction.`, `javax.transaction.`, `jakarta.ejb.`, `jakarta.json.bind.`, `com.fasterxml.jackson.`, `tools.jackson.`, `io.micronaut.`, `io.quarkus.`, `jakarta.enterprise.`, `jakarta.inject.`, `javax.inject.` The list is configurable (`frameworkPackages`). Both conflicts can be accepted per element (`accept = GlassBox.OVERRIDE` or `FRAMEWORK`), only with a reason (`GB0110`); `allowAccept = false` forbids acceptance. [Source + External]

### 5.3 Mock frameworks

Mockito cannot stub a method the test cannot name; once opened, it can. With the inline mock maker (Mockito’s default since 5.0) the class’s own calls to the stubbed method are intercepted because the method body is instrumented; with the subclass mock maker, because those calls are `invokevirtual`. Either way, a stub of a formerly private helper on a spy also applies **inside** the class: useful, and a semantic difference to production. Runtime-generated mock classes are outside `GB0301`. [External + Inferred]

---

## 6. `@GlassBoxFor`: library internals as declared capabilities

![Activity diagram: glassboxScanTest parses test sources, glassboxLibrariesTest copies and opens the declared library jar, the copy replaces the original on the test class path only, and the javac plugin restricts access to the declaring test class.](images/gb-05-glassboxfor.png)

A library class cannot carry `@GlassBox`, so the declaration moves to the consumer: a test field, parameter or local variable (its declared type is opened), or the test class (`type`, `typeName`). Member selectors are full-match regular expressions (`methods`, `fields`, `constructors`, `types`); `inherited = true` extends matching to superclasses in the same class-path entry. [Source]

**Staged compilation.** The opened jar must exist before tests compile, but declarations live in tests. `glassboxScan<Suite>` parses test sources without attributing them and resolves type names as javac would (same file, single-type imports, package, on-demand imports, `java.lang`, qualified names). Hence values must be literals (`GB0205`) and the declared type written out (no `var`). [Documented + Source]

**Copying.** `LibraryTransformer` copies each class-path entry that declares a named type **as a whole**, jar to jar or directory to directory, rewrites only matching members, and runs `DispatchAnalyzer` and `FrameworkAnalyzer` over the copy. Jars are written with a fixed entry timestamp (1980-02-01). [Source]

- **Signed jars:** signature files (`META-INF/*.SF|RSA|DSA|EC`, `SIG-*`) and the per-entry `*-Digest` manifest attributes are removed, because changed bytes invalidate them ([JAR File Specification](https://docs.oracle.com/en/java/javase/21/docs/specs/jar/jar.html#signed-jar-file)); `GB0304`, a warning that can be raised to error. [Source]
- **Modules** ([JSR 376](https://jcp.org/en/jsr/detail?id=376), [JEP 261](https://openjdk.org/jeps/261)): a public member of an unexported package stays inaccessible across modules. `ModuleExports` rewrites the copy’s `module-info.class`: packages with opened elements are exported, and a qualified export of such a package becomes unqualified. The same applies to your own module for black-box test modules; white-box tests patched in with `--patch-module` need only the flags. [Source + Documented]
- **Union:** one copy per suite serves all test classes, so it contains the union of declarations; a conflict is accepted only if every declaration accepts it. [Documented]

**Scoping as a capability.** `AccessChecker.covers` walks from the accessing class outward through its enclosing classes and admits the access if one of them is the declaring class or a subtype of it; anything else is `GB0201`, naming the declarers. Holding the declaration is holding the capability: least privilege (Saltzer and Schroeder, 1975), per test class. [Source]

**Upgrades.** [Hyrum’s Law](https://www.hyrumslaw.com/) predicts that tests will come to depend on library internals. GlassBox does not prevent that; it converts the dependency from an undeclared run-time string into a declared, compile-checked one. A rename is `GB0203` at the declaration when the pattern no longer matches any member (`GB0207` if only a superclass matches); with a broad pattern such as `get.*` it surfaces as `cannot find symbol` at every use. Retyping typically fails with incompatible types; signature changes fail overload resolution. [Source + Inferred]

![Diagram: the same library rename, two outcomes. Reflection compiles, then fails at run time or passes silently; GlassBox fails with GB0203 and a compile error at the line, before tests run.](images/gb-02-rename-timeline.png)

Not openable (`GB0204`): JDK classes, classes of the project or its tests (use `@GlassBox`), types not on the test class path, annotation types, local and anonymous classes, `var`, arrays, primitives.

---

## 7. Release isolation

![Flowchart: for every class entry of every checked archive, three rules lead to GB0601: bytes equal an opened class; same name with wider access; main-jar class differing from the compiler output.](images/gb-08-leak-verify.png)

Isolation rests on three layers, the last of which does not trust the first two:

1. **Separate output.** Opened bytes are never written into a main output, `target/test-classes` or a dependency.
2. **Scoped wiring.** §3: specific Gradle tasks, specific Maven mojo executions, always restored.
3. **Verification.** `LeakVerifier` reads every `.class` entry of every checked archive (nested jars are not opened) and reports `GB0601` if (a) its bytes equal an opened class; (b) it has the name of an opened class, its bytes differ from the original, and `AccessSummary.widens` finds any class, inner-class, field or method visibility wider than the original, which catches copies rewritten under the same name; or (c) it is in the main artifact, exists in the compiler output, and differs from it (`module-info.class` excepted, because packaging adds `ModulePackages`). [Source]

Entries below `BOOT-INF/classes/` and `WEB-INF/classes/` are compared by their path after that prefix; only files starting with `PK\3\4` or `PK\5\6` are read. Gradle checks every `Jar` task output (`jar`, `war`, `bootJar`, `shadowJar`); Maven the main and attached artifacts plus `additionalArtifacts`. `PolicySettings` rejects any severity other than `error` for `GB0601`. `TestApiVerifier` adds `GB0212` for GlassBox’s test API or engine on the main runtime class path or inside an artifact, including nested `BOOT-INF/lib` and `WEB-INF/lib` jars. [Source]

Empirically, `gradle-basic` produced `leaks: []` over main, sources and javadoc jars, and `PriceCalculator.class` in the main jar has the SHA-256 of the compiler output. `GoldenReleaseTest` (Gradle TestKit, four examples) requires byte-identical main, sources and javadoc jars with and without GlassBox; the `MavenGoldenTest` build task (`maven-basic`, `maven-jpms`, baseline `package -Dmaven.test.skip=true -Dglassbox.skip=true`) requires every produced jar to be byte-identical. [Observed + Source]

What the verifier does **not** cover [Source + Inferred]:

- **Relocated copies.** Rule (b) matches by entry name; a shaded class relocated into another package is not matched.
- **Nested archives.** `LeakVerifier` does not open `BOOT-INF/lib/*.jar` or `WEB-INF/lib/*.jar`; an opened `@GlassBoxFor` library copy nested there would not be reported.
- **Non-`Jar` outputs.** Gradle `Zip`/`Tar` tasks (`distZip`), container images built from class directories (Jib), unattached Maven assemblies not listed in `additionalArtifacts`. None reads the opened directory under default wiring, but none is checked.
- **Builds that do not run it.** Verification runs in `check` and before `publish*` tasks on Gradle, and in Maven’s `verify` phase. `gradle assemble`, `mvn package` and upload tasks not named `publish*` (for example `artifactoryPublish`) do not run it; `-x verifyGlassBoxNoLeak` (Gradle) or `<skip>` on the Maven verify execution bypass it without `GB0602` (Maven’s `glassbox.skip` also skips the transformation, so nothing is opened).

---

## 8. Security analysis

### 8.1 Threat model

GlassBox’s [threat model](https://github.com/macstab/glassbox/blob/main/docs/release-safety.md#threat-model) treats sources, annotations and build configuration as trusted: they already control the build. The protected boundary is between **test-only and published output**. In scope: an opened class, or a copy with widened access flags, in a published artifact despite verification; making the check pass or skip on a leaking build other than through `failOnLeak = false`, or that switch without `GB0602`; agent weaving that changes an access decision for main code or for test code the policy does not allow; code execution or path traversal from a crafted `policy.json`, annotation value or other project input; unsafe or non-consensual startup-file edits; tampered release assets or a compromised build or publishing pipeline. Out of scope: access the project itself configured; an IDE, build tool or machine an attacker already controls; third-party code. [Documented]

Measured against that model, the bypasses at the end of §7 are ambiguous: the model trusts build configuration, yet lists “making the check … skip … other than through `failOnLeak = false`” as in scope, which literally covers `-x verifyGlassBoxNoLeak` and `<skip>`. Either way they are silent: unlike `failOnLeak = false`, `-x verifyGlassBoxNoLeak` and `<skip>` on the verify execution log no `GB0602` and no warning (Maven `<skip>` prints only an INFO line, “GlassBox is skipped”; Gradle `-x` prints nothing), so they are easy to miss in build logs, and upload tasks not named `publish*` do not depend on verification at all. Making every bypass visible is the obvious next step for the library.

### 8.2 Claims, scopes, evidence and limits

**C1: No opened class reaches a checked archive, and every main-jar class that exists in the compiler output is byte-identical to it.** *Scope:* archives of Gradle `Jar` tasks, Maven main, attached and listed artifacts, in builds that run verification. *Evidence:* `LeakVerifierTest`, `GoldenReleaseTest`, `MavenGoldenTest`, invoker tests `basic`, `leak`. *Limits:* everything in §7’s “not covered” list.

**C2: Other modules never compile or run against opened classes.** *Scope:* Gradle project dependencies, Maven reactor modules. *Evidence:* `CheckoutTest` in `gradle-multimodule`, invoker test `reactor` (`test-compile`, then `verify`). *Limits:* a build script that adds the opened directory to another project’s class path; that is trusted configuration.

**C3: Tests do not silently run code production would not run.** *Scope:* dispatch changes among compiled classes and test classes, annotations under configured framework prefixes. *Evidence:* invoker test `dispatch-conflict`, analyzer unit tests. *Limits:* runtime-generated subclasses (mocks, proxies of unlisted frameworks), visibility-reflective consumers, `serialVersionUID`, and the `private final` case without call sites (§2.3, §2.6).

**C4: Only intended test classes use opened elements.** *Scope:* test sources compiled with the javac plugin. *Limits:* `javacPlugin = false` removes all narrowing and logs nothing; protected accesses that §6.6.2.1 would have rejected are not rule-checked (§4); Eclipse, VS Code and NetBeans apply a subset of the rules (§10); the build is authoritative.

**C5: No GlassBox code runs in production.** *Evidence:* main code may use only `glassbox-annotation` (`@GlassBox`, `CLASS` retention; `@GlassBoxAudit`, `SOURCE` retention; no executable code), enforced by `GB0212`. *Limits:* `allowGlassBoxInMain = true` (or `GLASSBOX_ALLOW_GLASSBOX_IN_MAIN`) downgrades `GB0212` to a warning.

**C6: IDE agents never make a rejected main-code access legal.** *Evidence:* the visibility hooks have the form `visible || decide(…)`, act only for files under the build’s test source roots, and return the compiler’s answer on any `RuntimeException` or `LinkageError` (`JdtHook`, `JavacHook`, `TestSources`). *Limits:* before the first build writes `policy.json`, test roots are inferred from `src/<set>/(java|kotlin|groovy|scala)/` with `<set>` other than `main`, so production code in other source sets (for example `src/java11/java`) counts as test code until then.

### 8.3 Auditability, not injection resistance

A tempting claim is that GlassBox “prevents injection” compared with reflection. Under the model above, it does not: the string in `getDeclaredField("retries")` is a source literal, exactly as trusted as the literal in `@GlassBoxFor(fields = "retries")`, and anyone who can change one can change the other. The real gain is **auditability**. Every internal a test depends on is declared, resolved at build time, type-checked by javac, scoped to a test class and listed in a machine-readable report (Gradle `main.json`, `<suite>-libraries.json`; Maven `report.json`, `libraries.json`). With reflection, the same inventory exists only implicitly, spread across strings, helpers and `--add-opens` flags. [Inferred]

One verified side effect matters for confidentiality: the `@GlassBox` reason has `CLASS` retention and ships as a `RuntimeInvisibleAnnotations` attribute ([§4.7.17](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.7.17)); `javap` on the published class shows `"the cache is cleared between scenarios"`. Reasons must not contain sensitive information. `@GlassBoxAudit` (risk, ticket) has `SOURCE` retention and never reaches a class file; GlassBox 1.1 neither reads nor evaluates it (`GB0108`, `GB0109` are reserved). [Observed + Source]

### 8.4 The IDE agents are the largest attack surface

GlassBox’s own run-time footprint is zero in production, but in Eclipse, VS Code and NetBeans it installs a `-javaagent` with the full privileges of the IDE or language-server process. Its integrity rests on release signing (`.asc`), `SHA256SUMS` and the build-provenance attestation of the release pipeline; verify them before installing from a mirror. The VS Code option *This Workspace Only* writes `-javaagent` into workspace settings, which can be committed and offered to every colleague who opens the repository; prefer user scope. After uninstalling the Eclipse or NetBeans plugin, the `-javaagent` line stays in `eclipse.ini` or `netbeans.conf` and must be removed by hand [Documented]; if the agent copy in `~/.glassbox/agents/` is deleted first, the IDE fails to start, because the JVM aborts on a missing `-javaagent` jar [Inferred]. Inside the IDE, the trust assumption of §8.1 is weaker: the agents read `policy.json` from whatever project is open, even one whose build was never run. A crafted `policy.json` is explicitly in scope of the threat model; whether the IDEs’ workspace-trust mechanisms gate the agents is not documented.

---

## 9. Governance in regulated environments

Regulated engineering requires exceptions to be justified, bounded, attributable and time-limited. The **reason** is part of the annotation and of the build report; `accept` without one is `GB0110`. **Bounds** are deny and access rules (`GB0106`, `GB0107`, `GB0202`) in a policy whose invalid values fail the build before anything runs. **Attribution** is the per-test `@GlassBoxFor` declaration plus version control; `@GlassBoxAudit` records risk and ticket in source but is not processed in 1.1. **Expiry** is `until` on `@GlassBox` (on `@GlassBoxFor` it is rejected with `GB0103`), compared by Semantic Versioning precedence: `GB0502`, and with `closeExpired` the element is no longer opened. Weakenings (`failOnLeak = false`, `javacPlugin = false`, `allowGlassBoxInMain`, `glassbox.skip`, lowered severities) are named switches, greppable in build files; `-D`/`-P` flags and the `GLASSBOX_ALLOW_GLASSBOX_IN_MAIN` environment variable live in CI configuration. Only `failOnLeak = false` and `allowGlassBoxInMain` log a warning on every build. Option reference: [configuration.md](https://github.com/macstab/glassbox/blob/main/docs/configuration.md). [Source + Documented]

---

## 10. IDE integration

![Diagram: IntelliJ uses its JavaErrorFilter extension point; Eclipse and VS Code use the glassbox-jdt agent on ECJ; NetBeans uses the glassbox-javac-agent on nb-javac; all read policy.json; a shared fix engine provides quick fixes.](images/gb-06-ide.png)

IDEs compile **sources** with their own front ends, so without integration every use of an opened member in a test is an editor error while the build succeeds.

- **IntelliJ IDEA** (from 2025.2): `GlassBoxErrorFilter` implements the `JavaErrorFilter` extension point and suppresses `ACCESS_PRIVATE`, `ACCESS_PROTECTED`, `ACCESS_PACKAGE_LOCAL` (for opened members), inaccessible-type errors and sealed-extension errors for unsealed types, in test code only. It reads `@GlassBoxFor` also from parameters and locals and applies `allow`/`deny`. No agent. [Source + Documented]
- **Eclipse and VS Code** (ECJ via jdt.ls): ECJ has no such extension point, and suppressing markers would leave completion and navigation broken, because its bindings would still say “not visible”. A Java agent weaves `canBeSeenBy(…)`, `SourceTypeBinding.isNestmateOf` and the sealed-type problem reporters. The visibility hooks have the form `visible || decide(…)` and can only widen; the sealed-type hooks can only drop a problem; a guard completes `setSuperClass`/`setSuperInterfaces` after an ECJ `NullPointerException` ([eclipse.jdt.core#5821](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5821)). GlassBox’s tests reproduce it on ECJ 3.46.100, and its documentation states it is still present in 3.47; the upstream fix was merged in December 2026 and is not yet in a release. [Source + Documented + External]
- **NetBeans** (nb-javac): the same approach on `Resolve.isAccessible` and `Log.report(JCDiagnostic)`. [Source]

**Crossing class loaders.** The woven classes live in an OSGi bundle or a NetBeans module class loader, neither of which delegates to the system class loader holding the agent, or in the named module `jdk.compiler`, which cannot read the agent’s unnamed module. `HookLoader` prepends to `<clinit>`: `try { glassbox$hooks = (MethodHandle[]) Class.forName(hook, false, ClassLoader.getSystemClassLoader()).getMethod("handles").invoke(null); } catch (Throwable e) {}`, with hand-written stack map frames so the original initializer’s frames stay valid. Reflection crosses the boundary once and needs no module readability; afterwards the compiler calls plain `MethodHandle`s. A failure leaves the field `null` and the compiler unmodified: a fail-safe default. Handles are not passed through system properties, because NetBeans copies properties as strings, which broke its platform setup in an earlier version. [Source + Documented]

All four offer quick fixes (open for all tests, for one test class, or with `@GlassBoxFor`), declaration diagnostics with rule ids, a reflection-to-Java rewrite (`ReflectionTestUtils`, commons-lang3 `FieldUtils`/`MethodUtils`/`ConstructorUtils`, Mockito/PowerMock `Whitebox`, `getDeclared*` with `setAccessible(true)`), and markers for opened members: use counts in Eclipse, VS Code and NetBeans, a gutter icon listing the tests in IntelliJ. Eclipse, VS Code and NetBeans read `@GlassBoxFor` only from fields and the test class and leave `allow`/`deny` to the build. Tests must run through Gradle or Maven: an IDE runner executes unopened output and fails at §5.4.4 with `IllegalAccessError`. [Documented]

---

## 11. Failure modes and version gates

Every failure has a stable, never-reused rule id, reported at the source line by the javac plugin or with file context by transformation and verification: `GB01xx` invalid declarations, `GB02xx` test access, `GB03xx` transformation (dispatch, framework, class-file version, signatures), `GB05xx` governance, `GB06xx` release safety. All severities are configurable except `GB0601` (always `error`) and `GB0602` (always logged when `failOnLeak = false`). Catalogue with triggers and fixes: [rules.md](https://github.com/macstab/glassbox/blob/main/docs/rules.md).

Two version gates exist. Class files above major version 72 (Java 28) are rejected with `GB0303` and no output, so a JDK upgrade beyond that requires a GlassBox upgrade [Source]. And every `until` is a gate of your own. The tested matrix is JDK 17, 21, 25 and 27; Gradle 8.13, 8.14.8 and 9.9.3; Maven 3.9.16 and 4.0.0-rc-7; IntelliJ from build 252; ECJ 3.47; NetBeans 32. [Documented]

---

## 12. Alternatives, compared fairly

The strongest conventional baseline is not reflection but **package-private members with same-package tests**, enforced by ArchUnit or IntelliJ’s test-only inspection: compile-time checked, refactoring-safe, no tooling in the build. Its cost is real but bounded: the shipped bytecode is wider, every class in the package can link to the member, enforcement comes from separate tooling rather than the compiler or the JVM, and it does not reach third-party internals.

- **Black-box tests only.** Full encapsulation and refactoring freedom; indirect setup for helper edge cases, no access to library state. The right default for behaviour.
- **Reflection (`setAccessible`, `ReflectionTestUtils`).** No build step, no production change. Untyped, run-time failure, invisible dependency inventory; `--add-opens` on the module path.
- **`MethodHandles.privateLookupIn`.** Typed at the handle level, fast when the handle is a constant (`static final`), but still string-addressed, run-time-failing and module-restricted. Since JDK 18, core reflection itself is implemented on method handles ([JEP 416](https://openjdk.org/jeps/416)).
- **Manifold `@Jailbreak`.** Compile-time-checked syntax, so renames become compile errors too; the access is performed reflectively at run time, and its javac plugin works on javac internals (`com.sun.tools.javac`), so it must track javac releases; GlassBox’s plugin uses only exported APIs (§4).
- **AspectJ privileged aspects.** Compile-time-checked access to private members through woven accessors; the closest prior art. The cost: the woven target classes must be kept out of the shipped artifact, the problem GlassBox’s separate output and verifier solve.
- **PowerMock.** The historical answer for private and static members; unmaintained since 2.0.9 (2020), and on JDK 17+ it needs extensive `--add-opens` and breaks on many paths.
- **Groovy / Spock.** Dynamic Groovy ignores `private`, so Spock specifications call private members with plain syntax, but without static type checking (`@CompileStatic` rejects private method calls, and since Groovy 4 private field access; Groovy 2.x and 3.x fall back to dynamic property access for fields) and with failures at run time, like reflection.
- **Java agents on the test JVM.** Fix run-time access, but javac never sees them, so test sources still do not compile.
- **Weaving production bytecode** (AspectJ compile-time weaving; Mixin and access transformers at load time). Powerful, but the woven bytes or the weaving rules ship; a different problem.
- **Refactoring.** Often the best long-term answer for your own code; unavailable for third-party internals.

Other ecosystems settled the underlying question in the language: Kotlin’s `internal` is visible to the module’s test source set, .NET has `InternalsVisibleTo`, Go places `_test.go` files in the package, Rust compiles `#[cfg(test)]` modules inside the crate. All treat tests as insiders. GlassBox brings that to Java without declaring anything in production metadata beyond the `CLASS`-retention `@GlassBox` annotation.

---

## 13. Assumptions and limits, consolidated

- Tests run through Gradle or Maven; Bazel, sbt and Ant are not supported.
- Main sources are not on the test compilation’s source path (true for default Gradle and Maven setups).
- The javac plugin is enabled; otherwise §4 and §6 scoping does not exist.
- Test code is Java; for Kotlin-compiled classes, kotlinc reads visibility from `@kotlin.Metadata`, and the javac plugin does not run on Kotlin.
- `@GlassBoxFor` values are literals and declared types explicit.
- Class files are at most major version 72.
- Maven Failsafe needs an explicit `classesDirectory` (§3.2); JaCoCo aggregation is not rewired (§3.1).
- Artifacts that must be verified are produced by checked tasks, in builds that run verification (§7).
- Behaviour in the test run differs where §2.6 says it does.
- Integration with other build-time tools that read class directories (PIT, Spring AOT test processing, GraalVM native tests, Quarkus test class loading; for Gradle `java-test-fixtures` only the policy’s test-source roots are tested) and with other javac plugins is not covered by GlassBox’s tests.
- `@GlassBox` reasons are not secret.

---

## References

**Specifications (Java SE 21 editions)**
- JLS §4.12.4 final Variables; §6.6 Access Control; §8.4.8 Inheritance, Overriding, and Hiding; §8.9 Enum Classes; §12.4.1 When Initialization Occurs; §13.1 The Form of a Binary; §14.11.3 Execution of a switch Statement; §15.6 Normal and Abrupt Completion of Evaluation; §15.28.2 Run-Time Evaluation of switch Expressions; §17.5 final Field Semantics: https://docs.oracle.com/javase/specs/jls/se21/html/index.html
- JVMS §4.1 The ClassFile Structure; §4.5 Fields; §4.6 Methods; §4.7 Attributes; §4.7.4 StackMapTable; §4.7.6 InnerClasses; §4.7.17 RuntimeInvisibleAnnotations; §4.7.31 PermittedSubclasses; §4.10.1 Verification by Type Checking: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html
- JVMS §5.3.5 Deriving a Class from a class File Representation; §5.4.4 Access Control; §5.4.5 Method Overriding; §5.4.6 Method Selection: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html
- Java Object Serialization Specification, §4.6 Stream Unique Identifiers: https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/class.html#stream-unique-identifiers
- JAR File Specification, Signed JAR File: https://docs.oracle.com/en/java/javase/21/docs/specs/jar/jar.html#signed-jar-file

**JSRs and JEPs**
- JSR 199 Java Compiler API: https://jcp.org/en/jsr/detail?id=199
- JSR 269 Pluggable Annotation Processing API: https://jcp.org/en/jsr/detail?id=269
- JSR 376 Java Platform Module System: https://jcp.org/en/jsr/detail?id=376
- JEP 181 Nest-Based Access Control: https://openjdk.org/jeps/181
- JEP 238 Multi-Release JAR Files: https://openjdk.org/jeps/238
- JEP 261 Module System: https://openjdk.org/jeps/261
- JEP 395 Records: https://openjdk.org/jeps/395
- JEP 403 Strongly Encapsulate JDK Internals: https://openjdk.org/jeps/403
- JEP 409 Sealed Classes: https://openjdk.org/jeps/409
- JEP 411 Deprecate the Security Manager for Removal: https://openjdk.org/jeps/411
- JEP 416 Reimplement Core Reflection with Method Handles: https://openjdk.org/jeps/416
- JEP 486 Permanently Disable the Security Manager: https://openjdk.org/jeps/486

**Tools**
- ASM: https://asm.ow2.io/
- JaCoCo, Class Ids: https://www.jacoco.org/jacoco/trunk/doc/classids.html
- Manifold `@Jailbreak`: https://github.com/manifold-systems/manifold/tree/master/manifold-deps-parent/manifold-ext

**Literature**
- Hyrum Wright, Hyrum’s Law: https://www.hyrumslaw.com/
- Michael C. Feathers, *Working Effectively with Legacy Code*, Prentice Hall, 2004.
- Kent Beck, *Smalltalk Best Practice Patterns*, Prentice Hall, 1997 (Execute Around Method).
- Jerome H. Saltzer, Michael D. Schroeder, “The Protection of Information in Computer Systems”, *Proceedings of the IEEE* 63(9), 1975.

**GlassBox**
- Source, documentation and examples: https://github.com/macstab/glassbox

---

## About the Author

**Christian Schnapka** has spent 30 years on backend systems: Java, C++, cloud, and the architecture underneath all three, as technical lead in most of the teams along the way. He is the author of GlassBox and publishes under **[Macstab](https://macstab.com)**, the company he works for. Based in Wentorf bei Hamburg, Germany.

[GitHub](https://github.com/macstab) · [YouTube](https://www.youtube.com/@MacstabEngineering) · [LinkedIn](https://www.linkedin.com/in/christian-schnapka/) · [macstab.com](https://macstab.com)
