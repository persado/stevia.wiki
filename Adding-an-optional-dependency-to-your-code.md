### Groundwork
In many occurences in our projects, we have the need to add an optional dependency that does not require us to add the relative libraries in the class path. In Java this is possible, as long as some rules are followed correctly:
* The class that invokes this dependency, must not directly link to it. So no "import ....*" or similar.
* Reflection is "cool" but also dangerous, keep in mind that exceptions may happen. So wait for them.
* Reflection will help, but to be really "optional" and "modular", you need to invoke an "in between" class and put your logic there. When accessing the "in between", better do this via an interface that exists in your code. Then, linking will be much easier.

### Tackling the classpath issue
In the easiest form, you need to see if the class/module exists. Do that via a Class.forName(....) call, specifying the full pathname. If this succeeds, you're fine. Otherwise an exception will be thrown. Catch it and you're also fine, but no module/class exists.

Example: https://github.com/persado/stevia/commit/0535cc892da65b3741645f125ab6b25868fcc751 - find the method seleniumServerInClassPath():
```java
	private boolean seleniumServerInClassPath() {
		try {
			Class.forName("org.openqa.selenium.server.SeleniumServer");
			return true;
		} catch (ClassNotFoundException e) {
			return false;
		}
	}
```

### Add the relative code to invoke optional functionality
Again, not for the faint-hearted. Process is simple - Get the class you want, decide if you want to call a constructor or method - find the method via reflection (Method class in Java) and add the necessary parameters. See here:
```java
private void seleniumServerLoadAndStart() {
		try {
			Class seleniumServerClazz = Class.forName("org.openqa.selenium.server.SeleniumServer");
			Class remoteControlConfigurationClazz = Class.forName("org.openqa.selenium.server.RemoteControlConfiguration");
			Object remoteControlConf = remoteControlConfigurationClazz.newInstance();
			Constructor constructor = seleniumServerClazz.getConstructor(remoteControlConfigurationClazz);
			constructor.setAccessible(true);
			Object seleniumServerObj = constructor.newInstance(remoteControlConf);
			Method startMethod = seleniumServerClazz.getMethod("start");
			startMethod.invoke(seleniumServerObj);
			SteviaTestBase.seleniumServer = new Object [] {seleniumServerObj, seleniumServerClazz.getMethod("stop")};
			isRCStarted=true;
		} catch (Exception e) {
			STEVIA_TEST_BASE_LOG.error("Selenium Server cannot be started, the class path does not contain it. Modify your pom.xml to include it",e);
		}
	}
```

Some "tricks of the trade" as seen in the code above:
* Make sure the method you are about to call is not a private one; you can ensure this via calling the 'setAccessible()' method on the Method object you just discovered.
* Make sure you're not trying to call an instance method without having an object first; it will definitely fail! On the other hand, calling static methods is easier - one less dynamic call.
* Prepare to catch all possible exceptions - calling code dynamically like that does not protect you from anything, including code evolution. The other side (the callee) may have just changed the signature of the method, making it totally hidden from you (e.g. added a new parameter, changed name). 

### Wire these together
So now we have two things - the check to see if the module exists, and the invocation of the respective constructor. Lets wire them together:
```java
	if(seleniumServerInClassPath()) {
		seleniumServerLoadAndStart();
	} else {
		LOG.error("Selenium server is not in the classpath, please modify and retry");
	}
```

Voila! Selenium RC Server will be available only if you add it in your classpath - not by us adding it in our maven dependencies. Enjoy!