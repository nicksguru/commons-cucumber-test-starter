# RestWorld

`guru.nicks.commons.cucumber.world.RestWorld` — module `commons-cucumber-test-starter`.

Scenario-scoped state bean for HTTP tests: the endpoint URL template, its URI variables, the request content type, and the last MockMvc invocation result. `RestCommonSteps` drives it; extend your own steps with it to assert on response details beyond the HTTP status.

## Overview

- Fields (Lombok `@Data` getters/setters):
  - `urlTemplate` (`String`) — a template or a real address; MockMvc request builders accept a template plus variables to insert (per the source Javadoc, cf. `MockMvcRequestBuilders.get(String, Object...)`).
  - `uriVariables` (`Object[]`) — positional values for the `{}` placeholders.
  - `requestContentType` (`String`) — initialized to `"application/json"`, so requests default to JSON.
  - `invocationResult` (`org.springframework.test.web.servlet.ResultActions`) — the response of the last `When endpoint is invoked` step.
- `@Component` + `@ScenarioScope` — a fresh copy per scenario, so state never leaks between scenarios (per the source Javadoc: domain-specific, not feature-specific state).

## Quick Start

```java
import guru.nicks.commons.cucumber.world.RestWorld;
import io.cucumber.java.en.Then;
import lombok.RequiredArgsConstructor;

import static org.assertj.core.api.Assertions.assertThat;

@RequiredArgsConstructor
public class MyRestSteps {

    // DI
    private final RestWorld restWorld;

    @Then("response body contains {string}")
    public void responseBodyContains(String substring) throws Exception {
        String body = restWorld.getInvocationResult()
                .andReturn()
                .getResponse()
                .getContentAsString();

        assertThat(body).contains(substring);
    }
}
```

## Examples

### Scenario flow

`RestCommonSteps` fills the world step by step:

```gherkin
Given endpoint "/api/users/{}"          # -> restWorld.setUrlTemplate(...)
And endpoint variables                  # -> restWorld.setUriVariables(...)
  | 42 |
When endpoint is invoked                # -> restWorld.setInvocationResult(mockMvc.perform(post(...)))
Then HTTP status is 200
```

### Reading the invocation result

The stored `ResultActions` supports the full MockMvc assertion API:

```java
restWorld.getInvocationResult()
        .andExpect(jsonPath("$.name").value("jdoe"));
```

### Changing the content type from a custom step

```java
restWorld.setRequestContentType("application/xml");
```

## Notes

- `invocationResult` is `null` until a `When endpoint is invoked` step has run in the current scenario — guard custom steps accordingly.
- The content type default (`"application/json"`) comes from the field initializer, not from any step; `RestCommonSteps` only overrides it when the feature says so.
- Every bundled invocation is a POST; for other HTTP methods, build your own request from `getUrlTemplate()` and `getUriVariables()` and store it back with `setInvocationResult(...)`.

## See Also

- [RestCommonSteps](../RestCommonSteps.md) — the steps that populate this world
- [SecurityCommonSteps](../SecurityCommonSteps.md) — authenticated vs anonymous request scenarios
- [TextWorld](TextWorld.md), [NumberWorld](NumberWorld.md), [UserWorld](UserWorld.md) — the other scenario-scoped beans
- [Module README](../../../../../../README.md)
