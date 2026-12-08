# Swag Labs — Selenium WebDriver Automation Testing

Automated UI test suite for the **Swag Labs (SauceDemo)** demo e-commerce site, built with Selenium WebDriver and TestNG in Java. This is a training/practice automation project that demonstrates Page Object Model design, data-driven testing, and multi-framework integration against a public demo application.

## Project Overview

The suite covers the core shopping journeys of the Swag Labs demo store:

- Login (valid, invalid, and empty-credential scenarios)
- Product inventory, sorting, and price filtering
- Add/remove products, cart verification, and cart price checks
- Checkout information, overview, and order completion
- Burger menu navigation and cancellation flows

## Business Context

E-commerce checkout validation: authentication, catalog integrity, cart arithmetic, and checkout completion — the same flow families validated professionally in production e-commerce testing (catalog, cart, checkout, orders).

## Testing Approach

- **Page Object Model:** page classes under `src/test/java/pages`, test classes under `src/test/java/page/testcase`, with a shared `Base_test`.
- **Data-driven testing:** login scenarios are driven from an Excel data source (`users.xlsx`) read through `Utalities/ExcelUtils` (Apache POI) and TestNG `@DataProvider`.
- **Suite organization:** `testng.xml` (suite `All_TESTS`, 11 test classes) for full or selective runs.
- **Assertions:** TestNG assertions on URLs, page elements, cart contents, and prices.
- **BDD layer:** Cucumber (7.15.0) with JUnit is included in the build, with a feature file under `src/`.

## Tools and Technologies

| Tool | Version | Use |
|---|---|---|
| Java | 23 | Language |
| Selenium WebDriver | 4.28.1 | Browser automation |
| TestNG | 7.11.0 | Test framework & suites |
| Cucumber | 7.15.0 | BDD layer |
| JUnit Jupiter | 5.10.2 | Additional test support |
| Apache POI | 5.4.1 | Excel test data |
| Maven | — | Build & dependencies |
| Jenkins | — | CI pipeline definition (`Jenkinsfile`) |

## Repository Structure

```
├── src/test/java/pages/          Page Objects (login, products, cart, checkout…)
├── src/test/java/page/testcase/  Test classes (login, filters, cart, checkout…)
├── src/test/java/Utalities/      ExcelUtils data reader
├── src/test/java/runner/         Test runners
├── testng.xml                    TestNG suite (All_TESTS)
├── users.xlsx                    Test data (demo accounts data for the public demo site)
├── pom.xml                       Maven build
├── Jenkinsfile                   CI pipeline (Maven build + TestNG run)
└── docs (root files)             Training artifacts: test plan, database-testing tasks,
                                  API exercises, JMeter recording, emailable test report
```

## Execution Instructions

Prerequisites: JDK 23, Maven, Chrome browser.

```bash
mvn clean test
```

Or run `testng.xml` directly from your IDE for suite-based execution. Test data is read from `users.xlsx` in the repository root (relative path).

## Results

The repository includes a sample TestNG emailable report (`emailable-report.html`) and a `testcases report/` folder from previous training runs.

## Known Limitations

- Some tests still use `Thread.sleep` for synchronization; migration to explicit waits (`WebDriverWait`) is in progress.
- File and class naming reflects the project's training origins; a naming-consistency pass is planned as part of the consolidation into a unified `qa-automation-framework`.
- Targets the public SauceDemo training site only; no production systems or real user data are involved.

## Skills Demonstrated

Selenium WebDriver · TestNG (suites, DataProvider, assertions) · Page Object Model · Data-driven testing (Apache POI) · Cucumber/BDD basics · Maven · Jenkins pipeline definition · E-commerce flow testing

## Data Confidentiality Statement

This project tests a public demo application using its published demo accounts and synthetic data. It contains no client data, production credentials, or proprietary material.
