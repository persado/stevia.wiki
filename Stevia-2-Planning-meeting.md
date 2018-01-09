The following targets (milestones) are part of what we call Stevia v2.0

* Spring 5 / Spring Boot / Java 8+
  * Spring 5 - update from Spring 3 and xml dependencies to a more consistent Annotations-based config
  * Spring Boot - auto-configuration support with sane defaults (e.g. Local Firefox by default)
  * Java 8 / lambdas usage or other new features (e.g. nio2)
  * Module and dependencies breakdown which provides a single dependency customised for specific browser; core remains the same
* Remove Test Frameworks Dependency
  * Stevia annotations for @TestMethod / @SetupMethod / @TearDownMethod (own testing framework)
  * Stevia JSON data provider annotation @DataProvider
  * Stevia Parallel support @ParallelExecution( closeOnExit = true, classes={ }, additionalProperties={} ) 
  * Stevia context updates to read/support environment
  * Stevia Soft Assertions
* Support of external tools for reporting (e.g. Allure)
  * Text execution listener to produce JUnit-compatible xml files
  * Screenshot of browser if supported 
* Support for API testing
  * Use of a web controller without a browser driver, e.g. WebControllerWithoutBrowser
* Stevia API cleanup
  * Remove of methods that are old and not used anymore
* Mobile testing support
  * Support for Selenium mobile drivers 