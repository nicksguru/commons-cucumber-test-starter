# UserWorld

`guru.nicks.commons.cucumber.world.UserWorld` — module `commons-cucumber-test-starter`.

Scenario-scoped state bean holding user identity fields — user ID, username, password, email, and a password-policy compliance flag — shared between the steps of one scenario. `UserCommonSteps` fills the identity fields; password-related slots are for your own steps.

## Overview

- Fields (Lombok `@Data` getters/setters): `userId`, `username`, `password` (`String`), `email` (`String`), `passwordCompliant` (`Boolean`).
- `passwordCompliant` is "syntactically, i.e. as per password policy" (source Javadoc) — a three-state `Boolean` where `null` means "not evaluated yet".
- `@Component` + `@ScenarioScope` — each scenario gets a fresh copy, so there is nothing to reset between scenarios (per the source Javadoc: domain-specific, not feature-specific state).

## Quick Start

```java
import guru.nicks.commons.cucumber.world.UserWorld;
import io.cucumber.java.en.Given;
import io.cucumber.java.en.Then;
import lombok.RequiredArgsConstructor;

import static org.assertj.core.api.Assertions.assertThat;

@RequiredArgsConstructor
public class MyPasswordSteps {

    // DI
    private final UserWorld userWorld;

    @Given("user password is {string}")
    public void userPasswordIs(String password) {
        userWorld.setPassword(password);
    }

    @Then("password should be compliant")
    public void passwordShouldBeCompliant() {
        assertThat(userWorld.getPasswordCompliant()).isTrue();
    }
}
```

## Examples

### Scenario flow

`UserCommonSteps` fills the identity fields, custom steps handle passwords:

```gherkin
Given user name is "jdoe"
And user password is "s3cret-Passw0rd!"
When the password policy is checked
Then password should be compliant
```

### Evaluating the compliance flag

Your `When` step stores the policy verdict; `null` distinguishes "not checked" from `false`:

```java
userWorld.setPasswordCompliant(isCompliant(password)); // Boolean.TRUE / FALSE
```

## Notes

- All fields start out `null` in every fresh scenario; nothing is validated by the world itself.
- Only `userId`, `username`, and `email` have bundled `Given` steps (in `UserCommonSteps`) — `password` and `passwordCompliant` are written exclusively by your own steps.
- Because `passwordCompliant` is a `Boolean` (not `boolean`), `getPasswordCompliant()` can return `null`; assert with `isTrue()`/`isFalse()`/`isNull()` accordingly.
- Inject it by constructor (e.g. with Lombok `@RequiredArgsConstructor`), exactly like the bundled step classes do.

## See Also

- [UserCommonSteps](../UserCommonSteps.md) — the `Given` steps for identity fields
- [TextWorld](TextWorld.md), [NumberWorld](NumberWorld.md), [RestWorld](RestWorld.md) — the other scenario-scoped beans
- [CucumberTestsBase](../CucumberTestsBase.md) — how suites pick up the glue
- [Module README](../../../../../../README.md)
