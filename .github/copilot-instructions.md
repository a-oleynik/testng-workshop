# GitHub Copilot Instructions

## Project Overview

This is a **TestNG 7 workshop** project — a hands-on reference and learning resource demonstrating every major TestNG 7 feature in Java 21.  
It is the companion code for the IT Talk _"JUnit 6 vs TestNG 7"_.

## Tech Stack

| Tool / Library        | Version |
|-----------------------|---------|
| Java                  | 21 LTS  |
| TestNG                | 7.13.0  |
| AssertJ               | 3.27.7  |
| Hamcrest              | 3.0     |
| Lombok                | 1.18.48 |
| OpenCSV               | 5.12.0  |
| SLF4J                 | 2.0.20  |
| Maven Surefire Plugin | 3.5.6   |
| Build tools           | Maven and Gradle (wrappers included) |

Keep dependency versions aligned between `pom.xml` and `build.gradle`.

## Documentation structure ordering

All documented directory/file trees and source-layout inventories, including layout tables, must follow these rules:

- At every hierarchy level, list directories first, then files.
- Within each group, sort entries alphabetically by name, case-insensitively. Include dot-prefixed entries in the same ordering using their literal names.
- Apply this ordering recursively, including nested directories and collapsed paths.
- Check documented paths against the checkout and preserve comments and descriptions when reordering.

## Project Structure

```
src/main/java/com/oleynik/qa/workshop/testng/
  annotations/     # @Retries, @DataSource — custom annotations
  dataproviders/   # MyDataProvider — reusable external @DataProvider
  listeners/       # MyTestListener, MyMethodListener, MyExtendedTestListener, RetryTransformer
  model/           # MyDoubleWrapper, ShoppingCart, User — Lombok domain models plus a minimal cart
  retry/           # RetryAnalyzer — IRetryAnalyzer implementation
  suites/          # MySuiteListener (ISuiteListener), MyExecutionListener (IExecutionListener)
  Factorial.java   # Utility used by data-driven tests
  Utils.java       # Shared utilities (e.g. waitFor)

src/test/java/com/oleynik/qa/workshop/testng/
  conditional/     # AssumeTest, AssumeBeforeClassTest
  ddt/             # StaticDataProviderTest, DynamicDataProviderTest, OuterDataProviderTest
  dependencies/    # DependenciesTest
  execution/order/ # ExecutionOrderTest
  fixtures/        # ImplicitFixtureTest, InlineFixtureTest, SharedFixtureTest
  general/         # AssertTest, ExceptionTest, LifecycleTest, HamcrestTest,
                   # TimeoutTest, DisabledTest, DescriptionTest
  group/asserts/   # SoftAssertTest
  grouping/        # GroupTest
  listeners/       # TestListenerTest, MethodListenerTest
  nested/          # NestedTest (inner-class grouping)
  repeat/          # RepeatedTest
  retry/           # RetryTest, RetryTransformerTest
  suites/          # SuiteAnnotationsTest, TestAnnotationsTest, SuiteListenerTest, ExecutionListenerTest

src/test/resources/
  numbers.csv              # CSV test data for DynamicDataProviderTest / OuterDataProviderTest
  testnested.xml           # Run full package including inner classes
  testng1.xml              # Include/exclude specific methods per class
  testng2.xml              # Run fixed set of classes in parallel
  testnggroups1.xml        # Groups-of-groups
  testnggroups2.xml        # Smoke group only
  testngretrylistener.xml  # RetryTransformer registered globally
  testngsuites.xml         # ISuiteListener + IExecutionListener + suite annotations
```

## Coding Conventions

