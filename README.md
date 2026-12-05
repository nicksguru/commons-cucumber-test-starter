# [Nicks.Guru](https://nicks.guru) Commons Cucumber Test Starter

:rocket:
![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/cucumber-test-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/cucumber-test-starter?label=&color=orange&cacheSeconds=10800)

Starter for running tests with Cucumber.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
      <groupId>guru.nicks.commons</groupId>
      <artifactId>cucumber-test-starter</artifactId>
      <scope>test</scope>
  </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-cucumber-test-starter/apidocs).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.cucumber` — suite configuration and shared steps

| Class                                                                          | Purpose                                                                                        |
|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [CucumberConstants](docs/guru/nicks/commons/cucumber/CucumberConstants.md)     | Shared suite constants: engine ID, glue package, feature classpath, tag filter, report plugins |
| [CucumberTestsBase](docs/guru/nicks/commons/cucumber/CucumberTestsBase.md)     | JUnit 5 `@Suite` base class — extend it to run all Cucumber features of a Maven module         |
| [NumberCommonSteps](docs/guru/nicks/commons/cucumber/NumberCommonSteps.md)     | `Given` steps storing up to three `int`/`long`/`double` values into `NumberWorld`              |
| [RestCommonSteps](docs/guru/nicks/commons/cucumber/RestCommonSteps.md)         | MockMvc steps: endpoint template + variables, POST invocation, HTTP status assertion           |
| [SecurityCommonSteps](docs/guru/nicks/commons/cucumber/SecurityCommonSteps.md) | Steps impersonating an admin or resetting to anonymous via `SecurityContextHolder`             |
| [TextCommonSteps](docs/guru/nicks/commons/cucumber/TextCommonSteps.md)         | Shared exception/text/date steps plus the custom `{booleanValue}` parameter type               |
| [UserCommonSteps](docs/guru/nicks/commons/cucumber/UserCommonSteps.md)         | `Given` steps storing user ID, name, and email into `UserWorld`                                |

#### `guru.nicks.commons.cucumber.world` — scenario-scoped state ("worlds")

| Class                                                                | Purpose                                                                                        |
|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [NumberWorld](docs/guru/nicks/commons/cucumber/world/NumberWorld.md) | Scenario-scoped slots for nine numeric values (`int`/`long`/`double` × 3)                      |
| [RestWorld](docs/guru/nicks/commons/cucumber/world/RestWorld.md)     | Scenario-scoped MockMvc state: URL template, URI variables, content type, last `ResultActions` |
| [TextWorld](docs/guru/nicks/commons/cucumber/world/TextWorld.md)     | Scenario-scoped text-test state with `ServletException`/`InvocationTargetException` unwrapping |
| [UserWorld](docs/guru/nicks/commons/cucumber/world/UserWorld.md)     | Scenario-scoped user fields: ID, username, password, email, password-policy flag               |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
