# NumberCommonSteps

`guru.nicks.commons.cucumber.NumberCommonSteps` — module `commons-cucumber-test-starter`.

Cucumber `Given` step definitions that store up to three numeric operands — `Integer`, `Long`, and `Double` in slots 1–3 — into `NumberWorld`. Reach for it when your features need to parametrize arithmetic or parsing behavior with numbers before a `When` step calls the method under test.

## Overview

- Nine symmetric steps: `integer1 is {string}`, `integer2 is {string}`, `integer3 is {string}`, and the same pattern for `long1...long3` and `double1...double3`.
- Each step parses the `{string}` argument (`Integer.parseInt`, `Long.parseLong`, `Double.parseDouble`) and writes it to the matching `NumberWorld` field.
- Blank arguments store `null` instead of failing — convenient for scenario outline tables with empty cells.
- Constructor-injected with `NumberWorld`, so the class must be a bean in the Cucumber Spring context.

## Quick Start

```gherkin
Scenario: parse numbers
  Given integer1 is "42"
  And long1 is "9223372036854775807"
  And double1 is "3.14"
  # ... your own When-step consumes NumberWorld ...
```

## Examples

### Slots 1, 2 and 3

The same values exist for a second and third operand — useful when a method takes two or three numbers (e.g. division of `double1` by `double2`):

```gherkin
Given integer1 is "10"
And integer2 is "3"
And long1 is "100"
And long2 is "7"
And double1 is "1.5"
And double2 is "0.5"
And double3 is "9.9"
```

### Blank argument means null

A blank string (or an omitted argument from an empty scenario-outline cell) stores `null` in the world — the step still passes:

```gherkin
Given integer1 is ""
# NumberWorld.getIntValue1() now returns null
```

### Reading the stored values in your own steps

```java
import guru.nicks.commons.cucumber.world.NumberWorld;
import io.cucumber.java.en.Then;
import lombok.RequiredArgsConstructor;

import static org.assertj.core.api.Assertions.assertThat;

@RequiredArgsConstructor
public class MyMathSteps {

    // DI
    private final NumberWorld numberWorld;

    @Then("integer1 should be positive")
    public void integer1ShouldBePositive() {
        assertThat(numberWorld.getIntValue1()).isPositive();
    }
}
```

## Notes

- Values live in `NumberWorld` (`setIntValue1(Integer)`, `setLongValue1(Long)`, `setDoubleValue1(Double)` and slots 2/3), which is scenario-scoped: each scenario starts with a fresh, all-`null` copy.
- Non-numeric input fails the step with `NumberFormatException` from the underlying parse call — there is no catching or wrapping.
- `{string}` is used instead of `{int}`/`{double}` precisely so blank and `null` arguments can be tolerated.

## See Also

- [NumberWorld](world/NumberWorld.md) — where the values are stored
- [TextCommonSteps](TextCommonSteps.md) — exception assertions and the `output` steps that typically follow
- [CucumberTestsBase](CucumberTestsBase.md) — how suites pick up this glue
- [Module README](../../../../../README.md)
