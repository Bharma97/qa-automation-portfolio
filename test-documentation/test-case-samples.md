# Test Case Samples & Test Design

This document demonstrates practical test case design across Web, API and Mobile application testing.

The examples focus on realistic business workflows, detailed execution steps, expected results and validation points.

> **Note:** These are illustrative test cases. They are not claims of actual test execution. Update expected results according to the application requirements and record execution evidence only after testing.

## 1. Web Application Testing — SauceDemo

**Application:** [SauceDemo](https://www.saucedemo.com/)

### TC-WEB-001: Verify login with valid credentials

| Field | Details |
|---|---|
| Test Case ID | TC-WEB-001 |
| Module | User Authentication |
| Test Scenario | Verify that a registered demo user can log in successfully |
| Priority | High |
| Test Type | Functional / Positive |
| Preconditions | Application is accessible and the user is on the login page |
| Test Data | Valid public SauceDemo demo credentials |

**Test Steps:**

1. Launch the SauceDemo application.
2. Verify that the username and password fields are displayed.
3. Enter valid demo credentials.
4. Click the Login button.
5. Verify that the user is redirected to the inventory page.
6. Verify that the product inventory is displayed.
7. Verify that the shopping cart icon is visible.

**Expected Results:**

- User should be authenticated successfully.
- User should be redirected to the inventory page.
- Product listing should be displayed.
- No login error message should appear.
- Shopping cart navigation should be available.

**Validation Points:**

- Correct page URL and page title.
- Product inventory visibility.
- Successful navigation after authentication.
- No unexpected error messages.

### TC-WEB-002: Verify end-to-end product purchase workflow

| Field | Details |
|---|---|
| Test Case ID | TC-WEB-002 |
| Module | Shopping Cart / Checkout |
| Test Scenario | Verify that a user can select a product and complete the checkout workflow |
| Priority | High |
| Test Type | Functional / End-to-End |
| Preconditions | User is logged in and inventory page is displayed |
| Test Data | Available demo product and valid checkout information |

**Test Steps:**

1. Identify an available product from the inventory.
2. Note the product name and displayed price.
3. Click Add to Cart.
4. Verify that the cart indicator is updated.
5. Open the shopping cart.
6. Verify that the selected product and price are displayed correctly.
7. Proceed to checkout.
8. Enter the required customer information.
9. Continue to the order overview page.
10. Verify the selected product, item price and displayed total.
11. Complete the checkout.
12. Verify that the order confirmation message is displayed.

**Expected Results:**

- Selected product should be added to the cart.
- Cart should display the correct product and price.
- Checkout should accept valid information.
- Order overview should display the selected product and applicable totals.
- Checkout should complete successfully.
- Confirmation message should be displayed.

**Validation Points:**

- Product name and price consistency between inventory and cart.
- Cart item count.
- Checkout form validation.
- Price and total calculation.
- Final order confirmation.

---

## 2. API Testing

**Application:** Suitable public practice REST API.

### TC-API-001: Verify successful resource creation using POST

| Field | Details |
|---|---|
| Test Case ID | TC-API-001 |
| Module | Resource Management |
| Test Scenario | Verify that a valid POST request creates a resource successfully |
| Priority | High |
| Test Type | Functional / Positive |
| Preconditions | API endpoint is accessible and required authentication is available |
| HTTP Method | POST |
| Test Data | Valid request payload based on the API contract |

**Sample Request Payload:**

```json
{
  "name": "QA Automation Engineer",
  "job": "Software Tester"
}
```

**Test Steps:**

1. Open Postman or execute the API automation test.
2. Configure the resource creation endpoint.
3. Select the POST HTTP method.
4. Add the required request headers.
5. Configure the request body with valid JSON.
6. Send the API request.
7. Verify the HTTP response status.
8. Validate the response body.
9. Verify that the returned resource contains the expected submitted values.
10. Validate the response content type and relevant headers.

**Expected Results:**

- API should process the valid request successfully.
- Response status should match the API contract.
- Response body should contain the expected resource information.
- Required response headers should be present.
- Response structure should match the documented contract.

**Validation Points:**

- HTTP status code.
- Response body fields and values.
- Data type validation.
- Response headers.
- Response time against the agreed requirement.

**Note:** The payload is illustrative. Use an endpoint that supports resource creation and verify the actual contract before execution.

### TC-API-002: Verify unauthorised access to a protected API

| Field | Details |
|---|---|
| Test Case ID | TC-API-002 |
| Module | Authentication / Authorisation |
| Test Scenario | Verify that an unauthenticated request cannot access a protected resource |
| Priority | Critical |
| Test Type | Security / Negative |
| Preconditions | Protected API endpoint is accessible |
| Test Data | Missing or invalid authentication token |
| HTTP Method | GET |

**Test Steps:**

1. Open Postman or execute the API automation test.
2. Configure a protected API endpoint.
3. Select the GET HTTP method.
4. Remove the authentication token or provide an invalid token.
5. Add other mandatory request headers, if applicable.
6. Send the API request.
7. Verify the HTTP response status.
8. Validate the error response body.
9. Verify that protected resource information is not exposed.

**Expected Results:**

- API should reject unauthenticated or invalidly authenticated requests.
- Response should match the API's documented authentication behaviour.
- Protected resource information should not be returned.
- Error response should provide an appropriate message without exposing sensitive implementation details.

**Validation Points:**

- HTTP status code according to the API contract.
- Error response structure.
- No unauthorised data exposure.
- No sensitive information in the response.

---

## 3. Mobile Application Testing

**Platform:** Android / iOS

### TC-MOB-001: Verify application behaviour during network interruption

| Field | Details |
|---|---|
| Test Case ID | TC-MOB-001 |
| Module | Network Connectivity |
| Test Scenario | Verify application behaviour when network connectivity is interrupted during an operation |
| Priority | High |
| Test Type | Functional / Negative |
| Preconditions | Application is installed, launched and connected to a working network |
| Test Data | Stable network followed by network disconnection |

**Test Steps:**

1. Launch the mobile application.
2. Log in using valid test credentials, if authentication is required.
3. Navigate to a screen that retrieves information from the backend.
4. Verify that the screen loads successfully.
5. Disable Wi-Fi and mobile data or simulate network disconnection.
6. Perform an operation that requires network connectivity.
7. Observe the application response.
8. Verify whether an appropriate network error or retry option is displayed.
9. Restore network connectivity.
10. Retry the operation.
11. Verify that the application recovers without requiring an unexpected restart.

**Expected Results:**

- Application should handle network interruption gracefully.
- Appropriate connectivity feedback should be displayed.
- Application should not crash or become unresponsive.
- Failed operations should not create unintended duplicate transactions.
- Application should recover when connectivity is restored.

**Validation Points:**

- Network error handling.
- Loading indicators and retry behaviour.
- Application stability.
- Data consistency after reconnection.
- Duplicate operation prevention where applicable.

### TC-MOB-002: Verify application permission handling

| Field | Details |
|---|---|
| Test Case ID | TC-MOB-002 |
| Module | Application Permissions |
| Test Scenario | Verify application behaviour when the user denies a required device permission |
| Priority | Medium |
| Test Type | Functional / Negative |
| Preconditions | Application is installed and the relevant permission has not already been granted |
| Test Data | Permission denied by the user |

**Test Steps:**

1. Install and launch the application.
2. Navigate to the feature that requires a device permission.
3. Trigger the permission request.
4. Select Deny.
5. Verify application behaviour after permission denial.
6. Navigate away and return to the feature.
7. Verify whether the application provides an appropriate explanation or recovery option.
8. If supported, open application settings and grant the permission.
9. Return to the application.
10. Retry the feature and verify its behaviour.

**Expected Results:**

- Application should handle denied permissions gracefully.
- Application should not crash.
- Features requiring the permission should respond appropriately.
- User should receive clear guidance when access is required.
- Functionality should work after permission is granted.

**Validation Points:**

- Permission prompt behaviour.
- Application stability.
- User-facing error or guidance.
- Permission state handling.
- Recovery after permission is granted.

---

## 4. Test Execution Record

Execution results must be updated only after actual test execution.

| Test ID | Actual Result | Status | Evidence |
|---|---|---|---|
| TC-WEB-001 | Not executed | Not Run | — |
| TC-WEB-002 | Not executed | Not Run | — |
| TC-API-001 | Not executed | Not Run | — |
| TC-API-002 | Not executed | Not Run | — |
| TC-MOB-001 | Not executed | Not Run | — |
| TC-MOB-002 | Not executed | Not Run | — |

**Execution Status:**

- Pass — Actual result matches expected result.
- Fail — Actual result differs from expected result.
- Blocked — Execution cannot proceed due to an external dependency.
- Not Run — Test has not been executed.
- Not Applicable — Test is outside the current execution scope.

## 5. Test Design Techniques

The following techniques can be applied when designing test scenarios:

- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- State Transition Testing
- Error Guessing
- Pairwise Testing
- Risk-Based Testing
- Exploratory Testing

## 6. Test Case Quality Checklist

- [ ] Test case has a unique identifier.
- [ ] Scenario is linked to a requirement or business risk.
- [ ] Preconditions and dependencies are documented.
- [ ] Test data is clearly identified.
- [ ] Steps are detailed and reproducible.
- [ ] Expected results are specific and measurable.
- [ ] Positive and negative conditions are considered.
- [ ] Relevant validation points are included.
- [ ] Actual results are recorded after execution.
- [ ] Defects are linked to failed test cases.
- [ ] Screenshots, logs or API evidence are attached where relevant.
- [ ] Sensitive information is excluded from test evidence.