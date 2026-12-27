# Sample Test Execution Report

> **Illustrative template only — no tests are claimed as executed. Replace placeholders with evidence from an actual execution.**

## 1. Run Information

| Field | Value |
|---|---|
| Project | Selenium Java Cucumber BDD Framework |
| Application | SauceDemo |
| Automation | Selenium WebDriver + Java |
| BDD | Cucumber + Gherkin |
| Test Runner | TestNG |
| Reporting Tool | Allure Report |
| Build / Version | [Actual version] |
| Environment | [OS and browser] |
| Execution Date | [YYYY-MM-DD] |
| Branch / Commit | [Branch and commit SHA] |
| Executed By | [Name] |

## 2. Execution Summary

| Metric | Result |
|---|---:|
| Total Scenarios | Not recorded |
| Passed | Not recorded |
| Failed | Not recorded |
| Skipped | Not recorded |
| Pass Percentage | Not recorded |
| Execution Duration | Not recorded |

*Populate these metrics from the actual execution report.*

## 3. Scenario Execution Results

| Test ID | Feature / Scenario | Status | Evidence |
|---|---|---|---|
| WEB-001 | Login with valid credentials | Not Run | — |
| WEB-002 | Login with invalid credentials | Not Run | — |
| WEB-003 | Login with blank credentials | Not Run | — |
| WEB-004 | Add product to cart | Not Run | — |
| WEB-005 | Remove product from cart | Not Run | — |
| WEB-006 | Complete checkout workflow | Not Run | — |

## 4. Reporting and Execution Artifacts

The framework will use third-party reporting tools to generate execution reports.

| Artifact | Description |
|---|---|
| Allure Report | Interactive test execution report |
| Cucumber HTML | Feature and scenario execution summary |
| Cucumber JSON | Machine-readable execution results |
| Screenshots | Captured failure evidence |
| Execution Logs | Relevant debugging information |
| CI/CD Report | GitHub Actions execution result |

### Report Locations

- Allure results: `target/allure-results/`
- Generated Allure report: `allure-report/`
- Cucumber HTML report: [Configured output location]
- Cucumber JSON report: [Configured output location]

### Report Access

- Allure HTML Report: [Add actual report link]
- Cucumber HTML Report: [Add actual report link]
- GitHub Actions Run: [Add workflow URL]

## 5. Defects and Observations

Record only defects reproduced during the execution.

| ID | Description | Severity | Status |
|---|---|---|---|
| — | No execution data entered | — | — |

## 6. Failure Analysis

For failed scenarios, capture:

- Scenario name and failed step
- Expected versus actual result
- Exception and stack trace
- Screenshot at failure
- Relevant execution logs
- Reproduction instructions

## 7. Conclusion

[Summarise the executed scenarios, passed and failed results, outstanding defects, and whether the agreed exit criteria were met.]

## 8. Report Integrity Checklist

- [ ] Results are from an actual test execution.
- [ ] Scenario totals match the reporting output.
- [ ] Allure report generated successfully.
- [ ] Cucumber report generated successfully.
- [ ] Browser, OS, build and commit recorded.
- [ ] Failed scenarios include supporting evidence.
- [ ] Sensitive information removed from screenshots and logs.
- [ ] Report links are accessible to the intended audience.