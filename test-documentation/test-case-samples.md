# Test Case Samples

These are illustrative examples for a public demo application. Adapt expected results to the actual application version and verify them before reporting execution status.

## Sample test cases — SauceDemo

| Test ID | Scenario | Preconditions | Steps | Expected result |
|---|---|---|---|---|
| TC-WEB-001 | Valid login | Demo site is available | Enter valid demo username and password; select Login | Inventory page is displayed |
| TC-WEB-002 | Invalid password | Login page is open | Enter valid username and incorrect password; select Login | Login is rejected with an error |
| TC-WEB-003 | Blank credentials | Login page is open | Leave fields blank; select Login | Required-field validation is displayed |
| TC-WEB-004 | Add product to cart | User is logged in | Select Add to cart for a product | Cart indicator updates |
| TC-WEB-005 | Remove product | Product is in cart | Select Remove | Product is removed from cart |
| TC-WEB-006 | Open cart | User is logged in | Select cart icon | Cart page is displayed |
| TC-WEB-007 | Product sorting | Inventory page is open | Select a sort option | Products appear in selected order |
| TC-WEB-008 | Logout | User is logged in | Open menu and select Logout | User returns to login page |

## Additional API test ideas

- Verify a valid resource can be retrieved.
- Verify a missing resource returns the documented not-found response.
- Verify mandatory fields are validated.
- Verify unauthorised requests are rejected.
- Verify an update changes only the intended fields.
- Verify response content type and required headers.

## Test execution record

Do not mark a case Pass or Fail until it has been executed.

| Test ID | Actual result | Status | Evidence |
|---|---|---|---|
| TC-WEB-001 | Not executed | Not Run | — |
| TC-WEB-002 | Not executed | Not Run | — |
| TC-WEB-003 | Not executed | Not Run | — |

## Test case quality checklist

- Is the scenario linked to a requirement or risk?
- Are preconditions clear?
- Can another tester reproduce the steps?
- Is the expected result observable and specific?
- Is test data safe and repeatable?
- Is the result supported by evidence?
