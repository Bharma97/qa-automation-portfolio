# Playwright Test Automation Framework — TypeScript

**Project Status:** Planned / Implementation in Progress

## 1. Overview

A scalable and maintainable test automation framework built using Playwright and TypeScript.

The project demonstrates modern automation engineering practices for web UI and API testing, with a focus on reusable components, cross-browser compatibility, reliable test execution, and CI/CD integration.

The framework is designed to support maintainable automation, faster feedback, and effective debugging through Playwright's built-in reporting capabilities.

## 2. Application Under Test

**Practice Application:** [SauceDemo](https://www.saucedemo.com/)

SauceDemo will be used to demonstrate end-to-end e-commerce workflows, including:

- User authentication
- Product listing and validation
- Shopping cart operations
- Checkout workflows
- Logout functionality

Additional API automation will use suitable public practice APIs.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Programming language |
| Playwright | Browser automation |
| Playwright Test | Test execution and assertions |
| Node.js | Runtime environment |
| npm | Package management |
| Chromium | Browser testing |
| Firefox | Browser testing |
| WebKit | Browser testing |
| Page Object Model | Framework design pattern |
| JSON | Test data management |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD integration |
| Playwright HTML Report | Test reporting |
| Trace Viewer | Debugging and failure analysis |

## 4. Framework Architecture

The framework follows a modular architecture to separate test implementation, page interactions, reusable fixtures, test data, configuration, and reporting.

### Core Components

**Test Layer**
- UI automation tests
- API automation tests
- Functional and regression coverage
- Cross-browser execution

**Page Object Layer**
- Reusable page classes
- Centralised locator management
- Page-specific interaction methods
- Separation of test logic from UI implementation

**Fixture Layer**
- Shared test setup
- Browser and context management
- Authentication setup
- Reusable page objects
- Test data initialisation and cleanup

**Utility Layer**
- Common helper functions
- API utilities
- Test data management
- Environment configuration

**Reporting Layer**
- HTML execution reports
- Screenshots
- Trace Viewer
- Video recordings when configured

## 5. Proposed Project Structure

```text
playwright-typescript-automation/
│
├── tests/
│   ├── ui/
│   │   ├── login.spec.ts
│   │   ├── inventory.spec.ts
│   │   ├── cart.spec.ts
│   │   └── checkout.spec.ts
│   │
│   ├── api/
│   │   ├── get-api.spec.ts
│   │   ├── post-api.spec.ts
│   │   └── negative-api.spec.ts
│   │
│   └── regression/
│       └── e2e-workflow.spec.ts
│
├── pages/
│   ├── LoginPage.ts
│   ├── InventoryPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── test-data/
│   ├── login-data.json
│   └── product-data.json
│
├── utils/
│   ├── config.ts
│   └── test-data-manager.ts
│
├── api/
│   └── api-client.ts
│
├── config/
│   └── environments.ts
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── playwright.config.ts
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

## 6. Web UI Automation

The framework will demonstrate the following browser automation capabilities:

- Functional and end-to-end testing
- Login and authentication validation
- Product and shopping cart workflows
- Form and input validation
- Cross-browser testing
- Navigation and page interaction validation
- Regression test execution

### Locator Strategies

Use Playwright's recommended locator strategies:

- `getByRole()`
- `getByText()`
- `getByLabel()`
- `getByPlaceholder()`
- `getByTestId()`
- CSS selectors where appropriate
- XPath only when justified

Prioritise accessible, user-facing locators to improve test reliability and maintainability.

### Synchronisation

- Playwright auto-waiting
- Web-first assertions
- Locator-based waiting
- Navigation handling
- Network response waiting
- Avoidance of unnecessary fixed delays

## 7. API Automation

Use Playwright's `APIRequestContext` to implement API testing alongside UI automation.

**API testing capabilities:**

- GET, POST, PUT, PATCH and DELETE requests
- Status code validation
- Request and response header validation
- JSON response validation
- Authentication testing
- Negative API testing
- Response time measurements
- Request and response data validation

API tests will be organised separately from UI tests while sharing common configuration and reporting.

## 8. Advanced Framework Capabilities

### 8.1 Page Object Model

Separate page interactions from test scenarios using reusable page classes and centralised locator management.

### 8.2 Custom Fixtures

Implement reusable fixtures for browser setup, authentication, page objects, test data, and test cleanup.

### 8.3 Data-Driven Testing

Use external JSON test data