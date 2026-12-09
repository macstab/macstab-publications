<!-- MEDIUM ARTICLE (EN) — paste-ready. Gist this file → markdowntomedium.com → paste into Medium.
     Topics to set in Medium (max 5, in this order): Java · Software Testing · Programming · Software Engineering · Software Development.
     Images use relative paths (images/…); upload each one in the Medium editor at the marked position.
     No tables: Medium renders none.
     The deep-dive links point to BLOG.md on GitHub; swap them for its Medium URL once that article is live.
     This comment is invisible after conversion. -->

# “We Don’t Test Private Methods” Is a Slogan. Here Is What It Costs You — and the Compile Error That Replaces It.

*GlassBox: test-only access to private members of your own classes and of the libraries you depend on. No reflection, nothing changed in what you ship, and a compiler that tells you when an upgrade breaks a test.*

![GlassBox — test private code directly](images/header.png)

---

It is Friday afternoon. Dependabot has opened a pull request: a minor version bump of a payment client library. CI is green, so it gets merged.

On Monday, a test in a completely different module turns red. The stack trace says:

```
java.lang.IllegalArgumentException: Could not find field 'retries'
    of type [null] on target object [com.acme.payments.PaymentClient@4f2b503c]
```

Somebody wrote this two years ago:

```java
ReflectionTestUtils.setField(paymentClient, "retries", 1);
```

The library maintainers renamed a private field. They were allowed to. It was private. Your test reached into it with a string, the compiler had no way to check that string, and the build found out only when the line actually ran.

That was the lucky case. The unlucky case is the test where the reflective setup sits in a helper that swallows exceptions, or behind an `if (field != null)`. That test stays green and proves nothing, for months.

