# Bug Report Samples

The following is a **hypothetical example for demonstrating defect-writing format**. It is not a claim that this defect exists in SauceDemo or any production application.

## Example defect

| Field | Example |
|---|---|
| Defect ID | DEMO-BUG-001 |
| Title | [Hypothetical] Cart badge does not refresh after removing the final item |
| Product | Demo e-commerce application |
| Environment | [Record browser, OS, build, and date when actually tested] |
| Severity | To be assessed based on impact |
| Priority | To be agreed with the product team |
| Status | Example only — not submitted |

### Preconditions

- User is logged in.
- The shopping cart contains exactly one item.

### Steps to reproduce

1. Open the shopping cart.
2. Remove the only item.
3. Observe the cart badge in the header.
4. Navigate to another page and return to the cart.

### Expected result

The cart badge and cart contents should consistently reflect that the cart is empty.

### Actual result

[Record the actual observed behaviour only after reproducing the issue.]

### Evidence

- Screenshot: [Attach a sanitised screenshot]
- Video: [Optional]
- Browser console: [Relevant sanitised logs]
- Network trace: [Relevant sanitised request details]

### Notes

Do not submit hypothetical defects as real bugs. Confirm reproducibility, capture evidence, check whether the behaviour is expected, and remove credentials or personal data from attachments.

## Defect report checklist

- [ ] Clear, concise title
- [ ] Environment and build information
- [ ] Reproducible steps
- [ ] Expected versus actual result
- [ ] Severity and priority rationale
- [ ] Evidence attached
- [ ] No passwords, tokens, or personal data
- [ ] Duplicate and known-issue checks completed
