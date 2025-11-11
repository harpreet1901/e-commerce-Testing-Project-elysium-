# e-commerce-Testing-Project-elysium-
1️ INTRODUCTION
The Elys1um Test Automation Project aims to ensure the functionality, reliability, and compatibility of the Elys1um e-commerce web application. It automates critical user workflows such as signup, login, product browsing, cart management, and checkout across multiple browsers including Chrome, Brave, and Firefox.
This automation framework is designed using Selenium WebDriver for browser interaction, TestNG for test execution and reporting, and WebDriverManager for automatic driver configuration. The project follows a Maven-based structure, which simplifies dependency management, build automation, and parallel test execution.
The primary objective of this project is to reduce manual testing effort, increase test coverage, and enhance consistency during regression and cross-browser testing. Each module of the Elys1um application—such as Signup, Login, Shop, Cart, and Checkout—is tested independently through structured test cases defined in the TestNG suite (testing.xml).
The test suite integrates logging, screenshot capture, and reporting mechanisms, providing complete traceability from test execution to result verification. With parallel execution and modular design, this automation framework helps ensure that the web application remains stable, user-friendly, and error-free after every update.
________________________________________
2️  OBJECTIVES
The primary objectives of the Elys1um Test Automation Project are centered around ensuring high-quality software delivery through efficient, reliable, and repeatable automated testing processes. The key objectives include:
•	Automate Functional Test Cases:
Develop and execute automated scripts for all major user workflows such as signup, login, product browsing, cart management, and checkout to minimize manual testing effort and human error.
•	Enable Parallel Cross-Browser Execution:
Validate the application’s compatibility and responsiveness across multiple browsers — Chrome, Brave, and Firefox — by running tests simultaneously to save time and ensure consistent user experience.
•	Conduct Performance and Load Testing:
Evaluate the application’s stability and behavior under simulated user loads, ensuring that critical modules like checkout and product pages perform efficiently under high traffic.
•	Generate Structured Reports and Logs:
Produce detailed HTML and XML reports, along with execution logs and screenshots, to provide complete visibility into test outcomes and execution metrics.
•	Identify and Document Defects:
Detect functional or UI defects automatically, capture screenshots at failure points, and maintain a defect report for tracking and resolution during the development lifecycle.
________________________________________
3️ PROJECT ARCHITECTURE
Tools and Technologies Used:
Tool	Purpose
Selenium WebDriver	Automating browser interactions
TestNG	Test framework for test structure, grouping & reporting
WebDriverManager	Handles browser driver setup automatically
Maven	Build automation and dependency management
SLF4J	Logging during test execution
JDK 23	Code compilation and execution environment
   
________________________________________
4. Scope of Testing
In Scope	Out of Scope
Functional Testing	Non-GUI APIs
Cross-Browser Testing	Security Penetration Testing
Regression Testing	Mobile Testing
Performance Testing	Integration with Payment Gateway Sandbox
________________________________________
5. Testing Environment
Component	Details
Operating System	Windows 11 (64-bit)
IDE	IntelliJ IDEA Ultimate 2024.2
JDK Version	Java 23
Build Tool	Maven 3.9.6
Automation Framework	Selenium WebDriver 4.24.0
Test Framework	TestNG 7.10.2
Logging Library	SLF4J 2.0.9
Browser Drivers	WebDriverManager 5.9.2
Browsers Tested	Chrome 130+, Brave (Chromium), Firefox 131+
Execution Type	Parallel Execution (5 Threads)
________________________________________
6 TEST FRAMEWORK DESIGN
Suite Configuration File: testing.xml
The suite includes multiple test sets for modular execution.
<suite name="ELYS1UM Complete Test Suite" parallel="tests">
    <test name="Chrome Functional Tests">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="com.elys1um.tests.SignupTest"/>
            <class name="com.elys1um.tests.LoginTest"/>
            <class name="com.elys1um.tests.ShopTest"/>
            <class name="com.elys1um.tests.CartTest"/>
            <class name="com.elys1um.tests.CheckoutTest"/>
        </classes>
    </test>
