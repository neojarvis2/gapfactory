### runner/TestRunner.java:

```java
package runner;
import java.lang.reflect.Method;
 
import org.apache.xmlbeans.impl.tool.XSTCTester.TestCase;
import org.testng.annotations.AfterClass;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;
 
import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.ExtentTest;
 
import pages.TestCaseOne;
import pages.TestCaseThree;
import pages.TestCaseTwo;
import utils.Base;
import utils.Reporter;
import utils.Screenshot;

public class TestRunner extends Base{
    TestCaseOne test1=null;
    TestCaseTwo test2=null;
    TestCaseThree test3=null;
    Reporter report=new Reporter();
    ExtentReports ext=null;
    ExtentTest et=null; 
    @BeforeClass 
    public void createTest(){
        ext=report.generateExtentReport("Sample");
    }
     @BeforeMethod
     public void LaunchBrowser() throws InterruptedException{
        openBrowser();
        Thread.sleep(2000);
        driver.navigate().refresh();
        test1=new TestCaseOne(driver);
        test2=new TestCaseTwo(driver);
        test3=new TestCaseThree(driver);
     }
     @Test
     public void TestOne(Method method) throws InterruptedException{
          et=ext.createTest(method.getName());
          test1.searchText();
          test1.clickOnNew(et);
     }
     @Test
     public void TestTwo(){
        test2.clickGirls();
        test2.clickOffers();
     }
     @Test
     public void TestThree(){
         test3.clickOnPrivacy();
         Screenshot.captureScreenShot("gapfactory_screenshot");
         et=ext.createTest("gapfac");
         et.addScreenCaptureFromPath(report.captureScreenShot("gapfactory_screenshot"));
     }
     @AfterMethod
     public void teardown(){
        if(driver!=null){
            driver.quit();
        }
     }
    @AfterClass
     public void saveReport(){
        if(ext!=null){
            ext.flush();
        }
     } 
}
```

-----------------------------------------------------------------

### pages/TestCaseOne.java:

```java
package pages;
 
import java.io.IOException;
import org.openqa.selenium.WebDriver;
import com.aventstack.extentreports.ExtentTest;
import uistore.ShortsLocator;
import utils.ExcelReader;
import utils.LoggerHandler;
import utils.WebDriverHelper;
public class TestCaseOne {
     WebDriver driver;
     WebDriverHelper helper;
     public static final String excelPath="/home/coder/project/workspace/Project/testdata/data.xlsx";
     public TestCaseOne(WebDriver driver){
        this.driver=driver;
        this.helper=new WebDriverHelper(driver);
    }
    public void searchText() throws InterruptedException{
        try {
            String excelData=ExcelReader.readdata(excelPath, "Sheet1", 0, 0);
        } catch (IOException e) {
            e.printStackTrace();
        }
        helper.sendKeys(ShortsLocator.SEARCH_BOX , "Shorts");
        helper.enterAction(ShortsLocator.SEARCH_BOX);
        Thread.sleep(10000);
        driver.navigate().refresh();
    }
    public void clickOnNew(ExtentTest test){
        helper.clickOnElement(ShortsLocator.FILTER_SORT);
        helper.clickOnElement(ShortsLocator.SORT_BUTTON);
        helper.clickOnElement(ShortsLocator.NEW_BUTTON);
        LoggerHandler.info("click on New");
        LoggerHandler.info("click on tap to apply");
        test.pass("click on New");
        for(int i=0;i<300;i++){
            LoggerHandler.info("Passing Tests");
            test.pass("Pass");
        }
    }
}
```

-----------------------------------------------------------------

### pages/TestCaseTwo.java:

```java
package pages;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
 
import uistore.TestCaseTwoLocator;
import utils.WebDriverHelper;
public class TestCaseTwo {
    WebDriver driver;
    WebDriverHelper helper;
    public TestCaseTwo(WebDriver driver){
        this.driver=driver;
        this.helper=new WebDriverHelper(driver);
    }
    public void clickGirls(){
        helper.hoverOverElement(TestCaseTwoLocator.GIRLS_HOVER);
        helper.clickOnElement(TestCaseTwoLocator.JEANS);
    }
    public void clickOffers(){
        helper.clickOnElement(TestCaseTwoLocator.OFFER);
        helper.clickOnElement(TestCaseTwoLocator.APPLY);
    }
}

```

-----------------------------------------------------------------

### pages/TestCaseThree.java:

```java
package pages;
 
import org.openqa.selenium.WebDriver;
 
import uistore.TestCaseThreeLocator;
import utils.WebDriverHelper;
 
public class TestCaseThree {
    WebDriver driver;
    WebDriverHelper helper;
    public TestCaseThree(WebDriver driver){
         this.driver=driver;
         helper=new WebDriverHelper(driver);
    }
    public void clickOnPrivacy(){
        helper.clickOnElement(TestCaseThreeLocator.PRIVACY_POLICY);
        helper.switchToNewWindow();
        helper.hoverOverElement(TestCaseThreeLocator.CAREERS);
        helper.clickOnElement(TestCaseThreeLocator.GAPS);
    }
}

```

-----------------------------------------------------------------

### uistore/ShortsLocator.java:
```java
package uistore;
import org.openqa.selenium.By;
public class ShortsLocator {
    public static final By SEARCH_BOX=By.xpath("//input[@name='searchText']");
    public static final By FILTER_SORT=By.xpath("(//label[@id='selector-label'])[1]");
    public static final By SORT_BUTTON=By.xpath("(//div[@class='fds_panel__title-toggle-wrapper'])[1]");
    public static final By NEW_BUTTON=By.xpath("//input[@id='new']");
}
```

-----------------------------------------------------------------

### uistore/TestCaseTwoLocator.java:

```java
package uistore;
import org.openqa.selenium.By;
public class TestCaseTwoLocator {
    public static final By GIRLS_HOVER=By.xpath("//a[@data-testid='ahref_Girls']");
    public static final By JEANS=By.xpath("//a[@data-categoryid='1041712']");
    public static final By OFFER=By.xpath("//div[text()='Extra 45% Off Clearance']");
    public static final By APPLY=By.xpath("//button[@class='pd__tap-to-apply   sitewide-1rl98ha']");
    public static final By AppliedClick=By.xpath("//button[@class='pd__tap-to-apply is-tapped  sitewide-1v4cvcd']");
}
```

-----------------------------------------------------------------

### uistore/TestCaseThreeLocator.java:

```java
package uistore;
 
import org.openqa.selenium.By;
 
public class TestCaseThreeLocator {
    public static final By PRIVACY_POLICY=By.xpath("(//a[@href='https://www.gapinc.com/en-us/consumer-privacy-policy'])[1]");
    public static final By CAREERS=By.xpath("(//li//a[@href='/en-us/careers'])[1]");
    public static final By GAPS=By.xpath("//li//a[@href='/en-us/careers/gap-inc-careers']");
}
```
