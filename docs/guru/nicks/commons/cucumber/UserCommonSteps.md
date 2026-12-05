# UserCommonSteps

`guru.nicks.commons.cucumber.UserCommonSteps` — module `commons-cucumber-test-starter`.

Cucumber `Given` step definitions that store user identity fields — ID, name, email — into `UserWorld`. Reach for it when features describe user-centric behavior (lookup by ID, profile updates, email validation) before a `When` step calls the method under test.

## Overview

- `Given user ID is {string}` → `UserWorld.setUserId(String)`.
- `Given user name is {string}` → `UserWorld.setUsername(String)`.
- `Given user email is {string}` → `UserWorld.setEmail(String)`.
- Constructor-injected with `UserWorld`, so the class must be a bean in the Cucumber Spring context.

## Quick Start

```gherkin
Given user ID is "42"
And user name is "jdoe"
And user email is "jdoe@example.com"
# ... your own When-step consumes UserWorld ...
```

## Examples

### Reading the stored values in your own steps

```java
import guru.nicks.commons.cucumber.world.UserWorld;
import io.cucumber.java.en.Then;
import lombok.RequiredArgsConstructor;

import static org.assertj.core.api.Assertions.assertThat;

@RequiredArgsConstructor
public class MyUserSteps {

    // DI
    private final UserWorld userWorld;

    @Then("the lookup should find that user")
    public void theLookupShouldFindThatUser() {
        assertThat(userWorld.getUserId()).isEqualTo("42");
    }
}
```

### Setting the fields UserCommonSteps does not cover

`UserWorld` also has `password` and `passwordCompliant` fields with no bundled `Given` step — define your own in the same style:

```java
import guru.nicks.commons.cucumber.world.UserWorld;
import io.cucumber.java.en.Given;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class MyPasswordSteps {

    // DI
    private final UserWorld userWorld;

    @Given("user password is {string}")
    public void userPasswordIs(String password) {
        userWorld.setPassword(password);
    }
}
```

## Notes

- Values live in `UserWorld`, which is scenario-scoped: each scenario starts with a fresh copy where all fields are `null`.
- None of the steps validate the stored values — `"user ID is \"\""` simply stores an empty string; add validation in your own steps if the test needs it.
- `passwordCompliant` (a `Boolean`, "syntactically, i.e. as per password policy" per the source Javadoc) stays `null` until your own steps set it.

## See Also

- [UserWorld](world/UserWorld.md) — where the values are stored
- [TextCommonSteps](TextCommonSteps.md) — exception assertions and `output` checks that typically follow
- [CucumberTestsBase](CucumberTestsBase.md) — how suites pick up this glue
- [Module README](../../../../../README.md)
