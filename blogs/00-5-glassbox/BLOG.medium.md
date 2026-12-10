<!-- MEDIUM ARTICLE (EN), PART 1 OF 2 — paste-ready. Gist this file → markdowntomedium.com → paste into Medium.
     Topics to set in Medium (max 5, in this order): Java · Software Testing · JVM · Software Engineering · Programming.
     Images use relative paths (images/…); upload each one in the Medium editor at the marked position.
     No tables: Medium renders none.
     The Part 2 links point to BLOG.md on GitHub; swap them for its Medium URL once Part 2 is live.
     Verified against GlassBox 1.1.0 (tag 1.1.0 = cb59959; Java sources identical at a18ea18).
     Quick start verified on 2026-12-10 in fresh projects outside the repository, with artifacts from Maven Central
     and the Gradle Plugin Portal: Gradle 9.9.3 and Maven (repository wrapper), JDK 25 toolchain, both green.
     This comment is invisible after conversion. -->

# Test Private Java Code Directly: No Reflection, No Wider API, Nothing Changed in What You Ship

*GlassBox, Part 1 of 2: how rewriting access flags in a test-only copy of your class files lets tests call private members as plain, compiler-checked Java, and why the artifacts you ship stay exactly as javac produced them.*

![The GlassBox logo, a teal glass cube with an amber crystal, bursting out of shattered glass panes engraved with reflection calls such as setAccessible and getDeclaredField, with the caption “GlassBox. Test private code directly.”](images/header.png)

