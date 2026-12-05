# CucumberConstants

`guru.nicks.commons.cucumber.CucumberConstants` — module `commons-cucumber-test-starter`.

Static constants shared by all Cucumber suites of the project: JUnit engine ID, glue package, feature classpath, tag filter, and report plugins. You rarely need to reference them directly — [CucumberTestsBase](CucumberTestsBase.md) already wires them into suite annotations — but they are handy when a module declares its own suite and wants to reuse (or selectively override) one parameter while keeping the rest.

## Overview

- `ENGINE_NAME` (`"cucumber"`) — the value for `@IncludeEngines`.
- `GLUE_PROPERTY` (`"guru.nicks"`) — package (and its subpackages, preferably `cucumber`) where step definitions must reside; the value for `Constants.GLUE_PROPERTY_NAME`.
- `FEATURES_CLASSPATH` (`"src/test/resources/cucumber"`) — subdirectory under `src/test/resources` where `*.feature` files reside; the value for `Constants.FEATURES_PROPERTY_NAME`.
- `FILTER_TAGS_PROPERTY` (`"not @disabled"`) — skips all scenarios tagged `@disabled`; the value for `Constants.FILTER_TAGS_PROPERTY_NAME`.
- `PLUGIN_PROPERTY` — enables `pretty` and `summary` console output plus HTML (`target/site/cucumber-reports/index.html`) and JSON (`target/site/cucumber-reports/cucumber.json`) reports.

## Quick Start

```java
import guru.nicks.commons.cucumber.CucumberConstants;
import io.cucumber.junit.platform.engine.Constants;
import org.junit.platform.suite.api.ConfigurationParameter;
import org.junit.platform.suite.api.IncludeEngines;
import org.junit.platform.suite.api.Suite;

@Suite
@IncludeEngines(CucumberConstants.ENGINE_NAME)
@ConfigurationParameter(key = Constants.FILTER_TAGS_PROPERTY_NAME,
        value = CucumberConstants.FILTER_TAGS_PROPERTY)
public class MyCucumberTests {
}
```

## Examples

### The default wiring (as done by CucumberTestsBase)

`CucumberTestsBase` consumes every constant via JUnit Platform suite annotations — this is exactly how the values flow:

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

### Report output locations

After `mvn test`, the `PLUGIN_PROPERTY` value produces:

```text
target/site/cucumber-reports/index.html     <- HTML report
target/site/cucumber-reports/cucumber.json  <- JSON report (CI-friendly)
```

## Notes

- The class is annotated with Lombok `@UtilityClass`: it cannot be instantiated or subclassed, and its members are static.
- `FILTER_TAGS_PROPERTY` (the `not @disabled` filter) works in Maven builds, but **not** in the IDE — scenarios tagged `@disabled` still run there (per the source Javadoc).
- The glue package `guru.nicks` covers step definitions of *all* modules in the project; the Javadoc notes that testing protected methods may require placing a step class in the same package as the method being tested.

## See Also

- [CucumberTestsBase](CucumberTestsBase.md) — the suite that consumes these constants
- [TextCommonSteps](TextCommonSteps.md), [RestCommonSteps](RestCommonSteps.md) — step definitions living under the glue package
- [Module README](../../../../../README.md)
