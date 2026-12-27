# Web UI Automation Framework — Selenium, Java, Cucumber BDD & TestNG

**Project Status:** Starter Project / Implementation in Progress

## 1. Overview

A scalable, maintainable and reusable web UI automation framework built using Selenium WebDriver, Java, Cucumber BDD, Gherkin, TestNG and Maven.

The framework follows a Hybrid BDD architecture combining Behaviour-Driven Development (BDD), Page Object Model (POM), reusable components, data-driven testing and structured test execution.

The objective is to demonstrate modern automation engineering practices through business-readable test scenarios, reusable automation components, reliable browser interactions and meaningful execution reports.

## 2. Application Under Test

**Practice Application:** [SauceDemo](https://www.saucedemo.com/)

SauceDemo is used as the demonstration application for automating common e-commerce workflows.

Testing coverage includes:

- User authentication
- Product listing and validation
- Shopping cart operations
- Product sorting
- Checkout workflows
- End-to-end user journeys

Use only the application's public demo accounts and avoid real customer information or sensitive data.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Java 11 or later | Programming language |
| Selenium WebDriver 4 | Browser automation |
| Cucumber BDD | Behaviour-Driven Development |
| Gherkin | Business-readable test scenarios |
| TestNG | Test execution and assertions |
| Maven | Build and dependency management |
| Page Object Model | Framework design pattern |
| Selenium Manager | Browser driver management |
| JSON / Properties | Test data and configuration |
| Git & GitHub | Version control |
| Cucumber Hooks | Scenario setup and teardown |
| TestNG Listeners | Test execution event handling |
| Log4j | Logging |
| Cucumber HTML Reports | BDD reporting |
| Extent Reports / Allure | Enhanced reporting |
| GitHub Actions | CI/CD integration |

## 4. Framework Architecture

The framework follows a modular Hybrid BDD architecture that separates business scenarios, step definitions, page interactions, browser management, configuration and reporting.

### Core Components

**BDD Feature Layer**
- Gherkin feature files
- Given, When and Then scenarios
- Scenario Outline and Examples
- Business-readable test specifications

**Step Definition Layer**
- Java step definition classes
- Mapping Gherkin steps to automation methods
- Reusable step implementations
- Integration with page objects

**Page Object Layer**
- Page-specific locators
- Reusable page interaction methods
- Centralised element management
- Separation of UI logic from business scenarios

**Driver Factory**
- Centralised WebDriver creation
- Browser configuration
- Driver instance management
- Browser lifecycle handling

**Hooks Layer**
- Cucumber Before and After hooks
- Scenario initialisation
- Browser setup and teardown
- Screenshot capture on failure

**Utility Layer**
- Explicit wait utilities
- Configuration management
- Screenshot utilities
- Common helper methods
- Test data management

**Runner Layer**
- TestNG-based Cucumber runner
- Feature and tag selection
- Execution configuration
- Parallel execution configuration

**Reporting Layer**
- Cucumber HTML reports
- JSON execution reports
- TestNG reports
- Screenshots and failure evidence
- Optional Extent Reports or Allure integration

## 5. Proposed Project Structure

```text
selenium-java-cucumber-testng-framework/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── factory/
│   │       │   └── DriverFactory.java
│   │       ├── pages/
│   │       │   ├── LoginPage.java
│   │       │   ├── InventoryPage.java
│   │       │   ├── CartPage.java
│   │       │   └── CheckoutPage.java
│   │       └── utils/
│   │           ├── ConfigReader.java
│   │           ├── WaitUtils.java
│   │           ├── ScreenshotUtils.java
│   │           └── TestDataReader.java
│   │
│   └── test/
│       ├── java/
│       │   ├── runners/
│       │   │   └── TestRunner.java
│       │   │
│       │   ├── stepdefinitions/
│       │   │   ├── LoginSteps.java
│       │   │   ├── InventorySteps.java
│       │   │   └── CartSteps.java
│       │   │
│       │   ├── hooks/
│       │   │   └── Hooks.java
│       │   │
│       │   └── listeners/
│       │       └── TestListener.java
│       │
│       └── resources/
│           ├── features/
│           │   ├── login.feature
│           │   ├── inventory.feature
│           │   └── cart.feature
│           │
│           ├── config.properties
│           └── testdata/
│               └── login-data.json
│
├── reports/
├── screenshots/
├── pom.xml
├── .gitignore
└── README.md
```

The structure represents the proposed architecture. Update it to match the actual repository implementation.

## 6. BDD Implementation Using Cucumber and Gherkin

Cucumber enables business-readable scenarios using Gherkin syntax.

### Example Feature File

**login.feature**

```gherkin
Feature: User Login

  Background:
    Given the user is on the SauceDemo login page

  Scenario: Login with valid credentials
    When the user enters valid credentials
    And clicks the login button
    Then the inventory page should be displayed

  Scenario: Login with invalid credentials
    When the user enters invalid credentials
    And clicks the login button
    Then an appropriate error message should be displayed

  Scenario: Login with blank credentials
    When the user submits the login form without credentials
    Then the required field validation should be displayed
```

### BDD Concepts

- Feature files
- Scenarios
- Scenario Outline
- Examples table
- Given, When and Then
- Background
- Tags
- Data Tables
- Cucumber Hooks
- Reusable step definitions

## 7. Web UI Automation Capabilities

### 7.1 Functional Testing

- Application launch and navigation
- Login with valid credentials
- Login with invalid credentials
- Mandatory field validation
- Product inventory verification
- Product sorting
- Add and remove products from cart
- Shopping cart validation
- Checkout workflow
- Logout functionality

### 7.2 Selenium WebDriver

Demonstrate Selenium WebDriver capabilities, including:

- Browser initialisation and configuration
- Element identification and interaction
- Browser navigation
- Dropdown handling
- Alerts and pop-ups
- Window and tab handling
- Explicit waits
- Web element validation
- Browser lifecycle management

### 7.3 Cucumber BDD and Gherkin

- Business-readable feature files
- Reusable step definitions
- Scenario Outline and Examples
- Data Tables
- Tags for selective execution
- Hooks for setup and teardown
- Integration with TestNG runner

### 7.4 TestNG Integration

Use TestNG as the execution framework for Cucumber scenarios.

- TestNG-based Cucumber runner
- Test execution configuration
- Suite execution
- Parallel execution where configured
- Integration with reporting and listeners

### 7.5 Page Object Model

Implement reusable page classes to separate page interactions from business scenarios.

Benefits include:

- Improved code reusability
- Centralised locator management
- Reduced code duplication
- Easier maintenance
- Better test readability

## 8. Initial Test Coverage

| ID | Scenario | Expected Result |
|---|---|---|
| WEB-001 | Login with valid credentials | User reaches inventory page |
| WEB-002 | Login with invalid credentials | Error message is displayed |
| WEB-003 | Login with blank fields | Validation is displayed |
| WEB-004 | Verify product inventory | Products are displayed |
| WEB-005 | Add product to cart | Cart count is updated |
| WEB-006 | Remove product from cart | Product is removed |
| WEB-007 | Open shopping cart | Selected product is displayed |
| WEB-008 | Sort products by name | Products follow selected sort order |
| WEB-009 | Complete checkout workflow | Order confirmation is displayed |
| WEB-010 | Logout from application | User returns to login page |

Additional scenarios will be introduced as the framework develops.

## 9. Configuration and Test Data Management

Centralise browser and environment settings to avoid hardcoding values across test classes.

Configuration areas include:

- Application base URL
- Browser selection
- Browser execution mode
- Explicit wait settings
- Environment-specific properties
- External test data
- Cucumber tag configuration

Use JSON, properties files and Scenario Outline where appropriate for data-driven execution.

## 10. Reporting and Logging

Integrate reporting and logging capabilities to improve execution visibility and debugging.

Planned capabilities:

- Cucumber HTML reports
- Cucumber JSON reports
- TestNG execution reports
- TestNG listeners
- Screenshot capture on failure
- Log4j logging
- Extent Reports or Allure integration
- Failure details and stack traces
- Scenario execution status and duration

## 11. Execution Commands

### Clone Repository

```bash
git clone https://github.com/Bharma97/selenium-java-cucumber-testng-framework.git
cd selenium-java-cucumber-testng-framework
```

### Execute the Framework

```bash
mvn clean test
```

### Execute Specific Cucumber Tags

```bash
mvn clean test -Dcucumber.filter.tags="@smoke"
```

### Execute Regression Tests

```bash
mvn clean test -Dcucumber.filter.tags="@regression"
```

**Prerequisites:**

- Supported JDK
- Apache Maven
- Supported browser
- Internet access for initial dependency resolution

The exact commands and versions should be verified against the implemented Maven configuration and runner.

## 12. CI/CD Integration

Integrate automated execution through GitHub Actions.

**Proposed workflow:**

1. Checkout the source repository.
2. Configure the required JDK.
3. Set up Maven dependencies.
4. Execute Cucumber scenarios through TestNG.
5. Generate Cucumber and TestNG reports.
6. Upload reports and failure screenshots.
7. Publish execution status.

Use GitHub Secrets for credentials and avoid exposing sensitive test data in execution logs.

## 13. Framework Design Principles

- Follow Hybrid BDD and Page Object Model principles.
- Maintain reusable step definitions.
- Keep feature files business-readable.
- Avoid duplicate Gherkin steps.
- Maintain modular framework components.
- Avoid hardcoded configuration values.
- Use explicit waits instead of unnecessary fixed delays.
- Keep test scenarios independent.
- Implement meaningful assertions.
- Capture useful failure evidence.
- Maintain readable and maintainable code.
- Avoid flaky and unreliable test execution.

## 14. Project Deliverables

- Framework architecture documentation
- Selenium WebDriver implementation
- Cucumber BDD feature files
- Reusable step definition classes
- Page Object Model implementation
- Centralised WebDriver management
- Cucumber and TestNG runner integration
- Test data management
- Cucumber execution reports
- Failure screenshots
- CI/CD workflow
- Source repository documentation

## 15. Implementation Checklist

- [ ] Maven project configured
- [ ] Selenium and Cucumber dependencies added
- [ ] TestNG integration configured
- [ ] WebDriver factory implemented
- [ ] Page Object Model implemented
- [ ] Cucumber runner implemented
- [ ] Feature files created
- [ ] Step definitions implemented
- [ ] Cucumber hooks configured
- [ ] Login automation implemented
- [ ] Inventory automation implemented
- [ ] Shopping cart automation implemented
- [ ] Scenario Outline and data-driven execution demonstrated
- [ ] Cucumber tags configured
- [ ] Positive and negative scenarios verified
- [ ] Screenshot capture implemented
- [ ] Reporting and logging integrated
- [ ] GitHub Actions configured
- [ ] Framework verified from a clean checkout
- [ ] Execution evidence published

## 16. Repository

**GitHub:** [Add verified repository URL]

---