> **Part 1 of 2, the introduction.** Problem, idea, usage, safety model, and a quick start you can follow in minutes. **[Part 2](https://github.com/macstab/macstab-publications/blob/main/blogs/00-5-glassbox/BLOG.md)** is the specification-level deep dive. *Disclosure: I am the author of GlassBox.*

---

## Tests that stopped testing

A Dependabot pull request bumps a payment library from 4.2 to 4.3. Every test passes; the change is merged. Over the following weeks, `CheckoutTest` fails intermittently in CI, where test classes run in parallel forks, and nobody can reproduce it locally.

The cause is a helper written two years earlier to reset the library’s internal response cache between tests:

```java
try {
    ReflectionTestUtils.setField(client, "cache", new HashMap<>());
} catch (IllegalArgumentException e) {
    log.warn("could not reset cache", e);   // "it’s only a test helper"
}
```

Version 4.3 renamed the private field to `responseCache`. The library was entitled to: the field was private. Since then, the helper has thrown on every call, its warning has gone unread, and the cache has leaked state from one test into the next. No test failed with a clear error. The tests quietly stopped testing what their names promise, and started depending on execution order.

Without the `catch`, the failure would at least have been loud: `IllegalArgumentException: Could not find field 'cache'`, at run time, one call site at a time. Either way, the compiler could not help, because `"cache"` is a string.

![A laptop with a reflection-based test on screen; heavy chains and a padlock engraved “setAccessible” burst apart in teal light.](images/break-free.png)

---

## Three conventional answers, and what each one costs

**1. Test only through the public API.** This is the right default. Tests coupled to internal structure break when you restructure. It becomes expensive when a public method delegates to several private helpers with their own edge cases: to reach one edge case in the third helper, a test must first steer its input through the first two. Every test becomes indirect, and every new edge case multiplies the setup. Coverage then reports helper code as *executed*, not *asserted*; mutation testing (for example, PIT) makes that gap visible.

**2. Widen the production API.** Make the member package-private, perhaps with Guava’s `@VisibleForTesting`. Tools can flag test-only members used from production code (IntelliJ has an inspection for it, Android Lint checks Guava’s and AndroidX’s variants, ArchUnit can enforce it), but that enforcement comes from separate tooling, not from the compiler or the JVM: in the shipped bytecode, every class in the package can still link to the member. It is a mild form of what David Heinemeier Hansson called *test-induced design damage*: code changed solely to accommodate testing.

**3. Use reflection.** `Field.setAccessible(true)`, Spring’s `ReflectionTestUtils`, `MethodHandles.privateLookupIn`. Production stays untouched, but member names become strings and type errors become run-time exceptions. For your own code on the class path this needs no extra flags; on the module path, or for JDK classes, deep reflection into a package that is not opened fails (`InaccessibleObjectException` from `setAccessible`, `IllegalAccessException` from `privateLookupIn`) unless the test JVM gets `--add-opens`. And while an IDE can sometimes resolve a literal `getDeclaredField("x")` on a known class, a rename *inside a library* is not a refactoring in your codebase: no tool updates your string.

Extracting the logic into its own (package-private) class is often right; done only so a test can reach it, it costs indirection and cohesion.

The useful distinction: **encapsulation protects production callers from depending on implementation details. Tests are not production callers.** What we want is for tests to see what the module sees, with the compiler checking every access, and with nothing changed in what ships. Each conventional answer gives up at least one of these properties. The closest prior art, AspectJ’s privileged aspects and Manifold’s `@Jailbreak`, gives compile-time-checked syntax; but AspectJ weaves accessors into the target classes, which must then be kept out of the shipped artifact, and Manifold performs the access reflectively at run time.

“We don’t test private methods” is a good default, not a law. Principles should serve the code, not be defended as sacred cows. Some logic is class-internal business logic: exposing it would turn an implementation detail into API, which is far worse than testing it where it lives; interfaces exist for what callers may use. Some state must be reset between tests, and a setter written only for that is production API nobody should call. Some libraries keep internal state that tests must reset, with no test support for it. For these cases, the practical choices were reflection or no test at all, and no test is the worse of the two. That is why developers reach for reflection, and why a checked alternative matters.

The honest price of direct tests remains: they pin internal structure, so they break when you restructure internals. With GlassBox they break at compile time, which is the point, but it is a price.

---

## The idea: who actually enforces `private`?

When tests compile and run, `private` is enforced twice, and neither enforcer reads your main source code.

- **javac** ([JLS §6.6](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)). When your tests compile, the main sources are not part of that compilation. javac reads the compiled `PriceCalculator.class` and takes each member’s modifiers from a 16-bit field in that file, `access_flags`.
- **The JVM** ([JVMS §5.4.4](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.4)). When the test runs, the JVM checks the same flags while linking the call: a `private` member is accessible only from its own nest: the top-level class and all classes nested in it.

Reflection bypasses the second check and is invisible to the first. A Java agent that widens access at load time satisfies the second but not the first, so the test still does not compile. Widening the modifier (usually marked `@VisibleForTesting`) satisfies both by changing production.

GlassBox changes the bytes both enforcers read, **in a copy that only test compilation and test execution see**. After `javac` compiles your main code, GlassBox copies the compiled classes and rewrites the access flags of the elements you annotated. Here is a real build of the repository’s `examples/gradle-basic`, compared with `javap`:

- method `applyDiscount(…)`: `0x0002` (`ACC_PRIVATE`) → `0x0001` (`ACC_PUBLIC`)
- field `cache`: `0x0012` (`ACC_PRIVATE | ACC_FINAL`) → `0x0011` (`ACC_PUBLIC | ACC_FINAL`)
- nested class `RateKey`: its own flags `0x0030` → `0x0031`, its `InnerClasses` entry from `private static final` to `public static final`, its constructor `0x0000` → `0x0001`, its field `currency` `0x0012` → `0x0011`

Both class files keep their size (2,636 and 619 bytes). The constant pool, every method’s bytecode and the stack map frames are identical; apart from the access flags, only the order of the class-level attributes changes, which carries no meaning for the JVM. The synthetic lambda `lambda$price$0` stays private. `final` stays `final`: a test can read an opened `final` field but not assign it.

In Michael Feathers’ terms (*Working Effectively with Legacy Code*), this is a **link seam**: the same source, linked against a different artifact in a different context. The jar is built from the original compiler output; the SHA-256 of `PriceCalculator.class` inside the built jar equals that of the compiler output.

![Diagram: main sources compile once into build/classes/java/main; glassboxClasses copies them into build/glassbox/classes/main with opened flags, which only test compilation and tests read; jar reads the original, verifyGlassBoxNoLeak checks it before publish.](images/gb-01-two-worlds.png)
*Only test compilation and the test run read the opened copy. Packaging and publishing read the compiler output.*

---

## Using it

**Your own classes:** annotate what tests need, and give the reason. This is `examples/gradle-basic` from the repository, shortened:

```java
import com.macstab.glassbox.GlassBox;

public class PriceCalculator {

  @GlassBox("the cache is cleared between scenarios")
  private final Map<String, BigDecimal> cache = new HashMap<>();

  @GlassBox("discount rules are tested in isolation")
  private BigDecimal applyDiscount(BigDecimal price, RateKey key) { ... }

  @GlassBox(constructors = true)          // opens the nested type and its constructor
  private static final class RateKey {
    @GlassBox private final String currency;
    RateKey(String currency) { this.currency = currency; }
  }
}
```

The test is ordinary Java:

```java
@Test
void swissFrancsGetTheirOwnRate() {
  BigDecimal price = calculator.applyDiscount(BigDecimal.TEN, new PriceCalculator.RateKey("CHF"));
  assertEquals(new BigDecimal("8.50"), price);
}
```

You can also open records, enum members, a whole type at once (`all = true`) and sealed types that tests may extend (`unseal = true`; tests can then pass subclasses that an exhaustive `switch` in main code does not expect). You can also open less than public: `visibility = GlassBox.PACKAGE` limits use to tests in the same package, enforced by javac’s own access check.

**Classes you do not own:** declare the dependency in the test. This is `examples/gradle-glassboxfor`, shortened:

```java
import com.macstab.glassbox.api.GlassBoxFor;

class CheckoutTest {

  @GlassBoxFor(fields = "retries", methods = "normalize", reason = "retry and rounding rules")
  private final PaymentClient payments = new PaymentClient(failingGateway);

  @Test
  void stopsAfterTheConfiguredRetries() {
    payments.retries = 1;   // private in the library
    assertThrows(IllegalStateException.class, () -> new Checkout(payments).pay(BigDecimal.TEN));
  }
}
```

GlassBox opens the matching members in a copy of the library jar that only the test class path sees. Main code keeps compiling and running against the original jar.

---

## Quick start

The repository’s `examples/` directory contains six complete projects: `gradle-basic`, `gradle-multimodule`, `gradle-jpms`, `gradle-glassboxfor`, `maven-basic` and `maven-jpms`.

**1. Add GlassBox to the build.** Gradle (Kotlin DSL), adapted from `examples/gradle-basic` and `examples/gradle-glassboxfor` (which load GlassBox from the repository via `includeBuild`). In your project, everything comes from Maven Central; the `plugins {}` line needs no extra settings. A build restricted to a company mirror adds Maven Central (or the mirror) to `pluginManagement.repositories`.

```kotlin
plugins {
    java
    id("com.macstab.glassbox") version "1.1.0"
}

repositories { mavenCentral() }

dependencies {
    compileOnly("com.macstab.glassbox:glassbox-annotation:1.1.0")
    testImplementation("com.macstab.glassbox:glassbox-api:1.1.0")   // only for @GlassBoxFor
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test { useJUnitPlatform() }
```

Maven: `examples/maven-basic/pom.xml` is a complete, standalone POM; set its property `glassbox.version` to `1.1.0`. The essential parts:

```xml
<dependency>
  <groupId>com.macstab.glassbox</groupId>
  <artifactId>glassbox-annotation</artifactId>
  <version>1.1.0</version>
  <scope>provided</scope>
</dependency>
<dependency>  <!-- only for @GlassBoxFor -->
  <groupId>com.macstab.glassbox</groupId>
  <artifactId>glassbox-api</artifactId>
  <version>1.1.0</version>
  <scope>test</scope>
</dependency>

<plugin>
  <groupId>com.macstab.glassbox</groupId>
  <artifactId>glassbox-maven-plugin</artifactId>
  <version>1.1.0</version>
  <extensions>true</extensions>   <!-- required: switches the class directory for tests only -->
  <executions>
    <execution>
      <goals><goal>policy</goal><goal>transform</goal><goal>verify</goal></goals>
    </execution>
  </executions>
</plugin>
```

**2. Annotate and test,** as shown above.

**3. Build.** `./gradlew build` or `mvn verify` opens the classes, runs the tests against them and checks the archives for leaks. `build/glassbox/reports/main.json` (Maven: `target/glassbox/report.json`) lists every opened element with its old and new visibility and reason.

**4. Install the IDE plugin,** so the editor accepts what the build accepts. All files are attached to the [GitHub release](https://github.com/macstab/glassbox/releases):

- **IntelliJ IDEA 2025.2+:** *Settings → Plugins → ⚙ → Install Plugin from Disk*, select `glassbox-intellij-1.1.0.zip`. No further setup.
- **Eclipse:** *Help → Install New Software → Add*, update site `https://macstab.github.io/glassbox/updates/`. After the restart, confirm the dialog that adds the GlassBox agent to `eclipse.ini`, and restart once more.
- **VS Code** (with Red Hat’s *Language Support for Java*): *Extensions → … → Install from VSIX*, select `glassbox-1.1.0.vsix`. When asked where to add the agent, choose *For All Projects*: the workspace option writes `-javaagent` into workspace settings, which can end up in version control.
- **NetBeans 32:** *Tools → Plugins → Downloaded → Add Plugins*, select `com-macstab-glassbox-netbeans-1.1.0.nbm`, accept the notification that adds the agent to `netbeans.conf`, and restart.

Uninstalling the Eclipse or NetBeans plugin leaves the `-javaagent` line in `eclipse.ini` or `netbeans.conf`; remove it, or the IDE fails to start once `~/.glassbox/agents` is cleaned.

**5. Run tests through the build, not the IDE’s own runner.** Only the build produces the opened copy. A runner that compiles the tests itself runs them against unopened classes, and the JVM answers with `IllegalAccessError`.

- IntelliJ, Gradle project: works by default (*Build Tools → Gradle*: *Build and run using* and *Run tests using* set to Gradle).
- IntelliJ, Maven project: enable *Settings → Build, Execution, Deployment → Build Tools → Maven → Runner → Delegate IDE build/run actions to Maven*.
- Eclipse: *Run As → Gradle Test* (Buildship) or *Run As → Maven test*.
- VS Code: run the Gradle or Maven task, not *Test Runner for Java*.

Debugging works as usual: line tables are unchanged, so breakpoints in the opened classes hit.

---

## What changes when a dependency changes

With `@GlassBoxFor`, a test’s dependency on a library’s private field is no longer a string in a method call but a declaration (type, members, reason), checked against the exact library version on the class path.

When the next version renames `retries` to `maxRetries`, the build stops before any test runs. The declaration fails first (`GB0203`, if the pattern no longer matches any member); after the pattern is fixed, javac reports `cannot find symbol` at every line that still uses the old name, all at once, with file and line. A changed field type typically becomes *incompatible types*; a changed method signature fails overload resolution. The silent variant from the opening story cannot happen: there is no string to miss and no exception to swallow.

![Diagram: the same library rename, two outcomes. Reflection compiles, then fails at run time or passes silently; GlassBox fails with GB0203 and a compile error at the line, before tests run.](images/gb-02-rename-timeline.png)
*The same upgrade, two outcomes.*

The access is also scoped. Only the declaring test class, its nested classes and its subclasses may use members opened by `@GlassBoxFor`; any other test fails to compile with `GB0201`, which names the class that declared it. `@GlassBoxFor` does not make depending on library internals a good idea. It makes the dependency visible and reviewable.

---

## Is it safe? Four precise claims

**1. The opened classes do not reach your artifacts.** They live in a separate directory, never in a main output. Gradle and Maven route it only to test compilation, test runs and their coverage reports, and Maven restores its switch even if the build fails. Then, instead of trusting that wiring, GlassBox opens every archive produced by a Gradle `Jar` task (jar, war, Spring Boot jar, shaded jar) or attached to the Maven project, and fails with `GB0601` if it finds an opened class. The check runs in `check` and before every `publish*` task on Gradle, and in Maven’s `verify` phase. Its severity cannot be lowered; only the named switch `failOnLeak = false` turns it into a warning, logged on every build as `GB0602`. Builds that skip verification (`assemble`, `mvn package`, upload tasks not named `publish*`, `-x verifyGlassBoxNoLeak`, `<skip>` on Maven’s verify execution), nested jars in `BOOT-INF/lib` or `WEB-INF/lib`, and relocated shaded classes are not checked; Part 2 lists the exact scope.

**2. Opening does not silently change which method a call selects.** Suppose a subclass happens to declare a method with the same name and parameters as a private method you open. In production the two are unrelated; in the opened copy the subclass method would *override* the parent’s, and the test would run code production never runs. (Since Java 11, javac calls private instance methods with `invokevirtual`, which makes this possible; JEP 181.) GlassBox analyzes the call sites and fails the build (`GB0301`). Framework proxies get the same treatment: a Spring proxy never intercepts private methods, so opening a private `@Transactional` method would change what the test executes (`GB0302`). Per element, they can be accepted only with a written reason; lowering their severity project-wide is possible, but visible in the build configuration.

**3. Access can be narrowed to the tests that need it.** By default, any test may use an element opened with `@GlassBox`; an element opened with `@GlassBoxFor` only by the declaring test class, its nested classes and subclasses. Project rules or `testClasses = "{outer}Test"` narrow `@GlassBox` further, and a javac plugin checks every access at its source line, including the access kind (a field opened for reading cannot be assigned).

**4. Nothing runs in production.** Main code depends only on the annotation, which contains no executable code. GlassBox’s test API or engine on the main runtime class path fails the build (`GB0212`). There is no agent and no reflection at run time, and GlassBox needs no `--add-opens`.

Java access modifiers are not a security boundary against code running in the same JVM; GlassBox weakens no boundary that exists in production, because production bytes are unchanged. And the reason you write in `@GlassBox("…")` has `CLASS` retention, so it **is** present in the shipped class file, readable with `javap` though not by reflection. Do not put sensitive information into it.

---

## Your IDE

An IDE checks access against your *source*, with its own compiler, while you type. The GlassBox plugins for IntelliJ IDEA, Eclipse, VS Code and NetBeans make test sources accept what the build accepts; main sources keep every access error. IntelliJ uses its own error-filter extension point; the other three get a small Java agent in the editor’s compiler, installed after asking for consent, which only ever turns a rejected access into an allowed one, only in test sources (before the first build, every source set other than `main` counts as test code). The build stays authoritative.

All four offer quick fixes that open a member for all tests, for one test class, or, for library classes, with `@GlassBoxFor`; markers on opened members (a use count; in IntelliJ, the list of tests); and an action that rewrites existing reflection into plain Java. IntelliJ, VS Code and NetBeans also complete private members that are not opened yet and open the one you pick. The rewrite in one line:

```java
int state = (int) ReflectionTestUtils.getField(calc, "state");   // before
int state = calc.state;                                           // after; Calc gets @GlassBox
```

It recognizes Spring’s `ReflectionTestUtils`, commons-lang3 `FieldUtils`, `MethodUtils` and `ConstructorUtils`, Mockito’s and PowerMock’s `Whitebox`, and `getDeclaredField`/`getDeclaredMethod` with `setAccessible(true)`. That is the migration path: one action per reflective call.

---

## Reasons, expiry, cost

`until = "3.0.0"` fails the build once the project version reaches 3.0.0, and a policy block can forbid opening packages or members such as `password` or `token`.

At build time, a performance test requires under two seconds for 10,000 classes, 1,000 of them opened (about 0.5 to 0.9 s on GitHub’s runners); the transformation tasks are cacheable. In production the cost is zero: the bytes are javac’s.

---

## Limits, and when not to use it

- **Build tools:** Gradle and Maven only. Gradle test suites other than `test` must be listed (`glassbox { suites = listOf("test", "integrationTest") }`); coverage aggregation (`jacoco-report-aggregation`, Maven `report-aggregate`) is not rewired. With **Maven Failsafe**, GlassBox 1.1.0 compiles integration tests against the opened classes, but Failsafe runs them against the packaged jar, which fails with `IllegalAccessError`. Until that is fixed, add `<configuration><classesDirectory>${project.build.directory}/glassbox-classes</classesDirectory></configuration>` to the Failsafe plugin (verified: the integration test passes and the jar still equals the compiler output).
- **Test language:** Java. Kotlin tests are not supported: GlassBox wires only javac test compilation and enforces its rules with a javac plugin.
- **Tests see the opened visibility at run time, too.** Jackson serializes an opened field, ArchUnit rules such as “fields should be private” fail, the default `serialVersionUID` of a `Serializable` class changes, and a Mockito stub of an opened helper on a spy also applies inside the class. Give serializable classes an explicit `serialVersionUID`.
- **`@GlassBoxFor` values must be literals,** and the declared type must be written out (no `var`), because declarations are read before the tests compile.
- **Compile-time constants** (`static final` primitives and strings with a constant initializer) are inlined by javac; opening them lets tests name them, not change them. **Enum constructors** cannot be opened, and **signed jars** lose their signature in the test copy.

Do not use GlassBox to avoid design work: if a private method needs extensive setup to test, that may still point to a missing abstraction. Do not open everything with `all = true`; that recreates a too-wide API inside your test suite. And do not replace behaviour tests with direct tests. Direct tests pin the edge cases of a unit; behaviour tests pin how units compose. Use GlassBox where a private member carries logic that deserves a direct, compiler-checked test, and where library internals must be put into a defined state.

---

## Conclusion

The old trade-off existed because both enforcers of `private` read the same bytes as production. GlassBox gives tests their own bytes, leaves the shipped bytes untouched, and then checks that they stayed untouched. Test access to private members becomes ordinary Java again, visible to the compiler, the refactoring tools and code review.

**GitHub:** [github.com/macstab/glassbox](https://github.com/macstab/glassbox) · Apache 2.0 · Maven Central · tested on JDK 17, 21, 25, 27 · Gradle 8.13, 8.14.8, 9.9.3 · Maven 3.9.16 and 4.0.0-rc-7

**[Continue with Part 2, the deep dive →](https://github.com/macstab/macstab-publications/blob/main/blogs/00-5-glassbox/BLOG.md)**

---

## References

- Java Language Specification, Java SE 21, §6.6 Access Control: https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6
- Java Virtual Machine Specification, Java SE 21, §4.1, §4.5, §4.6 (class, field and method access flags): https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html
- Java Virtual Machine Specification, Java SE 21, §5.4.4 Access Control: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html#jvms-5.4.4
- JEP 181: Nest-Based Access Control (JDK 11): https://openjdk.org/jeps/181
- JEP 403: Strongly Encapsulate JDK Internals (JDK 17): https://openjdk.org/jeps/403
- David Heinemeier Hansson, “Test-induced design damage”, 2014: https://dhh.dk/2014/test-induced-design-damage.html
- Michael C. Feathers, *Working Effectively with Legacy Code*, Prentice Hall, 2004 (chapter 4, “The Seam Model”).
- Manifold, `@Jailbreak`: https://github.com/manifold-systems/manifold/tree/master/manifold-deps-parent/manifold-ext
- GlassBox documentation and examples: https://github.com/macstab/glassbox

---

## About the Author

**Christian Schnapka** has spent 30 years on backend systems: Java, C++, cloud, and the architecture underneath all three, as technical lead in most of the teams along the way. He is the author of GlassBox and publishes under **[Macstab](https://macstab.com)**, the company he works for. Based in Wentorf bei Hamburg, Germany.

[GitHub](https://github.com/macstab) · [YouTube](https://www.youtube.com/@MacstabEngineering) · [LinkedIn](https://www.linkedin.com/in/christian-schnapka/) · [macstab.com](https://macstab.com)
