# Junie Guidelines

## Project Summary

**TestNG 7 Workshop** — hands-on Java 21 examples covering every major TestNG 7 feature,
from basic assertions to advanced listeners, retry strategies, parallel execution, and XML suite orchestration.  
Companion code for the IT Talk _"JUnit 6 vs TestNG 7"_.

Related project: [JUnit Workshop](https://github.com/a-oleynik/junit-workshop) for side-by-side JUnit comparison.

---

## Stack & Versions

- **Java** 21 LTS
- **TestNG** 7.13.0
- **AssertJ** 3.27.7 (used for assumptions via `assumeThat`)
- **Hamcrest** 3.0 (test scope)
- **Lombok** 1.18.48 (provided scope — annotation processor configured in `pom.xml`)
- **OpenCSV** 5.12.0 (CSV-based data providers)
- **SLF4J** 2.0.20
- **Maven Surefire Plugin** 3.5.6
- **Build**: Maven and Gradle (wrappers included: `mvnw` / `mvnw.cmd` and `gradlew` / `gradlew.bat`)

Keep dependency versions aligned between `pom.xml` and `build.gradle`.

---

## Documentation structure ordering

All documented directory/file trees and source-layout inventories, including layout tables, must follow these rules:

- At every hierarchy level, list directories first, then files.
- Within each group, sort entries alphabetically by name, case-insensitively. Include dot-prefixed entries in the same ordering using their literal names.
- Apply this ordering recursively, including nested directories and collapsed paths.
- Check documented paths against the checkout and preserve comments and descriptions when reordering.

---

## Source Layout

### Production code — `src/main/java/com/oleynik/qa/workshop/testng/`

| Package          | Contents                                                                                                                                                                           |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `annotations/`   | `@Retries(limit)`, `@DataSource(path)` — custom meta-annotations                                                                                                                   |
| `dataproviders/` | `MyDataProvider` — reusable external `@DataProvider` class                                                                                                                         |
| `listeners/`     | `MyTestListener` (`ITestListener`), `MyMethodListener` (`IInvokedMethodListener`), `MyExtendedTestListener` (`TestListenerAdapter`), `RetryTransformer` (`IAnnotationTransformer`) |
| `model/`         | `MyDoubleWrapper`, `ShoppingCart`, `User` — Lombok domain models plus a minimal cart                                                                                               |
| `retry/`         | `RetryAnalyzer` — `IRetryAnalyzer` implementation                                                                                                                                  |
| `suites/`        | `MySuiteListener` (`ISuiteListener`), `MyExecutionListener` (`IExecutionListener`)                                                                                                 |
| root             | `Factorial.java`, `Utils.java`                                                                                                                                                     |

### Test code — `src/test/java/com/oleynik/qa/workshop/testng/`

| Package            | Test class(es)                                                                                                   |
|--------------------|------------------------------------------------------------------------------------------------------------------|
| `conditional/`     | `AssumeTest`, `AssumeBeforeClassTest`                                                                            |
| `ddt/`             | `StaticDataProviderTest`, `DynamicDataProviderTest`, `OuterDataProviderTest`                                     |
| `dependencies/`    | `DependenciesTest`                                                                                               |
| `execution/order/` | `ExecutionOrderTest`                                                                                             |
| `fixtures/`        | `ImplicitFixtureTest`, `InlineFixtureTest`, `SharedFixtureTest`                                                  |
| `general/`         | `AssertTest`, `ExceptionTest`, `LifecycleTest`, `HamcrestTest`, `TimeoutTest`, `DisabledTest`, `DescriptionTest` |
| `group/asserts/`   | `SoftAssertTest`                                                                                                 |
| `grouping/`        | `GroupTest`                                                                                                      |
| `listeners/`       | `TestListenerTest`, `MethodListenerTest`                                                                         |
| `nested/`          | `NestedTest`                                                                                                     |
| `repeat/`          | `RepeatedTest`                                                                                                   |
| `retry/`           | `RetryTest`, `RetryTransformerTest`                                                                              |
| `suites/`          | `SuiteAnnotationsTest`, `TestAnnotationsTest`, `SuiteListenerTest`, `ExecutionListenerTest`                      |

### Test resources — `src/test/resources/`

| File                      | Purpose                                                         |
|---------------------------|-----------------------------------------------------------------|
| `numbers.csv`             | CSV data for `DynamicDataProviderTest`, `OuterDataProviderTest` |
| `testnested.xml`          | Run full package including inner test classes                   |
| `testng1.xml`             | Include / exclude specific methods per class                    |
| `testng2.xml`             | Run fixed classes in parallel (`thread-count="2"`)              |
| `testnggroups1.xml`       | Groups-of-groups (Smoke + Regression + Fail)                    |
| `testnggroups2.xml`       | Smoke group only                                                |
| `testngretrylistener.xml` | `RetryTransformer` registered as global listener                |
| `testngsuites.xml`        | `ISuiteListener` + `IExecutionListener` demo                    |

---

## Fixtures and lifecycle

- A fixture is the state, data, and objects required by a test; setup prepares it. Lifecycle callbacks control when setup and cleanup run.
- Fresh Fixture / Shared Fixture describes whether state is recreated or reused. Inline Setup / Implicit Setup describes how preparation is invoked.
- Keep InlineFixtureTest and ImplicitFixtureTest scenarios equivalent. Both use a fresh ShoppingCart; scenario-specific prices and quantities stay in the tests.
- ImplicitFixtureTest and SharedFixtureTest use cart fields and class-level @Test(singleThreaded = true) to prevent races under parallel=methods. Preserve the global methods/3 defaults.
- SharedFixtureTest reuses an immutable price catalog from @BeforeClass and creates a fresh cart per test in @BeforeMethod. Tests must also pass individually without an execution-order dependency.

---

## Coding Conventions

### Naming
- Test methods: `snake_case` ending in a noun, e.g. `assert_equals_multiplication_test`
- Test classes: `PascalCase` + `Test` suffix, e.g. `RetryTransformerTest`
- Production classes: `PascalCase`, no `Test` suffix, e.g. `MyTestListener`, `RetryAnalyzer`

### Assertions
- Use `org.testng.Assert` in regular test classes
- Use Hamcrest `assertThat(...)` and matchers in `HamcrestTest`
- Use AssertJ `assumeThat(...)` in assumption tests
- Do **not** mix assertion libraries within one test class

### Lombok
- `@Builder` / `@Data` / `@AllArgsConstructor` used in model classes
- Do not remove Lombok from the annotation processor path in `pom.xml`

### Thread safety
- Parallel execution is enabled globally (`parallel=methods`, `threadCount=3`)
- Do **not** introduce static mutable state in test classes

### Logging / output
- `System.out.println` is intentional in lifecycle and listener methods — it demonstrates execution order visually
- Do not replace with a logger in these cases

---

## Important Rules

- This project uses **TestNG only** — do not add JUnit 5 (`org.junit.jupiter`) annotations or imports
- `IExecutionListener` can be registered via `@Listeners`, `testng.xml`, or `ServiceLoader`
- TestNG ignores `IAnnotationTransformer` registrations made via `@Listeners`. The retry demo registers its transformer in `testngretrylistener.xml`.
- `ISuiteListener` can be registered either via `@Listeners` or in `testng.xml`
- The `@Retries` annotation is a custom meta-annotation — it is read by `RetryAnalyzer` via reflection, not by TestNG directly
- Do not change `<parallel>methods</parallel>` in `pom.xml` without auditing all test classes for shared mutable state

---

## How to Run

```bash
# Compile main and test sources without running tests
mvn clean test-compile

# All tests (parallel, threadCount=3)
mvn clean test

# Single class
mvn clean test -Dtest=AssertTest

# Single method
mvn clean test -Dtest=AssertTest#assert_equals_multiplication_test

# Pattern matching
mvn clean test -Dtest=AssertTest#assert_equals*

# By group
mvn clean test -Dgroups=Smoke,Regression

# Specific XML suite
mvn clean test -Dsurefire.suiteXmlFiles=src/test/resources/testngsuites.xml

# Maven Wrapper (no local Maven required)
./mvnw clean test        # Linux / macOS
.\mvnw.cmd clean test    # Windows PowerShell

# HTML report
mvn clean test
# → target/surefire-reports/index.html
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

On Linux and macOS, use `./gradlew` instead. The Gradle `test` task uses method parallelism with three threads; `suiteTest` lets the selected XML suite control its own settings, including parallelism. Reports are at `build/reports/tests/test/index.html` and `build/reports/tests/suiteTest/index.html`. See `README.md` and `build.gradle` for more options.

---

## Learning Path (for context)

When generating or modifying test examples, follow this conceptual progression:

1. Basic assertions (`AssertTest`)
2. Test lifecycle (`LifecycleTest`)
3. Fixtures — Fresh / Shared Fixture and Inline / Implicit Setup (`InlineFixtureTest`, `ImplicitFixtureTest`, `SharedFixtureTest`)
4. Exception testing (`ExceptionTest`)
5. Disabling & skipping (`DisabledTest`)
6. Test descriptions (`DescriptionTest`)
7. Soft assertions (`SoftAssertTest`)
8. Assumptions (`AssumeTest`)
9. Parameterized tests / `@DataProvider` (`StaticDataProviderTest`)
10. Groups (`GroupTest`)
11. Suite & test-block lifecycle — requires XML suite understanding (`SuiteAnnotationsTest`, `TestAnnotationsTest`)
12. HTML report generation with Maven or Gradle
13. Advanced: listeners, retry strategies, parallel execution, XML suite orchestration, Hamcrest matchers (`HamcrestTest`)

