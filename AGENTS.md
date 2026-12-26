# AGENTS.md

Guidance for AI agents (OpenAI Codex, Claude Code, Gemini CLI, and similar tools) working in this repository.

---

## What this repository is

**TestNG 7 Workshop** — a Java 21 project using Maven and Gradle to demonstrate every major TestNG 7 feature.
It is the companion code for the IT Talk _"JUnit 6 vs TestNG 7"_.

This is a **test-only project**: there is no deployable application.  
Production code (`src/main/`) contains only shared utilities, listeners, data providers, model classes, and retry infrastructure used by the tests in `src/test/`.

---

## Environment setup

| Requirement | Version  | Notes                                                   |
|-------------|----------|---------------------------------------------------------|
| Java (JDK)  | 21 LTS   | Must be on `PATH` / `JAVA_HOME`                         |
| Maven       | 3.9+     | Optional — Maven Wrapper (`mvnw` / `mvnw.cmd`) included |
| Gradle      | Wrapper  | Gradle Wrapper (`gradlew` / `gradlew.bat`) included     |

No external services, databases, or containers are required.
Keep dependency versions aligned between `pom.xml` and `build.gradle`.

---

## How to build and verify

```bash
# Compile main and test sources without running tests
mvn clean test-compile

# Run all tests (parallel, threadCount=3)
mvn clean test
# → Reports: target/surefire-reports/index.html

# Run a single class
mvn clean test -Dtest=AssertTest

# Run a single method
mvn clean test -Dtest=AssertTest#assert_equals_multiplication_test

# Run by group
mvn clean test -Dgroups=Smoke,Regression

# Run a specific XML suite
mvn clean test -Dsurefire.suiteXmlFiles=src/test/resources/testng1.xml

# Generate HTML report
mvn clean test
# → target/surefire-reports/index.html

# Maven Wrapper (if Maven is not installed locally)
./mvnw clean test        # Linux / macOS
.\mvnw.cmd clean test    # Windows PowerShell
```

Use `mvn clean test-compile` for a compilation-only check, matching the pull request and merge queue CI check. **Always run `mvn clean test` after any code change; it also checks compilation.**

Gradle is an additional option. In Windows PowerShell:

```powershell
.\mvnw.cmd clean test-compile  # Maven Wrapper equivalent of the CI check
.\gradlew.bat clean testClasses  # Gradle compilation-only equivalent
.\gradlew.bat clean test
.\gradlew.bat test '-PincludeGroups=Smoke,Regression'
.\gradlew.bat test '-PexcludeGroups=Smoke'
.\gradlew.bat suiteTest '-Psuite=src/test/resources/testngsuites.xml'
```

On Linux and macOS, use `./gradlew` instead. The Gradle `test` task uses method parallelism with three threads; `suiteTest` lets the selected XML suite control its own settings, including parallelism. Reports are at `build/reports/tests/test/index.html` and `build/reports/tests/suiteTest/index.html`. See `README.md` and `build.gradle` for more options.

---

## Documentation structure ordering

All documented directory/file trees and source-layout inventories, including layout tables, must follow these rules:

- At every hierarchy level, list directories first, then files.
- Within each group, sort entries alphabetically by name, case-insensitively. Include dot-prefixed entries in the same ordering using their literal names.
- Apply this ordering recursively, including nested directories and collapsed paths.
- Check documented paths against the checkout and preserve comments and descriptions when reordering.

---

## Project layout

