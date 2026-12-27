# Bug Report Samples & Defect Documentation

This document demonstrates structured defect reporting practices across Web, API and Mobile application testing.

> **Disclaimer:** The examples in this document are hypothetical and demonstrate defect-writing formats only. They are not claims of defects found in SauceDemo or any production application.

## 1. Sample Defect Report — Web Application

| Field | Example |
|---|---|
| Defect ID | DEMO-BUG-001 |
| Title | [Hypothetical] Cart badge does not refresh after removing the final item |
| Product | Demo e-commerce application |
| Module | Shopping Cart |
| Environment | [Browser, OS, build and date] |
| Severity | To be assessed based on impact |
| Priority | To be agreed with the product team |
| Status | Example only — Not Submitted |
| Reported By | [Tester name] |

### Preconditions

- User is logged in.
- Shopping cart contains exactly one item.

### Steps to Reproduce

1. Open the shopping cart.
2. Remove the only item.
3. Observe the cart badge in the header.
4. Navigate to another page and return to the cart.

### Expected Result

The cart badge and cart contents should consistently reflect that the cart is empty.

### Actual Result

[Record the actual observed behaviour only after reproducing the issue.]

### Evidence

- Screenshot: [Attach sanitised screenshot]
- Video: [Optional reproduction recording]
- Browser console: [Relevant sanitised logs]
- Network trace: [Relevant request and response details]

---

## 2. Sample Defect Report — API

| Field | Example |
|---|---|
| Defect ID | DEMO-BUG-002 |
| Title | [Hypothetical] API returns an incorrect response for invalid input |
| Product | Demo API application |
| Module | API Validation |
| Environment | [Environment and API version] |
| Severity | To be assessed |
| Priority | To be agreed |
| Status | Example only — Not Submitted |

### Preconditions

- API endpoint is accessible.
- Required authentication, if applicable, is configured.

### Steps to Reproduce

1. Send a request with an invalid input value.
2. Include the required request headers.
3. Execute the API request.
4. Inspect the HTTP status code and response body.

### Expected Result

The API should return an appropriate error response with a meaningful error message and expected response structure.

### Actual Result

[Record the actual HTTP status code and response body after reproducing the issue.]

### Evidence

- API endpoint: [Sanitised endpoint]
- HTTP method: [GET / POST / PUT / PATCH / DELETE]
- Request payload: [Sanitised payload]
- Response status: [Actual status code]
- Response body: [Sanitised response]
- Postman or automation execution evidence: [Attach reference]

---

## 3. Sample Defect Report — Mobile Application

| Field | Example |
|---|---|
| Defect ID | DEMO-BUG-003 |
| Title | [Hypothetical] Application layout is not displayed correctly after orientation change |
| Product | Demo mobile application |
| Module | UI / Screen Layout |
| Platform | Android / iOS |
| Device | [Device model] |
| OS Version | [Actual OS version] |
| Application Build | [Build number] |
| Severity | To be assessed |
| Priority | To be agreed |
| Status | Example only — Not Submitted |

### Preconditions

- Application is installed and launched.
- User is on the affected screen.
- Device supports screen orientation changes.

### Steps to Reproduce

1. Launch the mobile application.
2. Navigate to the affected screen.
3. Change device orientation.
4. Observe the screen layout.
5. Navigate away and return to the screen.

### Expected Result

Application content should be displayed correctly and remain usable across supported orientations.

### Actual Result

[Record the actual layout issue after reproducing it.]

### Evidence

- Screenshot or screen recording
- Device model and OS version
- Application build details
- Relevant application logs
- Reproduction frequency

---

## 4. Defect Severity and Priority

Severity represents the technical or business impact of a defect. Priority represents how urgently it should be addressed.

| Level | Severity Example | Priority Example |
|---|---|---|
| Critical | Application unavailable or major business operation blocked | Immediate |
| High | Important functionality unusable | High |
| Medium | Functionality affected with a workaround available | Normal |
| Low | Minor UI or cosmetic issue | Low |

Severity and priority should be assigned based on actual impact, business requirements and team agreement.

## 5. Defect Lifecycle

Typical defect management workflow:

1. New — Defect reported.
2. Assigned — Assigned to the responsible team.
3. In Progress — Investigation or development underway.
4. Fixed — Developer provides a fix.
5. Retest — QA validates the fix.
6. Closed — Fix verified successfully.
7. Reopened — Issue persists or reappears.

Other statuses may include Rejected, Duplicate, Deferred or Cannot Reproduce, depending on the team's workflow.

## 6. Defect Reporting Best Practices

- Write clear and concise defect titles.
- Report one primary issue per defect.
- Include reproducible steps.
- Clearly distinguish expected and actual results.
- Record the exact environment and build.
- Attach relevant screenshots, videos and logs.
- Include API request and response details when applicable.
- Assess severity based on impact.
- Avoid assumptions about root cause.
- Verify reproducibility before submission.
- Check for duplicates and known issues.
- Remove passwords, access tokens and personal information from evidence.

## 7. Defect Report Checklist

- [ ] Clear and concise title
- [ ] Correct application module identified
- [ ] Environment and build information recorded
- [ ] Preconditions documented
- [ ] Reproducible steps provided
- [ ] Expected result documented
- [ ] Actual result documented
- [ ] Severity and priority justified
- [ ] Supporting evidence attached
- [ ] Reproducibility confirmed
- [ ] Duplicate and known-issue checks completed
- [ ] Sensitive information removed
