## Overview
In latest stevia [commit](https://github.com/persado/stevia/commit/3f810bfc36da9445bb959273a404ee491bde8562) in master, we add the ability to extend the framework with additional web controllers at compile/runtime. 

## How this works

###Backgrounder

Stevia automatically includes the following extension spring contexts found in the classpath:
* the test beans of your application (`META-INF/spring/test-beans-*.xml`)
* extension points for augmenting the framework (`META-INF/spring/stevia-extensions-drivers-*.xml`)
Got it?

###Extending controllers support

We use the `stevia-extensions-drivers-*.xml` to add to our context the needed wiring for driver registrations. The following two statements are necessary:

```
<bean id="xyzController" class="com.mycompany.stevia.controllers.XYZWebController" scope="prototype" />
<bean id="xyz-driver" class="com.persado.oss.quality.stevia.selenium.core.controllers.registry.Driver"
  p:name="xyzDriver" p:className="com.mycompany.stevia.controllers.factories.xyzWebControllerFactoryImpl"/>
```

The first statement is obvious - you're registering a controller `XYZWebController` (_must be extending WebController_ for this to work, right?) in your context.
The second statement is a bit weird - you're using one of our classes (`...registry.Driver`) to pass two arguments to it: `p:name` and `p:className`. 

The `p:name` argument must be *exactly the same* as the name you use in the testng.xml to specify the driver to use. We already support 'webdriver' and 'selenium', so figure your own now.

The `p:className` argument must be a fully-qualified name of a class implementing `WebControllerFactory`. We dynamically instanciate the factory, and using the implemented Factory methods we will configure the bean to launch a new test framework runner. Now that we've covered Selenium and Webdriver, QTP anyone?