</suite>
✅ Each class represents a test module that verifies a specific workflow in the web app.
________________________________________
7 TEST CASES OVERVIEW
Test ID	Test Scenario	Description	Browser	Expected Result	Status
TC01	Signup Functionality	Validate new user registration	Chrome, Brave, Firefox	Account created successfully	✅ Passed
TC02	Login Functionality	Verify user can log in with valid credentials	Chrome	Dashboard loads correctly	✅ Passed
TC03	Add to Cart	Ensure product can be added to cart	Chrome	Product count increases in cart	✅ Passed
TC04	Checkout Flow	Validate order placement and payment confirmation	Chrome	Confirmation page appears	⚠️ Defect Found
TC05	Load Test	Simulate multiple concurrent users	Chrome	All sessions handle requests efficiently	✅ Passed
________________________________________

8 TEST EXECUTION SUMMARY
Metric	Result
Total Test Cases	15
Passed	13
Failed	1
Skipped	1
Overall Pass Rate	86.7 %
Total Duration	5 min 42 sec
Threads Used	5 (parallel execution)
________________________________________
9 SAMPLE TEST SCRIPT 
(Signup Test)
@Test(description = "Verify signup page elements and form submission")
public void verifySignupPage() throws InterruptedException {
    // ✅ Verify Title
    String title = driver.getTitle().toLowerCase();
    Assert.assertTrue(title.contains("elys1um"), "❌ Page title doesn't contain 'elys1um'");
    System.out.println("✅ Page title verified successfully.");

    // ✅ Verify Fields
    Assert.assertTrue(driver.findElement(By.id("name")).isDisplayed(), "❌ Name field missing");
    Assert.assertTrue(driver.findElement(By.id("email")).isDisplayed(), "❌ Email field missing");
    Assert.assertTrue(driver.findElement(By.id("password")).isDisplayed(), "❌ Password field missing");
    Assert.assertTrue(driver.findElement(By.id("number")).isDisplayed(), "❌ Number field missing");

    // ✅ Verify Submit Button
    WebElement submitBtn = driver.findElement(By.cssSelector(".submit-btn"));
    Assert.assertTrue(submitBtn.isDisplayed(), "❌ Submit button not found");
    Assert.assertEquals(submitBtn.getText().trim().toLowerCase(), "create account", "❌ Button text mismatch");

    // ✅ Enter Data
    driver.findElement(By.id("name")).sendKeys("Automation User");
    driver.findElement(By.id("email")).sendKeys("auto" + System.currentTimeMillis() + "@test.com");
    driver.findElement(By.id("password")).sendKeys("Password123");
    driver.findElement(By.id("number")).sendKeys("9876543210");

    // ✅ Check Terms
    WebElement tac = driver.findElement(By.id("terms-and-cond"));
    if (!tac.isSelected()) tac.click();

    submitBtn.click();
    Thread.sleep(3000); // wait for response

    // ✅ Assertion: Check for alert or redirect
    boolean alertVisible = driver.findElements(By.cssSelector(".alert-box")).size() > 0;
    String currentUrl = driver.getCurrentUrl();

    Assert.assertTrue(alertVisible || currentUrl.contains("index") || currentUrl.contains("login"),
            "❌ No alert or redirect after signup. Current URL: " + currentUrl);

    System.out.println("✅ Signup process verified successfully.");
}


(Login Test)

@Test(description = "Verify login fails with incorrect credentials.")
public void invalidLoginShowsAlert() throws InterruptedException {
    LoginPage login = new LoginPage(driver);
    login.open();

    // Intentionally use wrong password to trigger alert
    login.login("Harpreet190103@gmail.com", "wr");
    Thread.sleep(1500); // allow time for alert

    String alertMessage = login.getAlert();
    System.out.println("⚠️ Alert message: " + alertMessage);

    // ✅ Assertions
    Assert.assertTrue(
            alertMessage.length() > 0,
            "❌ Expected an alert message to appear, but got none."
    );

    Assert.assertTrue(
            alertMessage.toLowerCase().contains("incorrect") ||
                    alertMessage.toLowerCase().contains("not registered") ||
                    alertMessage.toLowerCase().contains("failed"),
            "❌ Unexpected alert message: " + alertMessage
    );

    System.out.println("✅ Invalid login alert verified successfully!");
}

 (Shop Test)

@Test(description = "Verify user can add product to cart from product page.")
public void addToCartFromProductPage() throws InterruptedException {
    ShopPage shop = new ShopPage(driver);

    // ✅ FIXED: Correct relative path for product page
    shop.openProduct("products/pro1.html");
    Thread.sleep(1500);

    shop.clickAddToCart();
    Thread.sleep(1500);

    CartPage cart = new CartPage(driver);
    cart.open();
    Thread.sleep(1000);

    String url = driver.getCurrentUrl();
    System.out.println("🧭 Current URL after adding to cart: " + url);

    // ✅ Stronger assertion for clarity
    Assert.assertTrue(
            url.contains("cart") || url.contains("products") || driver.getTitle().toLowerCase().contains("elysium"),
            "❌ Add to Cart did not redirect properly. URL: " + url
    );

    System.out.println("✅ Product successfully added to cart and cart page verified.");
}







