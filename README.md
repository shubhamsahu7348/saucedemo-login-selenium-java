# Sauce Demo Login Automation (Java + Selenium)

This project automates the three login checks required by Task 6 of the Shramii QA assignment.

## Test cases

| Test ID | Login details | Expected result |
|---|---|---|
| TC-01 | `standard_user` / `secret_sauce` | Login succeeds and the Products page is shown |
| TC-02 | `locked_out_user` / `secret_sauce` | Login is blocked and the locked-out error is shown |
| TC-03 | `standard_user` / `wrong_password` | Login is blocked and the invalid-credentials error is shown |

Practice website: https://www.saucedemo.com/

## Software needed

- JDK 17
- Eclipse IDE for Java Developers
- Internet connection
- Google Chrome

## Open the project in Eclipse

1. Download and extract this project ZIP.
2. Open Eclipse.
3. Select **File > Import**.
4. Select **Maven > Existing Maven Projects**, then click **Next**.
5. Browse to the extracted `SauceDemoSelenium` folder.
6. Confirm that `pom.xml` is selected and click **Finish**.
7. Wait while Eclipse downloads the Selenium and JUnit dependencies. This may take a few minutes.

## Run the tests in Eclipse

1. In Package Explorer, expand the project.
2. Open `src/test/java > com.shramii.automation > LoginTests.java`.
3. Right-click `LoginTests.java`.
4. Select **Run As > JUnit Test**.
5. Check the JUnit and Console views for the result.

You can also run all tests through Maven:
- Right-click the project.
- Select **Run As > Maven test**.

Expected result: 3 tests, 0 failures, 0 errors, and Maven reports **BUILD SUCCESS**.

## Browser driver

The tests use Selenium Manager through Selenium 4.55.0. A separate ChromeDriver download or manually configured driver path should not be needed. Chrome must be installed, and the computer needs internet access the first time Selenium Manager obtains the matching driver.

## Notes

- Each test opens a fresh browser session and closes it after the test.
- Explicit waits are used before checking the page or error message.
- These are normal login-flow checks only. No load testing, security scanning, or attacks are performed.
- Run the tests on your own computer before saying they passed. The expected error text is asserted exactly, so if the practice site changes its wording, inspect the current message before changing the test.