- **Test method names**: `snake_case` with a descriptive suffix, e.g. `assert_equals_multiplication_test`, `retry_equals_division_test`.
- **Test class names**: `PascalCase` ending in `Test`, e.g. `AssertTest`, `RetryTransformerTest`.
- **Production classes** (listeners, analyzers, data providers): `PascalCase`, no `Test` suffix, e.g. `MyTestListener`, `RetryAnalyzer`.
- **Assertions**: Use `org.testng.Assert` in regular test classes, Hamcrest `assertThat` and matchers in `HamcrestTest`, and AssertJ `assumeThat` in assumption tests. Do **not** mix assertion libraries within the same test class.
- **Lombok**: `@Builder`, `@Data`, `@AllArgsConstructor` used in model classes. Lombok must be on the annotation processor path — do not remove it from `pom.xml`.
- **No `public` modifier** on test methods unless required (TestNG does not require it).
- **System.out.println** is used intentionally in lifecycle and listener methods to demonstrate execution order — do not replace with a logger.

## Fixtures and lifecycle

- A fixture is the state, data, and objects required by a test; setup prepares it. Lifecycle callbacks control when setup and cleanup run.
- Fresh Fixture / Shared Fixture describes whether state is recreated or reused. Inline Setup / Implicit Setup describes how preparation is invoked.
- Keep InlineFixtureTest and ImplicitFixtureTest scenarios equivalent. Both use a fresh ShoppingCart; scenario-specific prices and quantities stay in the tests.
- ImplicitFixtureTest and SharedFixtureTest use cart fields and class-level @Test(singleThreaded = true) to prevent races under parallel=methods. Preserve the global methods/3 defaults.
- SharedFixtureTest reuses an immutable price catalog from @BeforeClass and creates a fresh cart per test in @BeforeMethod. Tests must also pass individually without an execution-order dependency.

## Key TestNG Patterns Used

### Retry with custom annotation
```java
@Test(retryAnalyzer = RetryAnalyzer.class)
@Retries(limit = 3)
public void my_test() { ... }
```

### External data provider
```java
@Test(dataProvider = "factorialFromFile", dataProviderClass = MyDataProvider.class)
@DataSource(path = "src/test/resources/numbers.csv")
void factorial_test(long input, long expected) {
    Assert.assertEquals(Factorial.factorial(input), expected);
}
```

### Listener registration
```java
@Listeners(value = MyTestListener.class)
public class MyTest { ... }
```
Or globally in `testng.xml`:
```xml
<listeners>
    <listener class-name="com.oleynik.qa.workshop.testng.listeners.MyTestListener"/>
</listeners>
```

### IExecutionListener — can be registered via @Listeners, testng.xml, or ServiceLoader

`IExecutionListener` extends `ITestNGListener`, so (like most TestNG listeners) it can be
attached with `@Listeners` on a test class, declared in the `<listeners>` block of a
`testng.xml`, or auto-detected via `ServiceLoader`
(`META-INF/services/org.testng.ITestNGListener`). The "XML-only, `@Listeners` is ignored"
restriction applies to `IAnnotationTransformer`, not to `IExecutionListener`.

## Compiling and Running Tests

```bash
# Compile main and test sources without running tests
mvn clean test-compile

# All tests
mvn clean test

# Single class
mvn clean test -Dtest=AssertTest

# Single method
mvn clean test -Dtest=AssertTest#assert_equals_multiplication_test

# By group
mvn clean test -Dgroups=Smoke,Regression

# Specific XML suite
mvn clean test -Dsurefire.suiteXmlFiles=src/test/resources/testng1.xml

# Maven Wrapper (no local Maven required)
./mvnw clean test        # Linux/macOS
.\mvnw.cmd clean test    # Windows PowerShell
```

Use `mvn clean test-compile` for a compilation-only check, matching the pull request and merge queue CI check. Always run `mvn clean test` after code changes; it also checks compilation. Gradle is an additional option; in Windows PowerShell:

```powershell
.\mvnw.cmd clean test-compile  # Maven Wrapper equivalent of the CI check
.\gradlew.bat clean testClasses  # Gradle compilation-only equivalent
.\gradlew.bat clean test
.\gradlew.bat test '-PincludeGroups=Smoke,Regression'
.\gradlew.bat test '-PexcludeGroups=Smoke'
.\gradlew.bat suiteTest '-Psuite=src/test/resources/testngsuites.xml'
```

