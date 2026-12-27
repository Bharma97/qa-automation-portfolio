# API Test Automation — REST Assured & Java

**Status:** Planned project — implementation in progress.

## 1. Objective

Build a scalable and maintainable API automation framework using REST Assured and Java to validate API functionality, business rules, data integrity, security-related behaviour, and service reliability.

The framework aims to demonstrate comprehensive API testing practices, reusable automation components, data-driven testing, and integration with CI/CD pipelines.

## 2. Application Under Test

**Practice API:** [Restful Booker](https://restful-booker.herokuapp.com/)

Restful Booker provides endpoints for practising CRUD operations, authentication, request validation, and response verification.

Use the public demo service responsibly and avoid excessive requests or sensitive information.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Java 11+ | Programming language |
| REST Assured | API automation |
| TestNG | Test execution and assertions |
| Maven | Build and dependency management |
| Jackson / Gson | JSON serialization and deserialization |
| POJO Classes | Request and response modelling |
| JSON | External test data |
| Log4j | Logging |
| Allure / Extent Reports | Test reporting |
| Git / GitHub | Version control |
| Jenkins / GitHub Actions | CI/CD integration |

## 4. API Testing Coverage

### 4.1 HTTP Methods

- GET – Retrieve resources.
- POST – Create resources.
- PUT – Replace existing resources.
- PATCH – Partially update resources.
- DELETE – Remove resources.

### 4.2 HTTP Status Code Validation

Validate appropriate responses based on API specifications.

| Status Code | Description |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### 4.3 Authentication and Authorisation

- Basic Authentication
- Bearer Token Authentication
- JWT Authentication
- OAuth 2.0
- API Key Authentication
- Cookie-based Authentication
- Positive and negative authentication scenarios
- Token expiry and invalid token handling
- Role-based access validation

*Implement the authentication mechanisms supported by the application under test.*

### 4.4 Request Validation

- Request headers
- Query parameters
- Path parameters
- Request body
- Mandatory and optional fields
- Data types and field formats
- Invalid and missing parameters
- Boundary value testing

### 4.5 Response Validation

- HTTP status codes
- Response headers
- Response body
- JSON field validation
- Data type validation
- Response time thresholds
- Business rule validation
- Content-Type validation
- Null and empty value handling

### 4.6 JSON Schema Validation

Validate API responses against predefined JSON schemas to verify:

- Required properties
- Data types
- Nested objects
- Array structures
- Optional and mandatory fields
- Response contract consistency

### 4.7 Serialization and Deserialization

Use Java POJO classes to demonstrate:

- Serialization of Java objects into JSON.
- Deserialization of JSON into Java objects.
- Nested POJO structures.
- Request and response model management.
- Reusable object mapping.

## 5. API Test Scenarios

| ID | Scenario | Expected validation |
|---|---|---|
| API-001 | Verify API health | Service responds as documented |
| API-002 | Create booking | Resource created successfully |
| API-003 | Retrieve booking | Correct booking details returned |
| API-004 | Update booking using PUT | All intended fields updated |
| API-005 | Update booking using PATCH | Selected fields updated |
| API-006 | Delete booking | Resource deleted successfully |
| API-007 | Retrieve deleted booking | Resource is no longer available |
| API-008 | Invalid request payload | Appropriate validation response |
| API-009 | Missing mandatory fields | Request rejected appropriately |
| API-010 | Invalid authentication | Access rejected |
| API-011 | Missing authentication | Access rejected where required |
| API-012 | Invalid resource ID | Appropriate error response |
| API-013 | Invalid content type | Request handled according to API contract |
| API-014 | Validate response headers | Expected headers returned |
| API-015 | Validate JSON schema | Response matches schema |
| API-016 | Validate response data types | Fields contain expected types |
| API-017 | Validate boundary values | Input boundaries handled correctly |
| API-018 | Validate response time | Agreed performance threshold met |
| API-019 | Validate booking update | Updated data persists |
| API-020 | Validate CRUD workflow | Complete resource lifecycle works correctly |

## 6. Framework Architecture

The framework will follow a modular design with separation of test logic, API requests, test data, configuration, and reporting.

### Proposed Architecture

```text
API Test Classes
       |
       v
TestNG Test Execution
       |
       v
Base Test / Test Setup
       |
       v
Request Specification Manager
       |
       v
Reusable API Request Layer
       |
       v
REST Assured
       |
       v
API Endpoints
       |
       v
Response Validation Layer
       |
       +---- Status Code Validation
       +---- JSON Body Validation
       +---- Schema Validation
       +---- Header Validation
       +---- Business Rule Validation
       |
       v
Test Results and Reporting
```

### Framework Components

- **Base Test:** Common test setup and configuration.
- **Request Specification Manager:** Centralised API configuration.
- **Endpoint Manager:** Maintains endpoint definitions.
- **POJO Models:** Request and response data structures.
- **Test Data Manager:** External JSON test data.
- **Authentication Manager:** Handles supported authentication mechanisms.
- **Reusable Utilities:** Common API operations and validation helpers.
- **Reporting Manager:** Test results, logs, and execution evidence.

## 7. Proposed Project Structure

```text
rest-assured-api-framework/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/bharma/api/
│   │   │       ├── base/
│   │   │       ├── config/
│   │   │       ├── endpoints/
│   │   │       ├── models/
│   │   │       ├── authentication/
│   │   │       ├── specifications/
│   │   │       └── utils/
│   │   │
│   │   └── resources/
│   │       ├── config.properties
│   │       └── schemas/
│   │
│   └── test/
│       ├── java/
│       │   └── com/bharma/api/tests/
│       │       ├── BookingTests.java
│       │       ├── AuthenticationTests.java
│       │       ├── NegativeTests.java
│       │       └── SchemaValidationTests.java
│       │
│       └── resources/
│           └── testdata/
│               └── booking-data.json
│
├── reports/
├── docs/
├── testng.xml
├── pom.xml
├── .gitignore
└── README.md
```

## 8. Framework Capabilities

Planned capabilities:

- Reusable request and response specifications.
- Data-driven API testing.
- POJO-based request and response handling.
- Centralised endpoint management.
- Multiple authentication strategies where supported.
- JSON Schema validation.
- Positive and negative API testing.
- TestNG parallel execution where test data permits.
- Configurable environments.
- Logging and execution reporting.
- CI/CD integration.

## 9. Database Validation

Where database access is available and authorised, extend API testing with database validation.

Examples:

- Verify records created through API requests.
- Validate updated database values.
- Verify deleted records.
- Validate relationships between entities.
- Compare API response data against database records.

Database validation will be treated as an optional integration layer rather than a dependency for every API test.

## 10. Performance and Reliability Checks

Use response-time assertions for basic API performance expectations.

Additional performance testing can be performed separately using JMeter.

Areas to explore:

- Response time validation.
- Concurrent request behaviour.
- Throughput.
- Error rate.
- Service availability.
- Behaviour under expected load.

Performance thresholds must be based on agreed requirements and measured test results.

## 11. Quality and Security Considerations

- Avoid hardcoding credentials and authentication tokens.
- Use environment variables or secure CI/CD secrets.
- Validate authentication and authorisation behaviour.
- Verify invalid and unauthorised requests.
- Avoid exposing sensitive information in logs.
- Ensure test data is cleaned up where supported.
- Keep test execution independent and repeatable.
- Avoid excessive traffic to public demo APIs.

## 12. Execution and Reporting

### Run API tests

```bash
mvn clean test
```

### Run a specific TestNG suite

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

### Generate reports

The framework will support appropriate test execution reporting through Allure or Extent Reports.

Execution evidence will include:

- Total test cases
- Passed test cases
- Failed test cases
- Skipped test cases
- Execution duration
- Request and response details (sanitised)
- Failure logs

## 13. CI/CD Integration

Integrate the framework with GitHub Actions or Jenkins.

Planned workflow:

1. Checkout source code.
2. Set up Java and Maven.
3. Download dependencies.
4. Execute API automation suite.
5. Generate test reports.
6. Publish execution results.
7. Notify the team of failures.

## 14. Evidence and Deliverables

- Framework architecture diagram.
- API request and response examples.
- Sample JSON payloads.
- POJO implementation examples.
- Authentication implementation.
- Test execution screenshots.
- Test reports.
- CI/CD execution evidence.
- GitHub source repository.

## 15. Repository

**GitHub:** [Add verified repository URL]

## 16. Project Completion Checklist

- [ ] Maven project configured.
- [ ] REST Assured dependencies configured.
- [ ] Reusable request specifications implemented.
- [ ] API endpoints organised.
- [ ] POJO request and response models implemented.
- [ ] CRUD operations automated.
- [ ] Authentication scenarios implemented.
- [ ] Positive and negative scenarios covered.
- [ ] JSON Schema validation implemented.
- [ ] External test data integrated.
- [ ] Logging and reporting implemented.
- [ ] CI/CD pipeline configured.
- [ ] Documentation and execution evidence published.

---