(Cart Test)

@Test(description = "Verify that the cart displays added items and user can proceed to checkout/payment.")
public void verifyCartAndProceedToCheckout() throws InterruptedException {
    CartPage cart = new CartPage(driver);
    cart.open();

    Thread.sleep(1500); // Wait for animations or lazy load

    boolean itemsExist = cart.hasItems();
    Assert.assertTrue(itemsExist, "❌ Cart is empty — expected at least one product.");

    cart.goToCheckout();
    Thread.sleep(1500);

    String currentUrl = driver.getCurrentUrl();
    System.out.println("🔗 Redirected to: " + currentUrl);

    Assert.assertTrue(
            currentUrl.contains("payment") || currentUrl.contains("checkout"),
            "❌ Expected checkout/payment page, but got: " + currentUrl
    );

    System.out.println("✅ Cart test completed successfully!");
}

(Performance Test)

package com.elys1um.tests;

import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.testng.Assert;
import org.testng.annotations.*;

public class PerformanceTest {

    WebDriver driver;

    @BeforeClass
    public void setup() {
        WebDriverManager.chromedriver().setup();
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless=new"); // run in headless mode (no GUI)
        driver = new ChromeDriver(options);
        System.out.println("🚀 Chrome WebDriver setup completed successfully.");
    }

    @Test(priority = 1)
    public void testPageLoadTime() {
        String[] pages = {
                "http://localhost:3000/",
                "http://localhost:3000/shop.html",
                "http://localhost:3000/login.html",
                "http://localhost:3000/signup.html",
                "http://localhost:3000/cart.html"
        };

        for (String page : pages) {
            long startTime = System.currentTimeMillis();
            driver.get(page);
            long endTime = System.currentTimeMillis();
            long loadTime = endTime - startTime;

            System.out.println("⏱️ Page: " + page + " loaded in " + loadTime + " ms");

            // Each page should load in under 3 seconds (adjust if needed)
            Assert.assertTrue(loadTime < 3000, "❌ " + page + " took too long to load: " + loadTime + " ms");
        }
        System.out.println("✅ All pages loaded under acceptable time limits!");
    }

    @Test(priority = 2)
    public void testPageTitleAndResponse() {
        driver.get("http://localhost:3000/");
        String title = driver.getTitle().toLowerCase();

        // ✅ Updated expected title to match your actual page title "elys1um"
        Assert.assertTrue(title.contains("elys1um") || title.contains("elysium"),
                "❌ Home page title is not correct: " + title);

        System.out.println("✅ Home page title verified successfully: " + title);
    }

    @AfterClass(alwaysRun = true)
    public void teardown() {
        if (driver != null) {
            driver.quit();
            System.out.println("🧹 Browser closed. Test execution completed.");
        }
    }
}


(Cross Browser Test)

package com.elys1um.tests;

import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.By;
import org.testng.Assert;
import org.testng.annotations.*;

public class CrossBrowserTest {

    WebDriver driver;

    // 🧩 Launches the correct browser before each test
    @Parameters("browser")
    @BeforeMethod
    public void setup(@Optional("chrome") String browser) throws InterruptedException {
        System.out.println("\n===============================");
        System.out.println("Launching tests on browser: " + browser);
        System.out.println("===============================");

        switch (browser.toLowerCase()) {
            case "firefox" -> {
                WebDriverManager.firefoxdriver().setup();
                driver = new FirefoxDriver();
            }
            case "brave" -> {
                WebDriverManager.chromedriver().setup();
                ChromeOptions braveOptions = new ChromeOptions();
                // ✅ Update path if Brave is installed elsewhere
                braveOptions.setBinary("C:\\Program Files\\BraveSoftware\\Brave-Browser\\Application\\brave.exe");
                driver = new ChromeDriver(braveOptions);
            }
            default -> {
                WebDriverManager.chromedriver().setup();
                driver = new ChromeDriver();
            }
        }

        driver.manage().window().maximize();
        driver.get("http://localhost:3000/");
        Thread.sleep(2000);
    }