On Linux and macOS, use `./gradlew` instead. The Gradle `test` task uses method parallelism with three threads; `suiteTest` lets the selected XML suite control its own settings, including parallelism. Maven reports are at `target/surefire-reports/index.html`; Gradle reports are at `build/reports/tests/test/index.html` and `build/reports/tests/suiteTest/index.html`. See `README.md` and `build.gradle` for more options.

## Task Recipes

### Add a new test class

1. Identify the correct package under `src/test/java/com/oleynik/qa/workshop/testng/` (see Key TestNG Patterns above).
2. Create `<FeatureName>Test.java` — `PascalCase` + `Test` suffix.
3. Use `org.testng.Assert` for assertions (`assertEquals`, `assertTrue`, `assertNull`, …).  
   Use Hamcrest `assertThat(...)` and matchers in `HamcrestTest`, and AssertJ `assumeThat(...)` in assumption tests. Do not mix assertion libraries in one class.
4. Name test methods in `snake_case` ending with `_test`, e.g. `assert_equals_multiplication_test`.
5. Do **not** add `public` to test methods — TestNG does not require it.
6. Verify: `mvn clean test -Dtest=<ClassName>`.

### Add a new data-driven test

1. Inline `@DataProvider`: add `@DataProvider(name = "…")` method and `Object[][]` rows in the same class.
2. CSV-based: add rows to `src/test/resources/numbers.csv`, use `DynamicDataProviderTest` as reference.
3. External provider: use `@Test(dataProvider = "factorialFromFile", dataProviderClass = MyDataProvider.class)` and `@DataSource(path = "src/test/resources/numbers.csv")`; see `OuterDataProviderTest`.
4. Verify: `mvn clean test -Dtest=<ClassName>`.

### Add a new listener

1. Create the listener class in `src/main/java/com/oleynik/qa/workshop/testng/listeners/` (no `Test` suffix).
2. Implement the appropriate TestNG interface:
   - `ITestListener` — test start / success / failure / skip events
   - `IInvokedMethodListener` — intercept every method invocation
   - `TestListenerAdapter` — extend and override only the callbacks you need
   - `IAnnotationTransformer` — transform annotations at runtime (e.g. inject retry)
3. Register via `@Listeners(value = MyListener.class)` on the test class **or** add to the `<listeners>` block of a `testng.xml`.
4. **Note**: `IExecutionListener` can be registered via `@Listeners`, `testng.xml`, or `ServiceLoader` — unlike `IAnnotationTransformer`, which TestNG only honors when declared in `testng.xml`.

### Add a retry test (per-method)

```java
@Test(retryAnalyzer = RetryAnalyzer.class)
@Retries(limit = 3)
void my_retry_test() { ... }
```
`RetryAnalyzer` reads `@Retries` via reflection — no further wiring required.

### Apply retry globally via transformer

Register `RetryTransformer` in `testngretrylistener.xml`:
```xml
<listeners>
    <listener class-name="com.oleynik.qa.workshop.testng.listeners.RetryTransformer"/>
</listeners>
```
Run: `mvn clean test -Dsurefire.suiteXmlFiles=src/test/resources/testngretrylistener.xml`

## What NOT to Do

- Do not add JUnit 5 annotations (`@org.junit.jupiter.api.Test`) — this project uses TestNG only.
- Do not change `<parallel>methods</parallel>` in `pom.xml` without considering thread-safety of shared state.
- Do not register `IAnnotationTransformer` via `@Listeners` — it is silently ignored; use `testng.xml`. (`IExecutionListener` does not have this restriction.)
- Do not add a `public` access modifier to `@BeforeSuite` / `@AfterSuite` methods unnecessarily — TestNG does not require it.
- Do not introduce static mutable state in test classes — parallel execution (`threadCount=3`) is enabled by default.