```
src/
├── main/java/com/oleynik/qa/workshop/testng/
│   ├── annotations/     # @Retries, @DataSource
│   ├── dataproviders/   # MyDataProvider
│   ├── listeners/       # MyTestListener, MyMethodListener, MyExtendedTestListener, RetryTransformer
│   ├── model/           # MyDoubleWrapper, ShoppingCart, User (Lombok on wrapper/user models)
│   ├── retry/           # RetryAnalyzer
│   ├── suites/          # MySuiteListener, MyExecutionListener
│   ├── Factorial.java
│   └── Utils.java
└── test/java/com/oleynik/qa/workshop/testng/
    ├── conditional/     # AssumeTest, AssumeBeforeClassTest
    ├── ddt/             # StaticDataProviderTest, DynamicDataProviderTest, OuterDataProviderTest
    ├── dependencies/    # DependenciesTest
    ├── execution/order/ # ExecutionOrderTest
    ├── fixtures/        # ImplicitFixtureTest, InlineFixtureTest, SharedFixtureTest
    ├── general/         # AssertTest, ExceptionTest, LifecycleTest, HamcrestTest,
    │                    # TimeoutTest, DisabledTest, DescriptionTest
    ├── group/asserts/   # SoftAssertTest
    ├── grouping/        # GroupTest
    ├── listeners/       # TestListenerTest, MethodListenerTest
    ├── nested/          # NestedTest
    ├── repeat/          # RepeatedTest
    ├── retry/           # RetryTest, RetryTransformerTest
    └── suites/          # SuiteAnnotationsTest, TestAnnotationsTest,
                         # SuiteListenerTest, ExecutionListenerTest

src/test/resources/
    numbers.csv              # CSV data for data-driven tests
    testnested.xml           # Run full package with inner classes
    testng1.xml              # Include/exclude specific methods
    testng2.xml              # Run fixed classes in parallel
    testnggroups1.xml        # Groups-of-groups
    testnggroups2.xml        # Smoke group only
    testngretrylistener.xml  # RetryTransformer as global listener
    testngsuites.xml         # ISuiteListener + IExecutionListener demo
```

---

## Fixtures and lifecycle

- A fixture is the state, data, and objects required by a test; setup prepares it. Lifecycle callbacks control when setup and cleanup run.
- Fresh Fixture / Shared Fixture describes whether state is recreated or reused. Inline Setup / Implicit Setup describes how preparation is invoked.
- Keep InlineFixtureTest and ImplicitFixtureTest scenarios equivalent. Both use a fresh ShoppingCart; scenario-specific prices and quantities stay in the tests.
- ImplicitFixtureTest and SharedFixtureTest use cart fields and class-level @Test(singleThreaded = true) to prevent races under parallel=methods. Preserve the global methods/3 defaults.
- SharedFixtureTest reuses an immutable price catalog from @BeforeClass and creates a fresh cart per test in @BeforeMethod. Tests must also pass individually without an execution-order dependency.

---

## Coding conventions

### Naming
- Test method names: `snake_case` ending with `_test`, e.g. `assert_equals_multiplication_test`
- Test class names: `PascalCase` + `Test` suffix, e.g. `AssertTest`, `RetryTransformerTest`
- Production classes: `PascalCase`, no `Test` suffix, e.g. `MyTestListener`, `RetryAnalyzer`

### Assertions
- Use `org.testng.Assert` in regular test classes (`assertEquals`, `assertTrue`, `assertNull`, …)
- Use Hamcrest `assertThat(...)` and matchers in `HamcrestTest`
- Use AssertJ `assumeThat(...)` in assumption tests
- Do **not** mix assertion libraries within the same test class

### Access modifiers
- Test methods do not need `public` — TestNG does not require it
- `@BeforeSuite` / `@AfterSuite` methods do not need `public`

### Output
- `System.out.println` in lifecycle and listener methods is **intentional** — it demonstrates execution order
- Do not replace these with a logger

### Lombok
- `@Builder`, `@Data`, `@AllArgsConstructor` are used in model classes
- Do not remove Lombok from `pom.xml` or from the compiler annotation processor path

---

## Important TestNG rules

| Rule                                                                                      | Why                                                                                                                     |
|-------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Do **not** use `@org.junit.jupiter.api.Test`                                              | This project is TestNG-only                                                                                             |
| `IExecutionListener` can be registered via `@Listeners`, `testng.xml`, or `ServiceLoader` | It observes the start and finish of the entire TestNG execution                                                         |
| TestNG ignores `IAnnotationTransformer` registrations made via `@Listeners`               | TestNG needs the transformer before processing annotations. The retry demo registers it in `testngretrylistener.xml`    |
| `ISuiteListener` can be registered either way                                             | Via `@Listeners` on a class or in `testng.xml` `<listeners>` block                                                      |
| `@Retries` is a custom annotation                                                         | It is read by `RetryAnalyzer` via reflection — not natively by TestNG                                                   |
| Do not add static mutable state to test classes                                           | `parallel=methods`, `threadCount=3` is active by default in `pom.xml`                                                   |
| Do not modify `<parallel>` in `pom.xml` without auditing all tests                        | Can cause race conditions on shared state                                                                               |

