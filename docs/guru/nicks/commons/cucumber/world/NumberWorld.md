# NumberWorld

`guru.nicks.commons.cucumber.world.NumberWorld` — module `commons-cucumber-test-starter`.

Scenario-scoped state bean holding up to three numeric operands of each type — `Integer`, `Long`, and `Double` in slots 1–3 — shared between the steps of one scenario. `NumberCommonSteps` writes it via `Given` steps; your `Then` steps read it.

## Overview

- Nine fields: `intValue1`, `intValue2`, `intValue3` (`Integer`), `longValue1`, `longValue2`, `longValue3` (`Long`), `doubleValue1`, `doubleValue2`, `doubleValue3` (`Double`).
- `@Component` + `@ScenarioScope` — each scenario gets a fresh copy, so there is nothing to reset between scenarios (per the source Javadoc: domain-specific, not feature-specific state).
- Lombok `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.

## Quick Start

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

## Examples

### Full scenario wiring

`NumberCommonSteps` fills the world, a custom `Then` step asserts on it:

```gherkin
Given integer1 is "10"
And integer2 is "3"
When integer1 is divided by integer2
Then the quotient should be "3"
```

```java
import guru.nicks.commons.cucumber.world.NumberWorld;
import io.cucumber.java.en.When;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class MyDivisionSteps {

    // DI
    private final NumberWorld numberWorld;

    @When("integer1 is divided by integer2")
    public void integer1IsDividedByInteger2() {
        numberWorld.setDoubleValue3(
                numberWorld.getDoubleValue1() / numberWorld.getDoubleValue2());
    }
}
```

### Writing from your own steps

Any slot can also be filled directly, e.g. to publish a computed result for later assertions:

```java
numberWorld.setLongValue3(42L);
```

## Notes

- All fields are boxed and start out `null` in every fresh scenario — the bundled `Given` steps only overwrite a slot when the feature actually calls them.
- The class is scenario-scoped thanks to `@ScenarioScope` from `io.cucumber.spring` — parallel scenarios never share the same instance.
- Inject it by constructor (e.g. with Lombok `@RequiredArgsConstructor`), exactly like the bundled step classes do.

## See Also

- [NumberCommonSteps](../NumberCommonSteps.md) — the `Given` steps that fill this world
- [TextWorld](TextWorld.md), [RestWorld](RestWorld.md), [UserWorld](UserWorld.md) — the other scenario-scoped beans
- [CucumberTestsBase](../CucumberTestsBase.md) — how suites pick up the glue
- [Module README](../../../../../../README.md)