This article is about removing that whole class of problem. Not with more discipline, but with a different mechanism: **the private member becomes visible to your tests at compile time, so a rename is a compile error at the exact line that uses it.** The library is called [GlassBox](https://github.com/macstab/glassbox). It is open source (Apache 2.0) and on Maven Central.

> This is the short version. The [deep dive](https://github.com/macstab/macstab-publications/blob/main/blogs/00-5-glassbox/BLOG.md) covers how javac and the JVM decide access, how the class files are rewritten, how virtual dispatch can silently change, and how every IDE is taught the same rules.

---

## The 30-second version

Your production class:

```java
public class PriceCalculator {

    @GlassBox("discount rules are tested in isolation")
    private BigDecimal applyDiscount(BigDecimal price, RateKey key) { ... }

    @GlassBox("the cache is cleared between scenarios")
    private final Map<String, BigDecimal> cache = new HashMap<>();
}
```

Your test, in `src/test/java`, is plain Java:

```java
@Test
void swissFrancsGetTheirOwnRate() {
    BigDecimal price = calculator.applyDiscount(BigDecimal.TEN, new RateKey("CHF"));
    assertEquals(new BigDecimal("8.50"), price);
}

@Test
void pricesAreCachedPerCurrency() {
    calculator.price("EUR", BigDecimal.TEN);
    calculator.price("EUR", BigDecimal.ONE);
    assertEquals(1, calculator.cache.size());
}
```

No `setAccessible`. No method names in strings. No `Object` return values to cast. Autocompletion works. *Find Usages* works. *Rename* works, and it renames the test too.

And the jar you publish? `applyDiscount` is still `private`. Byte for byte, the main jar is exactly what javac produced. GlassBox checks that on every build.

---

## Why “we do not test private methods” is wrong

Every team has heard the rule. Every team has also seen what it produces. Let’s be precise about where it comes from and where it fails.

**Where it comes from.** The original advice is good: *test behaviour, not implementation.* A test that is coupled to how something is built breaks on every refactoring and slows the team down. Somewhere along the way, that advice was compressed into a slogan: *don’t test private methods.* The slogan is easier to repeat. It is also a different statement.

**Where it fails.** `private` is not a statement about behaviour. It is a statement about *who may call this from production code.* A private method that computes a discount, parses a header, picks a retry delay or decides whether a cache entry is stale is a unit of business logic. It has inputs, outputs and edge cases. That it has only one caller today is a design decision about the API, not a reason why its logic does not deserve a direct test.

When you forbid that direct test, teams do one of three things, and all three are worse:

- **They test through the public API only.** A public method with four private helpers, each with three relevant cases, needs up to 81 combinations to reach every case from the outside. Nobody writes 81 tests. They write six, and the edge cases in the helpers stay untested. The coverage report looks fine because the lines were *executed*. They were never *asserted*.
- **They widen the production API.** `private` becomes package-private, or gets a `@VisibleForTesting` annotation. That annotation is a comment with a nicer font. The method is now callable by every class in the package, in production, forever. You traded a clean API for testability, and the trade is permanent.
- **They use reflection.** That is the Friday afternoon from the start of this article. The test compiles whether or not the member exists, and it breaks at runtime, or worse, does not break at all.

There is also an honest version of the counter-argument: *if a private method needs its own tests, extract it into its own class.* Sometimes that is exactly right. Often it is not: you create a public class with one caller, a constructor dependency, and a new name in your domain model, purely so that a test can reach it. That is not design. That is the test framework dictating your architecture.

The principle that actually holds is simpler: **encapsulation protects production callers. Tests are not production callers.** Tests are part of the module. They should be able to see what the module sees, as long as nothing they see leaks into what you ship.

That last condition is what made this hard. It is exactly what GlassBox enforces.

---

## Why you have to reach into libraries anyway

Your own private methods are half the story. The other half is code you do not own.

Real tests need to put dependencies into specific states:

- a retry counter that should be at its last attempt,
- an internal cache that must be cleared between scenarios,
- a connection pool that should look exhausted,
- a clock, a token, a session that should already be expired,
- a singleton that some other test left dirty.

Libraries rarely give you a seam for that. They should not: these are internals, and their authors are right to keep them private. But that leaves you with one tool, and it is reflection:

```java
Field f = PaymentClient.class.getDeclaredField("retries");
f.setAccessible(true);
f.setInt(client, 1);
```

Reflection has three problems, and they get worse over time:

- **It is not type-checked.** `"retries"` is a string. If the field is renamed, retyped or removed, the compiler is silent.
- **It fails late.** You learn about the break when that line runs: in CI if you are lucky, in a flaky nightly suite if you are not.
- **It fights the JDK.** If the library is a named module that does not open the package, `setAccessible` throws `InaccessibleObjectException` and you start adding `--add-opens` flags to your test JVM, which every runner and every IDE configures differently.

Every dependency upgrade turns this into a lottery. The more of your test setup relies on library internals, the more each upgrade costs.

GlassBox handles this with one annotation on the test, not on the library:

```java
class CheckoutTest {

    @GlassBoxFor(fields = "retries", methods = "normalize",
                 reason = "retry and rounding rules")
    private final PaymentClient payments = new PaymentClient(failingGateway);

    @Test
    void stopsAfterTheConfiguredRetries() {
        payments.retries = 1;                       // private in the library
        assertThrows(IllegalStateException.class,
                     () -> new Checkout(payments).pay(BigDecimal.TEN));
        assertEquals(2, attempts.get());
    }
}
```

Now upgrade the library and let it rename `retries` to `maxRetries`. The build stops before a single test runs. First the declaration itself is checked against the new jar (`GB0203`: the pattern `"retries"` matches no member of `PaymentClient`). Fix the pattern, and javac points at every line that still uses the old name:

```
CheckoutTest.java:21: error: cannot find symbol
        payments.retries = 1;
                ^
  symbol:   variable retries
```

**That is the whole point.** The upgrade no longer breaks your tests silently at runtime. It produces a compile error, at the exact line, with completion offering you `maxRetries`. Your IDE shows it red before you push.

![Same upgrade, two outcomes: reflection fails at runtime or not at all; GlassBox fails at compile time, at the line.](images/gb-02-rename-timeline.png)
*Same upgrade, two outcomes. Reflection finds out at runtime, or never. GlassBox finds out at compile time, at the line.*

The access is also scoped: only `CheckoutTest`, its nested classes and its subclasses may touch `PaymentClient.retries`. If `InvoiceTest` tries the same, it gets `GB0201` and has to declare its own dependency on that internal. Every test states which internals it relies on. That is reviewable.

---

## How it works, in one picture

The trick is not to trick the compiler. It is to give the test compiler different class files.

![One compilation, two class directories: the shipped one keeps private, the test-only copy is opened.](images/gb-01-two-worlds.png)
*One compilation, two class directories. Only test compilation and the test run see the opened one.*

1. `javac` compiles your main code exactly as before. A small javac plugin only *reports* problems; it writes nothing. That output is what goes into your jar.
2. GlassBox copies that output into a separate directory and, in the copy, changes the access flags of the annotated elements from `private` to `public`. Only the flags. The method code, the constant pool and the stack map frames stay byte for byte the same.
3. Test compilation and the test run use the copy. javac reads the copy’s class files, sees `public`, and type-checks your test like any other Java code. The JVM links against the same copy, so there is no `IllegalAccessError` at runtime.
4. `jar`, sources, javadoc and publishing keep reading the original compiler output.
5. `verifyGlassBoxNoLeak` (Gradle) or `glassbox:verify` (Maven) opens every archive the build produced and fails the build if an opened class got in. It does not trust the wiring. It checks the bytes.

For libraries, `@GlassBoxFor` does the same with a copy of the dependency jar that only the test classpath sees. The rewrite is fast: 10,000 classes in under two seconds, and it works with the Gradle build cache and configuration cache.

---

## Setup

**Gradle (Kotlin DSL):**

```kotlin
plugins {
    java
    id("com.macstab.glassbox") version "1.1.0"
}

dependencies {
    compileOnly("com.macstab.glassbox:glassbox-annotation:1.1.0")
    testImplementation("com.macstab.glassbox:glassbox-api:1.1.0")   // only for @GlassBoxFor
}
```

`./gradlew build` now runs the policy, the class rewrite, your tests and the leak check.

**Maven:**

```xml
<dependency>
  <groupId>com.macstab.glassbox</groupId>
  <artifactId>glassbox-annotation</artifactId>
  <version>1.1.0</version>
  <scope>provided</scope>
</dependency>

<plugin>
  <groupId>com.macstab.glassbox</groupId>
  <artifactId>glassbox-maven-plugin</artifactId>
  <version>1.1.0</version>
  <extensions>true</extensions>
  <executions>
    <execution>
      <goals><goal>policy</goal><goal>transform</goal><goal>verify</goal></goals>
    </execution>
  </executions>
</plugin>
```

`<extensions>true</extensions>` is required. It is what switches the class directory for test compilation and Surefire only.

A few more things you can open: nested classes, records and their components, enum members, constructors (`constructors = true`), a whole type at once (`all = true`), and sealed types that tests may extend (`unseal = true`). You can also open less than public: `visibility = GlassBox.PACKAGE` means only tests in the same package may use it, and javac enforces it.

---

## In the IDE

An IDE checks access against your *source*, not against the copy the build produces. Without help, every call to `calculator.applyDiscount(...)` in a test is underlined red with *“has private access”*, even though the build is green. GlassBox ships plugins for the four major Java IDEs to fix exactly that.

**IntelliJ IDEA (2025.2 and later).** Install the plugin from the JetBrains Marketplace or the GitHub release (*Settings → Plugins → Install Plugin from Disk*). It hooks into IntelliJ’s own error filter, so no agent is needed. Then:

- The false *“private access”* errors disappear in test sources. In main code every access error stays.
- On a private member that is not opened yet, **Alt+Enter** offers *Open ‘Calc.state’ for tests with @GlassBox*, or *only for CalcTest*. For a library class it offers *Open ‘Client.reset()’ for this test class with @GlassBoxFor*.
- Completion lists private members that are not opened yet, and opens them when you pick one.
- A gutter icon marks every opened member. Click it to see which tests use it.
- An intention converts existing reflection into plain Java:

```java
int state = (int) ReflectionTestUtils.getField(calc, "state");  // before
int state = calc.state;                                          // after, Calc gets @GlassBox
```

It understands Spring’s `ReflectionTestUtils`, commons-lang3 `FieldUtils` and `MethodUtils`, Mockito’s and PowerMock’s `Whitebox`, and raw `getDeclaredField` plus `setAccessible(true)`. That is how you migrate an existing codebase: one Alt+Enter per reflective call.

**Eclipse, VS Code and NetBeans** get the same feature set: Ctrl+1 in Eclipse, Ctrl+. in VS Code (extension `macstab.glassbox-java`), Alt+Enter in NetBeans. Those editors have no extension point for access decisions, so the plugin installs a small Java agent into the editor’s compiler after asking you once.

**One rule for every IDE: run the tests through Gradle or Maven.** Only the build produces the opened copy. If the IDE’s own test runner compiles and runs the tests, you get an `IllegalAccessError`. In IntelliJ that means *Build and run using: Gradle* (the default) or, for Maven, *Delegate IDE build/run actions to Maven*.

---

## Bad practices

GlassBox makes access easy. That makes it easy to misuse, so here is what not to do.

- **Opening everything.** `@GlassBox(all = true)` on every class is `public` with extra steps. Open the members that have logic worth testing directly. Keep the rest behind behaviour tests.
- **Replacing behaviour tests.** Testing `applyDiscount` directly does not remove the need to test `price()`. Direct tests cover the edge cases of a unit. Behaviour tests cover how units work together. You need both.
- **No reason.** `@GlassBox("discount rules are tested in isolation")` documents a decision. A bare `@GlassBox` on a field called `token` does not. Write the reason. It is stored in the class file and in the report.
- **Opening secrets.** Configure the policy so that fields named like `password`, `secret` or `token` can never be opened, and so that public API packages are never touched:

```kotlin
glassbox {
    targets { deny(".*\\.api\\..*") }
    members { deny("(?i).*(password|secret|token).*") }
}
```

- **Silencing the guardrails.** When GlassBox fails with `GB0301` it is telling you that opening this method changes which code runs in your test (a subclass method would suddenly override it). `GB0302` says that a framework proxy, such as Spring `@Transactional`, would now intercept it. Do not lower these to warnings because they are inconvenient. Accept a single case with `accept = GlassBox.OVERRIDE` and a written reason, or fix the design.
- **Turning off the leak check.** `failOnLeak = false` exists. It logs a warning on every build for a reason.
- **Keeping old reflection “because it works”.** Every `ReflectionTestUtils` call in your test suite is a future runtime failure that is waiting for a dependency upgrade. Convert them.

Two limitations to know about: Kotlin test code is not supported (kotlinc reads visibility from Kotlin metadata, not from class file flags), and `@GlassBoxFor` needs literal values and a declared type, not `var`, because it is read before the tests compile.

---

## What you get

Strip it down and the trade is this:

- You can test private logic directly, as plain Java, checked by the compiler.
- You can put library internals into the exact state your test needs, without reflection.
- A rename, a retyping or a removal, in your code or in a dependency, becomes a compile error at the line that uses it. Not a stack trace on Monday. Not a silent green test.
- What you ship is byte-identical to what you would ship without GlassBox, and the build proves that every time.

“We don’t test private methods” was never a principle. It was a workaround for missing tooling. The tooling exists now.

**GitHub:** [github.com/macstab/glassbox](https://github.com/macstab/glassbox) · Apache 2.0 · JDK 17, 21, 25, 27 · Gradle 8.13+ and 9 · Maven 3.9 and 4 · IntelliJ IDEA, Eclipse, VS Code, NetBeans

---

## Go deeper

This was the *why* and the *how to use it*. The **[deep dive](https://github.com/macstab/macstab-publications/blob/main/blogs/00-5-glassbox/BLOG.md)** is the *how it works*:

- how javac and the JVM decide access, and why changing four bits in a class file is enough,
- why nested classes need the `InnerClasses` attribute rewritten in every class file that mentions them,
- how JEP 181 (nestmates) made private calls `invokevirtual`, and why opening one can silently change which method runs,
- how a javac plugin narrows access again, per test class, at the source line,
- how Maven’s output directory is switched for single mojo executions and restored even when the build fails,
- and how a Java agent teaches the Eclipse compiler and NetBeans’ javac the same rules, across OSGi and module class loaders.

---

## About the Author

**Christian Schnapka** has spent 30 years on backend systems: Java, C++, cloud, and the architecture underneath all three. He has been the technical lead in very nearly every team along the way, from embedded work to large distributed platforms.

GlassBox exists because he was tired of choosing between untested private logic, a widened production API, and reflection that breaks on every upgrade.

He publishes under **[Macstab](https://macstab.com)**, the company he works for. Based in Wentorf bei Hamburg, Germany.

- **GitHub:** [github.com/macstab](https://github.com/macstab)
- **YouTube:** [Macstab Engineering](https://www.youtube.com/@MacstabEngineering)
- **LinkedIn:** [Christian Schnapka](https://www.linkedin.com/in/christian-schnapka/)
- **Website:** [macstab.com](https://macstab.com)

*If any of this does not work on your project, open an issue. The examples are meant to run.*
