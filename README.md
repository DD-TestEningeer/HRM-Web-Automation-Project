# HRM-Web-Automation-Project

# Login Automation — Step-by-Step Guide (QA Beginners)

A short and simple guide to automate **login/logout** for OrangeHRM using **Selenium + TestNG** with test data stored in **Excel**, screenshots for every attempt, and an **ExtentReport**.

---

## 1. What you'll build (overview)

* Data-driven tests for login (5 datasets: valid + invalid).
* Read test data from an Excel file.
* Run login attempts, assert results, take screenshots for each attempt.
* Generate an Extent HTML report with screenshots.

---

## 2. Prerequisites

* Java (JDK 8+)
* Maven
* IDE (IntelliJ IDEA or Eclipse)
* Google Chrome browser
* Internet connection (for WebDriverManager to download drivers)
* Basic knowledge of Java and TestNG

Recommended Maven dependencies:

* `selenium-java`
* `testng`
* `poi-ooxml` (Apache POI for Excel)
* `webdrivermanager`
* `extentreports`
* `commons-io` (optional, for file utils)

---

## 3. Project structure (simple)

```
automation-login/
├─ pom.xml
├─ src/test/java/com/example/utils/ExcelUtils.java
├─ src/test/java/com/example/utils/ScreenshotUtils.java
├─ src/test/java/com/example/tests/BaseTest.java
├─ src/test/java/com/example/tests/LoginTest.java
├─ src/test/resources/LoginData.xlsx
├─ testng.xml
└─ reports/
   └─ screenshots/
```

---

## 4. Excel test data (example)

Save as `src/test/resources/LoginData.xlsx`, sheet `Sheet1`.

|  username | password  | expectedResult |
| --------: | --------- | -------------- |
|     Admin | admin123  | valid          |
|     admin | wrongpass | invalid        |
|     Admin | wrongpass | invalid        |
| wronguser | admin123  | invalid        |
|  admin123 | admin123  | invalid        |

Header names: `username`, `password`, `expectedResult`.

---

## 5. Step-by-step implementation (simple explanations)

### 5.1 Create a Maven project

* Add the dependencies listed in **Prerequisites** to `pom.xml`.
* Create the folders shown in **Project structure**.

### 5.2 Excel utility (`ExcelUtils`)

* Create a helper class that:

  * Opens the `.xlsx` file.
  * Reads header row to get column names.
  * Returns a `List<Map<String, String>>` — each map is one row `{ "username": "...", "password": "...", "expectedResult": "..." }`.

### 5.3 Screenshot utility (`ScreenshotUtils`)

* Method `takeScreenshot(WebDriver driver, String prefix)`:

  * Uses `TakesScreenshot` to save a PNG in `reports/screenshots/`.
  * Return the saved file path (so you can attach it to Extent).

### 5.4 Base test (`BaseTest`)

* Setup WebDriver with WebDriverManager in `@BeforeMethod`.
* Maximize window and set a reasonable implicit wait.
* Setup ExtentReports in `@BeforeSuite` (create `ExtentSparkReporter` and attach to Extent).
* Quit driver in `@AfterMethod` and `extent.flush()` in `@AfterSuite`.

### 5.5 Login test (`LoginTest`)

Flow for each Excel row:

1. Open base URL: `https://opensource-demo.orangehrmlive.com/`
2. Enter `username` and `password` from the row.
3. Click **Login**.
4. Capture a screenshot (save and add to Extent).
5. If `expectedResult == "valid"`:

   * Assert presence of Dashboard (e.g., check page contains "Dashboard" or a dashboard element).
   * Perform logout to return to login page.
   * Mark test as **pass** in Extent.
6. If `expectedResult == "invalid"`:

   * Assert that login failed (error message or still on login page).
   * Mark test as **pass** in Extent (because failure was expected).
7. On assertion error or exception:

   * Capture another screenshot.
   * Log failure in Extent and rethrow so TestNG marks it failed.
8. After each iteration clear cookies (or restart driver) so next row runs clean.

---

## 6. testng.xml (run all tests)

Simple `testng.xml`:

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="LoginSuite">
  <test name="LoginTests">
    <classes>
      <class name="com.example.tests.LoginTest"/>
    </classes>
  </test>
</suite>
```

---

## 7. How to run

* From IDE: run TestNG suite or `LoginTest` class.
* From command line:

  ```bash
  mvn test
  ```
* After run, open `reports/ExtentReport.html` in browser.
* Screenshots will be in `reports/screenshots/`.

---

## 8. Quick troubleshooting

* Tests fail to find elements → page structure changed. Use browser DevTools to inspect and update locators.
* ChromeDriver mismatch → ensure WebDriverManager is used or update Chrome to latest or pin driver version.
* Excel read errors → confirm file path and sheet name; ensure headers exactly match expected names.
* Extent report shows no images → verify screenshot file paths are correct and images were created.

---

## 9. Simple best-practices (for beginners)

* Use explicit waits (`WebDriverWait`) instead of `Thread.sleep`.
* Keep locators in one place (Page Object Model) for easier maintenance.
* Use meaningful assertion messages for faster debugging.
* Keep tests independent — one dataset failure should not break others.
* Add logs (console or logger) to help debugging.

---

## 10. Quick checklist before demo/run

* [ ] `LoginData.xlsx` present under `src/test/resources`
* [ ] `pom.xml` contains required dependencies
* [ ] Chrome installed on machine
* [ ] IDE/Maven build successful
* [ ] `reports/` folder created automatically after first run

---


