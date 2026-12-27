# API Test Automation — REST Assured & Java

<sub>Status: Planned project — update after implementation and execution.</sub>

## Objective

Demonstrate API test design and automation using REST Assured and Java. The suite should validate successful responses, negative cases, data integrity, and service behaviour.

## Suggested public practice API

[Restful Booker](https://restful-booker.herokuapp.com/)

Check the service documentation and current availability before running tests. Use only test data and operations permitted by the service.

## Planned technology stack

- Java
- REST Assured
- TestNG
- Maven
- Jackson or Gson for JSON mapping
- POJOs for request and response models
- JSON test data
- Logging and test reporting

## Coverage plan

| ID | Scenario | Validation |
|---|---|---|
| API-001 | Health check | Expected service response |
| API-002 | Create booking with valid data | Success status and response fields |
| API-003 | Retrieve an existing booking | Correct resource is returned |
| API-004 | Update a booking with valid data | Updated values are persisted |
| API-005 | Delete a test booking | Resource is no longer available |
| API-006 | Submit invalid request data | Appropriate validation response |
| API-007 | Call protected endpoint without valid auth | Access is rejected |
| API-008 | Validate response schema | Response matches agreed schema |

## Framework components

- Request specifications for common base URI, headers, and content type
- Reusable request methods where they improve clarity
- POJO request/response models
- Environment configuration outside source code
- Test data builders or JSON fixtures
- Assertions for status, headers, response body, and business rules
- Safe handling of authentication and tokens

## Quality considerations

- Avoid depending on test execution order.
- Create and clean up test data where supported.
- Do not hardcode credentials or tokens.
- Validate both positive and negative behaviour.
- Keep assertions specific and meaningful.
- Avoid sending excessive traffic to public demo services.

## Evidence to add

- Example request and response with non-sensitive data
- Test execution report
- Framework architecture
- CI run link
- Source repository link

**Repository:** [Add verified repository URL]