---

## XML suite listener registration example

```xml
<suite name="MySuite" parallel="none">
    <listeners>
        <listener class-name="com.oleynik.qa.workshop.testng.suites.MySuiteListener"/>
        <listener class-name="com.oleynik.qa.workshop.testng.suites.MyExecutionListener"/>
    </listeners>
    <test name="My Test">
        <classes>
            <class name="com.oleynik.qa.workshop.testng.suites.SuiteAnnotationsTest"/>
        </classes>
    </test>
</suite>
```

---

## Common patterns

### Retry with custom annotation
```java
@Test(retryAnalyzer = RetryAnalyzer.class)
@Retries(limit = 3)
void retry_equals_division_test() {
    Assert.assertEquals(10 / 5.0, 2.0, 0);
}
```

### External data provider
```java
@Test(dataProvider = "factorialFromFile", dataProviderClass = MyDataProvider.class)
@DataSource(path = "src/test/resources/numbers.csv")
void factorial_test(long input, long expected) {
    Assert.assertEquals(Factorial.factorial(input), expected);
}
```

### Soft assertions
```java
void soft_assert_test() {
    SoftAssert soft = new SoftAssert();
    soft.assertEquals(2 * 5, 10);
    soft.assertTrue(true);
    soft.assertAll();   // reports all failures at once
}
```

### Listener via annotation
```java
@Listeners(value = MyTestListener.class)
public class TestListenerTest { ... }
```

---

## Feature index (for navigation)

| Feature                 | Package           | Key class(es)                                                   |
|-------------------------|-------------------|-----------------------------------------------------------------|
| Basic assertions        | `general`         | `AssertTest`                                                    |
| Test lifecycle          | `general`         | `LifecycleTest`                                                 |
| Fresh / Shared fixtures | `fixtures`        | `ImplicitFixtureTest`, `InlineFixtureTest`, `SharedFixtureTest` |
| Exception testing       | `general`         | `ExceptionTest`                                                 |
| Timeouts                | `general`         | `TimeoutTest`                                                   |
| Disabling / skipping    | `general`         | `DisabledTest`                                                  |
| Hamcrest matchers       | `general`         | `HamcrestTest`                                                  |
| Soft assertions         | `group/asserts`   | `SoftAssertTest`                                                |
| Assumptions (AssertJ)   | `conditional`     | `AssumeTest`, `AssumeBeforeClassTest`                           |
| Data providers (static) | `ddt`             | `StaticDataProviderTest`                                        |
| Data providers (CSV)    | `ddt`             | `DynamicDataProviderTest`                                       |
| External data provider  | `ddt`             | `OuterDataProviderTest`                                         |
| Nested test classes     | `nested`          | `NestedTest`                                                    |
| Groups                  | `grouping`        | `GroupTest`                                                     |
| Test dependencies       | `dependencies`    | `DependenciesTest`                                              |
| Execution ordering      | `execution/order` | `ExecutionOrderTest`                                            |
| Suite annotations       | `suites`          | `SuiteAnnotationsTest`                                          |
| Test-block annotations  | `suites`          | `TestAnnotationsTest`                                           |
| ISuiteListener          | `suites`          | `SuiteListenerTest` + `MySuiteListener`                         |
| IExecutionListener      | `suites`          | `ExecutionListenerTest` + `MyExecutionListener`                 |
| ITestListener           | `listeners`       | `TestListenerTest` + `MyTestListener`                           |
| IInvokedMethodListener  | `listeners`       | `MethodListenerTest` + `MyMethodListener`                       |
| TestListenerAdapter     | `listeners`       | `TestListenerTest` + `MyExtendedTestListener`                   |
| Retry (IRetryAnalyzer)  | `retry`           | `RetryTest` + `RetryAnalyzer`                                   |
| Retry (transformer)     | `retry`           | `RetryTransformerTest` + `RetryTransformer`                     |
| Repeated execution      | `repeat`          | `RepeatedTest`                                                  |

