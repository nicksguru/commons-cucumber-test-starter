# RestCommonSteps

`guru.nicks.commons.cucumber.RestCommonSteps` — module `commons-cucumber-test-starter`.

MockMvc-backed Cucumber steps for invoking an HTTP endpoint inside a scenario and asserting the response status. Combine it with `RestWorld` when you need to inspect the full response (body, headers) in your own steps.

## Overview

- `Given endpoint {string}` — stores the URL (optionally a template with `{}` placeholders) in `RestWorld`.
- `Given endpoint variables` — converts a single-column data table into positional URI variables for the template.
- `Given request content type {string}` — overrides the content type; `RestWorld` defaults it to `application/json`.
- `When endpoint is invoked` — performs the request via the injected `MockMvc` and stores the `ResultActions` in `RestWorld`.
- `Then HTTP status is {int}` — asserts the stored result with `status().is(int)`.

## Quick Start

```gherkin
Given endpoint "/api/users/{}"
And endpoint variables
  | 42 |
When endpoint is invoked
Then HTTP status is 200
```

## Examples

### URL template with several variables

Placeholders are filled positionally, in table row order (same contract as `MockMvcRequestBuilders` templates):

```gherkin
Given endpoint "/api/users/{}/roles/{}"
And endpoint variables
  | 42    |
  | admin |
When endpoint is invoked
Then HTTP status is 204
```

### Custom content type

Without this step the request goes out as `application/json` (the `RestWorld` field default):

```gherkin
Given endpoint "/api/ping"
And request content type "text/plain"
When endpoint is invoked
Then HTTP status is 415
```

### Inspecting the response in your own steps

`RestCommonSteps` stores the invocation result in `RestWorld`; additional assertions read it from there:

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

## Notes

- Every invocation is a **POST** (`MockMvcRequestBuilders.post`) — there is no bundled step for other HTTP methods; write your own steps reusing `RestWorld.getUrlTemplate()` and friends.
- The request carries no payload: only the URL and the `Content-Type` header are set.
- `MockMvc` is constructor-injected together with `RestWorld`, so the Cucumber Spring context must expose a `MockMvc` bean (e.g. from `@AutoConfigureMockMvc` in your test configuration).
- If `endpoint variables` was never called, the request is performed with zero URI variables (the source normalizes `null` to an empty array).

## See Also

- [RestWorld](world/RestWorld.md) — the state these steps read and write
- [SecurityCommonSteps](SecurityCommonSteps.md) — authenticated vs anonymous request scenarios
- [CucumberTestsBase](CucumberTestsBase.md) — how suites pick up this glue
- [Module README](../../../../../README.md)
