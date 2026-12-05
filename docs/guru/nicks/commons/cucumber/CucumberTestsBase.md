# CucumberTestsBase

`guru.nicks.commons.cucumber.CucumberTestsBase` — module `commons-cucumber-test-starter`.

An empty JUnit 5 suite that runs all Cucumber features of a Maven module with one shared configuration. Extend it with an empty class in your test sources — that is the entire integration; there is nothing to override.

## Overview

- `@Suite` + `@IncludeEngines("cucumber")` — JUnit Platform discovers and runs everything reported by the Cucumber engine.
- Glue is fixed to `guru.nicks` and its subpackages, so step definitions shared across modules are found automatically.
- Features are read from `src/test/resources/cucumber` of each module.
- Plugins produce `pretty`/`summary` console output plus HTML and JSON reports under `target/site/cucumber-reports/`.
- Scenarios tagged `@disabled` are skipped (in Maven builds; the filter does not apply in the IDE).

## Quick Start

```java
package guru.nicks.commons;

import guru.nicks.commons.cucumber.CucumberTestsBase;

/**
 * Runs all Cucumber tests defined in this Maven module. The name ends with 'Tests' (not 'IT') so that
 * it runs with 'mvn test' instead of 'mvn verify'.
 */
class CucumberTests extends CucumberTestsBase {
}
```

## Examples

### Inherited configuration

The base class carries the whole setup as suite annotations (values come from `CucumberConstants`):

```java
import guru.nicks.commons.cucumber.CucumberConstants;
import io.cucumber.junit.platform.engine.Constants;
import org.junit.platform.suite.api.ConfigurationParameter;
import org.junit.platform.suite.api.IncludeEngines;
import org.junit.platform.suite.api.Suite;

@Suite
@IncludeEngines(CucumberConstants.ENGINE_NAME)
@ConfigurationParameter(key = Constants.GLUE_PROPERTY_NAME, value = CucumberConstants.GLUE_PROPERTY)
@ConfigurationParameter(key = Constants.FEATURES_PROPERTY_NAME, value = CucumberConstants.FEATURES_CLASSPATH)
@ConfigurationParameter(key = Constants.PLUGIN_PROPERTY_NAME, value = CucumberConstants.PLUGIN_PROPERTY)
@ConfigurationParameter(key = Constants.FILTER_TAGS_PROPERTY_NAME, value = CucumberConstants.FILTER_TAGS_PROPERTY)
public class CucumberTestsBase {
}
```

### Where to put features and step definitions

With the inherited glue and feature locations, a module's test sources typically look like this:

```text
src/test/java/guru/nicks/commons/CucumberTests.java       <- empty subclass of CucumberTestsBase
src/test/java/guru/nicks/commons/cucumber/MySteps.java    <- step definitions (under the glue package)
src/test/resources/cucumber/my_feature.feature            <- feature files
```

## Notes

- The base class is intentionally empty — it only carries suite annotations. Do not add test methods to it or to subclasses.
- Subclasses should be named so the build tool picks them up. Modules in this repository name the runner `CucumberTests` (ending with `Tests`, not `IT`) so CI collects code-coverage metrics from `mvn test`, which doesn't run `mvn verify`.
- Because the feature location is a constant shared by all modules, each Maven module keeps its own `*.feature` files in the same place: `src/test/resources/cucumber`.

## See Also

- [CucumberConstants](CucumberConstants.md) — the values behind every annotation above
- [TextCommonSteps](TextCommonSteps.md), [NumberCommonSteps](NumberCommonSteps.md), [UserCommonSteps](UserCommonSteps.md), [RestCommonSteps](RestCommonSteps.md), [SecurityCommonSteps](SecurityCommonSteps.md) — ready-made step definitions for the glue package
- [NumberWorld](world/NumberWorld.md), [RestWorld](world/RestWorld.md), [TextWorld](world/TextWorld.md), [UserWorld](world/UserWorld.md) — scenario-scoped state beans
- [Module README](../../../../../README.md)
