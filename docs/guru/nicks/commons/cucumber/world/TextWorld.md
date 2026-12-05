# TextWorld

`guru.nicks.commons.cucumber.world.TextWorld` — module `commons-cucumber-test-starter`.

Scenario-scoped state bean for text-processing tests: a general-purpose text, method `input`/`output` slots, `Instant` dates, an alphabet, a `success` flag, and the last caught exception — with smart unwrapping of reflection- and servlet-wrapped exceptions. `TextCommonSteps` reads (and partly writes) it; your `When` steps fill it.

## Overview

- Fields (Lombok `@Data`): `text`, `input` (`String`), `output` (`List<String>`), `date` / `parsedDate` (`Instant`), `alphabet` (`String`), `success` (`boolean`), `lastException` (`Throwable`).
- `setLastException(Throwable)` unwraps `jakarta.servlet.ServletException` into its cause (when present, because MockMvc hides the original exception such as a `ValidationException` from failed DTO validation) and unwraps nested `java.lang.reflect.InvocationTargetException` chains (reflection may wrap more than once).
- `setOutput(List<String>)` stores `Collections.emptyList()` instead of `null`; `setOutput(String)` turns blank strings into an empty list and non-blank ones into a single-item `List.of(output)`.
- `@Component` + `@ScenarioScope` — a fresh copy per scenario (per the source Javadoc: domain-specific, not feature-specific state).

## Quick Start

```java
import guru.nicks.commons.cucumber.world.TextWorld;
import io.cucumber.java.en.When;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class MyTextSteps {

    // DI
    private final TextWorld textWorld;

    @When("text is uppercased")
    public void textIsUppercased() {
        try {
            textWorld.setOutput(textWorld.getText().toUpperCase());
            textWorld.setSuccess(true);
        } catch (Exception e) {
            textWorld.setLastException(e);
        }
    }
}
```

After such a `When` step, the bundled `Then` steps of `TextCommonSteps` (`no exception should be thrown`, `output should be ...`, `success should be ...`) assert on this world.

## Examples

### Exception unwrapping

Store exceptions exactly as thrown — the setter normalizes the common wrappers:

```java
import guru.nicks.commons.cucumber.world.TextWorld;
import org.junit.jupiter.api.Test;

import java.lang.reflect.InvocationTargetException;

import static org.assertj.core.api.Assertions.assertThat;

class TextWorldTest {

    private final TextWorld textWorld = new TextWorld();

    @Test
    void unwrapsInvocationTargetException() {
        textWorld.setLastException(
                new InvocationTargetException(new IllegalArgumentException("bad input")));

        assertThat(textWorld.getLastException())
                .isInstanceOf(IllegalArgumentException.class);
    }
}
```

Without the unwrapping, `TextCommonSteps` type checks (`the exception should be of type ...`, `NullPointerException should be thrown`, etc.) would see `InvocationTargetException` instead of the real cause.

### Output setter semantics

```java
textWorld.setOutput((List<String>) null); // getOutput() -> []
textWorld.setOutput("   ");               // blank  -> getOutput() -> []
textWorld.setOutput("abc");               // getOutput() -> [abc]
textWorld.setOutput(List.of("a", "b"));   // getOutput() -> [a, b]
```

## Notes

- Which bundled steps touch which fields (verified against `TextCommonSteps`):
  - `input is {string}` → `setInput`, `alphabet is {string}` → `setAlphabet`, `date is {string}` → `setDate`.
  - exception steps → read `getLastException()`; `output should be ...` steps → read `getOutput()`; `success should be {string}` → reads `isSuccess()`; `parsed date should be {string}` → reads `getParsedDate()`.
- Free slots with no bundled writer: `text`, `parsedDate`, and the writing side of `output`, `success`, `lastException` — fill them from your own `When` steps.
- `success` is a primitive `boolean`, so it defaults to `false` in every scenario; `passwordCompliant`-style three-state logic is not needed here, use `Boolean` fields in your own worlds for that.
- `setLastException` unwraps `ServletException` only one level (to its cause, if non-null) but loops through arbitrarily nested `InvocationTargetException`s (per the source Javadoc).

## See Also

- [TextCommonSteps](../TextCommonSteps.md) — the steps built on this world
- [NumberWorld](NumberWorld.md), [RestWorld](RestWorld.md), [UserWorld](UserWorld.md) — the other scenario-scoped beans
- [CucumberTestsBase](../CucumberTestsBase.md) — how suites pick up the glue
- [Module README](../../../../../../README.md)
