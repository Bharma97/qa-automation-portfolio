# Web UI Automation — Selenium, Java & TestNG

<sub>Status: Starter project / implementation in progress — update this status after verifying the repository.</sub>

## Objective

Build a maintainable browser automation framework that demonstrates how to organise and execute functional UI tests using Selenium WebDriver, Java, TestNG, and Maven.

## Application under test

For a public demonstration, use [SauceDemo](https://www.saucedemo.com/). Use only its public demo accounts and follow the site's permitted usage. Do not use real customer accounts or sensitive data.

## Planned technology stack

- Java 11 or later
- Selenium WebDriver 4
- TestNG
- Maven
- Page Object Model (POM)
- Selenium Manager for browser driver management
- Git and GitHub

Optional enhancements after the starter suite is stable:
- TestNG listeners
- Screenshot capture on failure
- Log4j or another logging solution
- Extent Reports or Allure
- JSON or CSV test data
- GitHub Actions CI

## Framework design

- **Base test:** Common browser setup and teardown.
- **Driver factory:** Centralised WebDriver creation.
- **Page objects:** Locators and page-level actions.
- **Test classes:** Business-readable test scenarios and assertions.
- **Utilities:** Configuration, waits, screenshots, and test data helpers.
- **Resources:** Environment configuration and non-sensitive test data.

## Initial test scenarios

| ID | Scenario | Expected result |
|---|---|---|
| WEB-001 | Login with valid demo credentials | User reaches the inventory page |
| WEB-002 | Login with invalid credentials | A helpful error is displayed |
| WEB-003 | Submit login with blank fields | Required-field validation is displayed |
| WEB-004 | Open inventory after successful login | Product inventory is visible |
| WEB-005 | Add a product to the cart | Cart count is updated |
| WEB-006 | Remove a product from the cart | Cart count is updated or cleared |
| WEB-007 | Open the shopping cart | Selected product is displayed |
| WEB-008 | Sort products by name | Product order follows selected sort option |

## How to run

Update these instructions to match the actual framework implementation.

```bash
git clone https://github.com/Bharma97/selenium-java-testng-framework.git
cd selenium-java-testng-framework
mvn clean test
```

Prerequisites: a supported JDK, Maven, and a supported browser. Confirm the actual versions in `pom.xml` and the project README.

## Evidence to add

- Framework architecture diagram
- A screenshot of a successful test execution
- TestNG or reporting output
- Example failure screenshot with sensitive information excluded
- Link to the source repository

## Completion checklist

- [ ] Framework compiles from a clean checkout
- [ ] Test suite runs locally
- [ ] Positive and negative login scenarios pass
- [ ] Assertions verify application behaviour
- [ ] Test data and configuration are externalised where appropriate
- [ ] README includes verified setup and run instructions
- [ ] CI workflow runs successfully
- [ ] Evidence is captured from a real execution

**Repository:** [Add verified repository URL]

**Important:** Do not describe planned capabilities as implemented. Update this page as each feature is completed and tested.
