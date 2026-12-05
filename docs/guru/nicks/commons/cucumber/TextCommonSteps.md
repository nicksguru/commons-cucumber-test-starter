# TextCommonSteps

`guru.nicks.commons.cucumber.TextCommonSteps` — module `commons-cucumber-test-starter`.

A grab-bag of shared Cucumber steps for text-oriented scenarios: storing `input`, asserting exceptions (presence, message, type), checking `output` lists, working with `Instant` dates, plus a custom `{booleanValue}` parameter type. Use it as the common vocabulary of your features and add module-specific `When` steps around it.

## Overview

- Exception presence: `no exception should be thrown`, `an exception should be thrown`, `an exception should not be thrown`.
- Exception diagnostics: `the exception message should contain {string}`, `the exception should be of type {string}` (compares `Class.getSimpleName()`), and the conditional `if an exception is thrown it should be of type {string}`.
- Dedicated type checks: `UnauthorizedException should be thrown`, `IllegalArgumentException should be thrown`, `NullPointerException should be thrown`, `IllegalStateException should be thrown`, `UnknownHostException should be thrown`, `ValidationException should be thrown` (jakarta validation), `ArithmeticException should be thrown`.
- Input/output slots: `input is {string}`, `output should be {string}` (overloads for 1–7 items), `output should be empty`.
- Dates and misc: `date is {string}` / `parsed date should be {string}` (`Instant.parse`), `alphabet is {string}`, `success should be {string}`, `sleep {long} milliseconds`.
- Registers the `{booleanValue}` parameter type (`true|True|TRUE|false|False|FALSE`) via `@ParameterType`, because Cucumber has no built-in `{boolean}`.

## Quick Start

```gherkin
Scenario: parsing a bad number
  Given input is "not-a-number"
  # your own When-step calls the method under test and stores any thrown
  # exception via TextWorld.setLastException(...)
  Then an exception should be thrown
  And the exception should be of type "NumberFormatException"
```

## Examples

### Exception presence

All three steps read `TextWorld.getLastException()`:

```gherkin
Then no exception should be thrown
Then an exception should be thrown
Then an exception should not be thrown
```

The `should not` variant exists (per the source Javadoc) so scenario outlines can drive the same step dynamically with `should` / `should not` example values.

### Exception message and type

`the exception should be of type` compares the exception's simple class name; `UnauthorizedException should be thrown` compares the full class name (`guru.nicks.commons.exception.http.UnauthorizedException`) because that class is not on this module's classpath:

```gherkin
Then the exception message should contain "must not be null"
Then the exception should be of type "IllegalArgumentException"
Then if an exception is thrown it should be of type "IllegalArgumentException"
Then UnauthorizedException should be thrown
```

Blank arguments of `the exception message should contain` and `the exception should be of type` flip the check to "no exception expected" — handy for scenario-outline tables where a column is empty:

```gherkin
Scenario Outline: blank type means no exception expected
  Then the exception should be of type "<type>"
  Examples:
    | type                    |
    | IllegalArgumentException |
    |                         |
```

### Typed exception shortcuts

Each step asserts the stored exception's type with AssertJ `isInstanceOf`:

```gherkin
Then IllegalArgumentException should be thrown
Then NullPointerException should be thrown
Then IllegalStateException should be thrown
Then UnknownHostException should be thrown
Then ValidationException should be thrown
Then ArithmeticException should be thrown
```

### Input, output, dates and misc

```gherkin
Given input is "hello"
Given alphabet is "abc"
Given date is "2024-06-01T12:00:00Z"
Then output should be "HELLO"
Then output should be "a", "b"
Then output should be empty
Then parsed date should be "2024-06-01T12:00:00Z"
Then success should be "true"
And sleep 100 milliseconds
```

`date is` parses with `Instant.parse` (blank → `null`); `parsed date should be` expects `null` for a blank argument.

### The {booleanValue} parameter type

The registered type is named after the `booleanValue` method; once this class is in the glue, any step definition can accept it:

```java
import io.cucumber.java.en.Then;

@Then("my flag should be {booleanValue}")
public void myFlagShouldBe(Boolean value) {
    // ...
}
```

```gherkin
Then my flag should be TRUE
```

## Notes

- All exception steps depend on your `When` steps storing failures via `TextWorld.setLastException(Throwable)`; that setter unwraps `ServletException` (to its cause, when present) and nested `java.lang.reflect.InvocationTargetException` chains first.
- `success should be {string}` is an assertion despite the `Given` keyword — it verifies `TextWorld.isSuccess()` against the parsed boolean.
- `output should be` overloads accept 1 to 7 items; blank items (e.g. empty columns of a Gherkin table) are filtered out before comparison.
- `sleep {long} milliseconds` delegates to `Thread.sleep` behind Lombok `@SneakyThrows`, so `InterruptedException` is rethrown without a `throws` declaration.
- The step classes rely on constructor injection of `TextWorld`, so they must be beans in the Cucumber Spring context.

## See Also

- [TextWorld](world/TextWorld.md) — the state read (and written) by these steps
- [NumberCommonSteps](NumberCommonSteps.md), [UserCommonSteps](UserCommonSteps.md) — other bundled `Given` steps
- [CucumberTestsBase](CucumberTestsBase.md) — how suites pick up this glue
- [Module README](../../../../../README.md)