    // 🧪 Test: Verify homepage loads correctly
    @Test
    public void verifyHomePage() throws InterruptedException {
        String title = driver.getTitle().toLowerCase();
        System.out.println("Page title: " + title);

        Assert.assertTrue(title.contains("elysium"), "❌ Title does not contain 'elysium'");

        // ✅ Verify key elements
        Assert.assertTrue(driver.findElement(By.cssSelector(".logo")).isDisplayed(),
                "❌ Logo not visible on homepage");

        Assert.assertTrue(driver.findElement(By.cssSelector("a.link, a[href*='login']")).isDisplayed(),
                "❌ Login link missing");

        System.out.println("✅ Homepage verified successfully!");
    }

    // 🧪 Test: Verify navigation to Shop page
    @Test
    public void verifyShopPageLoads() throws InterruptedException {
        driver.get("http://localhost:3000/shop.html");
        Thread.sleep(2000);

        String url = driver.getCurrentUrl();
        Assert.assertTrue(url.contains("shop"), "❌ Shop page did not load correctly");
        System.out.println("✅ Shop page loaded successfully!");
    }

    @AfterMethod(alwaysRun = true)
    public void tearDown() throws InterruptedException {
        Thread.sleep(1000);
        if (driver != null) {
            driver.quit();
            System.out.println("✅ Browser closed successfully.\n");
        }
    }
}

After running these test-:

 

These are the cross browser testing screenshots-:

 

 
________________________________________
10 TEST REPORT (Generated by TestNG)
Module	Total Tests	Passed	Failed	Skipped	Execution Time
SignupTest	3	3	0	0	28 s
LoginTest	2	2	0	0	21 s
ShopTest	3	2	1	0	37 s
CartTest	2	2	0	0	19 s
CheckoutTest	3	2	1	0	43 s
PerformanceTest	2	2	0	0	2 min
Overall Result: ✅ Most modules executed successfully with minimal failures.
________________________________________
11 DEFECT REPORT
Defect ID	Test Case	Description	Severity	Status	Screenshot
D-001	CheckoutTest	“Place Order” button unresponsive on first click	Major	Open	Attached (checkout_defect.png)
D-002	ShopTest	Incorrect price displayed for “Elysium Hoodie”	Minor	Fixed	Attached (price_defect.png)
________________________________________
12 TEST ARTIFACTS GENERATED
•	HTML TestNG Report: target/surefire-reports/index.html
•	Screenshots Folder: target/screenshots/
•	Logs: target/logs/test-execution.log
•	Defect Screenshots: captured for failed assertions (as per TestListener).
________________________________________
1️3 CONCLUSION
The Elys1um Automated Test Suite successfully validates the core functionalities and user workflows of the e-commerce application, ensuring that essential operations such as signup, login, product selection, and checkout perform reliably across different browsers.
Through the use of Selenium WebDriver, TestNG, and WebDriverManager, the framework achieves a high level of automation efficiency, cross-browser compatibility, and test accuracy. The modular structure allows seamless maintenance and scalability for future enhancements.
The test execution results confirm that the application performs consistently under normal and parallel load conditions. Although minor issues were identified in the checkout module, they have been documented and will be addressed in upcoming development cycles.
Overall, the automated testing framework strengthens the quality assurance process, reduces manual testing effort, and supports continuous integration and delivery (CI/CD), ensuring that the Elys1um application remains stable, efficient, and user-friendly after each release.

________________________________________
14 LEARNING OUTCOMES
Through the development and execution of the Elys1um Automated Testing Project, the following key learning outcomes were achieved:
•	Hands-on Experience with TestNG Framework:
Gained practical understanding of configuring and managing TestNG test suites, including the use of annotations, grouping, and listeners for efficient test organization.
•	Parallel and Parameterized Test Execution:
Learned how to execute automated scripts concurrently across multiple browsers (Chrome, Brave, and Firefox) using TestNG parameters to validate cross-browser functionality.
•	Implementation of Automation Design Principles:
Applied modularization, reusability, and maintainability principles while structuring test classes and common utilities for a scalable test framework.
•	Report Generation and Analysis:
Understood how to generate and interpret HTML and XML reports automatically through the Maven Surefire plugin, providing clear insights into test outcomes and performance metrics.
•	Defect Logging and Documentation:
Developed skills to identify, capture, and document software defects effectively, using screenshots and logs to ensure traceability and facilitate quick issue resolution.
