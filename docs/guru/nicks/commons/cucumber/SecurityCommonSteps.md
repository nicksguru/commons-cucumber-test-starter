# SecurityCommonSteps

`guru.nicks.commons.cucumber.SecurityCommonSteps` — module `commons-cucumber-test-starter`.

Two Cucumber `Given` steps that control Spring Security's `SecurityContextHolder` inside a scenario: impersonate an admin, or reset to anonymous. Pair with `RestCommonSteps` to test the same endpoint as an authorized and as an anonymous user.

## Overview

- `Given current user has admin role` — installs a `UsernamePasswordAuthenticationToken` whose principal is `org.springframework.security.core.userdetails.User` named `admin` (password `"N/A"`, credentials `null`) with a single authority, `ROLE_ADMIN`.
- `Given current user is anonymous` — clears authentication with `setAuthentication(null)`.
- No Spring beans are injected — the class works with any Cucumber setup.

## Quick Start

```gherkin
Given current user has admin role
When endpoint is invoked
Then HTTP status is 200
```

## Examples

### Admin access allowed

```gherkin
Scenario: admin may delete a user
  Given current user has admin role
  And endpoint "/api/users/{}"
  And endpoint variables
    | 42 |
  When endpoint is invoked
  Then HTTP status is 204
```

### Anonymous access rejected

```gherkin
Scenario: anonymous may not delete a user
  Given current user is anonymous
  And endpoint "/api/users/{}"
  And endpoint variables
    | 42 |
  When endpoint is invoked
  Then HTTP status is 401
```

## Notes

- **The authentication affects all scenarios running (possibly in parallel) in the same thread** — this warning comes straight from the source Javadoc: `SecurityContextHolder` is thread-local, so a `Given` step leaks into any subsequent scenario reusing that thread until overwritten.
- `current user is anonymous` sets authentication to `null`; it does not restore any previously saved value, so there is no built-in "undo" for `current user has admin role` other than that step.
- The principal is a plain `org.springframework.security.core.userdetails.User` (`admin` / `"N/A"` / `ROLE_ADMIN`) — it exists only to satisfy method-security checks, not to match real user data.

## See Also

- [RestCommonSteps](RestCommonSteps.md) — the endpoint invocation steps usually combined with these
- [RestWorld](world/RestWorld.md) — the request state shared between the steps
- [CucumberTestsBase](CucumberTestsBase.md) — how suites pick up this glue
- [Module README](../../../../../README.md)
