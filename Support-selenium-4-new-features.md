Stevia new release supports Selenium 4 new features such as : 

1. **Selenium Relative Locators**

* above()
* below()
* toLeftOf()
* toRightOf()
* near()

Stevia **implements** Relative Locators such as : 

* Find an element that is at **most 50px away** from the specified element.

`public WebElement findTagNearElement(String tag,String nearOfElement)`

* Finds WebElement with specific tag which is **left** to specific locator

`public WebElement findTagToTheLeftOfElement(String tag,String leftOfElement)`

* Finds WebElement with specific tag which is **right** to specific locator

`public WebElement findTagToTheRightOfElement(String tag,String right OfElement)`

* Finds WebElement with specific tag which is **above** specific locator

`public WebElement findTagAboveElement(String tag,String aboveOfElement)`

* Finds WebElement with specific tag which is **above** specific locator and to the **left** of other locator

`public WebElement findTagAboveElementToTheLeftOfElement(String tag,String aboveOfElement,String leftOfLocator)`



and some others found under the `WebDriverWebController` class  


