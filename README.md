🚀 Selenium Test Automation Framework – SauceDemo

This repository contains an automated testing framework built using Selenium WebDriver, TestNG, and Java, following the Page Object Model (POM) design pattern.
The framework demonstrates login automation, product add-to-cart actions, and logout workflow on the SauceDemo application.


🧩 Technologies Used

Java

Selenium WebDriver

TestNG

Page Object Model (POM)

ThreadLocal WebDriver (for thread-safe parallel execution)

Maven (for dependencies & build)

⚙️ Framework Features
✔ Thread-safe WebDriver using ThreadLocal

Ensures each test gets its isolated browser instance.

✔ Multi-Browser Support

Easily run tests on:

Chrome

Firefox

Edge


✔ Page Object Model (POM)

All locators and reusable functions are stored inside dedicated Page classes.

✔ TestNG Annotations

@BeforeSuite initializes browser

@AfterSuite closes browser

@Test contains actual test cases

📝 Test Flow Covered

TestLogin.java performs the following actions:

Opens SauceDemo login page

Enters valid username & password

Clicks Login

Adds a product to cart

Continues shopping

Opens menu

Logs out



