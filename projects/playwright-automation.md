# Browser Automation — Playwright

<sub>Status: Planned project — update after implementation and execution.</sub>

## Objective

Demonstrate modern browser automation using Playwright with TypeScript. Focus on reliable locators, auto-waiting, fixtures, parallel execution, traces, and useful test reports.

## Planned technology stack

- TypeScript
- Playwright Test
- Node.js
- npm
- GitHub Actions
- Playwright HTML report and trace viewer

## Coverage plan

| ID | Scenario | Expected result |
|---|---|---|
| PW-001 | Open application home page | Page loads successfully |
| PW-002 | Login with valid data | User is authenticated |
| PW-003 | Login with invalid data | Error feedback is visible |
| PW-004 | Add product to cart | Cart state is updated |
| PW-005 | Verify product details | Correct details are displayed |
| PW-006 | Validate navigation | Expected destination opens |
| PW-007 | Run tests in supported browsers | Results are recorded per browser |
| PW-008 | Capture trace on failure | Trace is available for diagnosis |

## Framework design

- Page Object Model where it improves maintainability
- Shared fixtures and browser configuration
- Environment-based configuration
- Stable role, label, and test-id locators
- API setup or teardown when appropriate
- Parallel execution with isolated test data
- HTML reports and trace collection

## Quality principles

Prefer user-facing locators over brittle CSS or XPath selectors. Avoid fixed sleeps where Playwright's built-in waiting can be used. Keep tests independent and make failure evidence easy to inspect.

## Evidence to add

- `playwright.config.ts`
- Sample page object and test
- HTML report screenshot
- Trace Viewer evidence
- CI workflow link

**Repository:** [Add verified repository URL]
