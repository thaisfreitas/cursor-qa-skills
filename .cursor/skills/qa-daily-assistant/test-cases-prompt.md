# Test Case Generator

## Instructions

Generate structured test cases from a user story and its acceptance criteria. Each test case must be detailed enough that any QA professional can execute it without guessing. Include a traceability matrix linking each test case back to the AC it verifies.

## Required Input

Ask the user for:
1. **User story** -- the story text
2. **Acceptance criteria** -- the ACs (ideally in Given/When/Then format)
3. **Context** (optional) -- tech stack, platform, known constraints

If the user provides only a user story without ACs, offer to generate ACs first (using `acceptance-criteria-prompt.md`), then derive test cases from them.

## Output Template

```markdown
## Test Cases

**User Story:** [story text]
**Date:** [YYYY-MM-DD]
**Author:** [name/role]

---

### Test Case Summary

| ID | Title | Priority | Type | Linked AC |
|---|---|---|---|---|
| TC-001 | [title] | P0 | Functional | AC-1 |
| TC-002 | [title] | P0 | Functional | AC-1 |
| TC-003 | [title] | P1 | Negative | AC-3 |
| ... | ... | ... | ... | ... |

---

### TC-001: [Descriptive title]

**Priority:** P0 | P1 | P2 | P3
**Type:** Functional | Boundary | Negative | Integration | Accessibility | Performance
**Linked AC:** AC-1
**Preconditions:**
- [Required state before test execution]
- [Test data requirements]

**Test Data:**
- [Specific data values to use, e.g., email: `test@example.com`, password: `SecurePass1!`]

**Steps:**

| # | Action | Expected Result |
|---|---|---|
| 1 | [Navigate to / perform action] | [What should happen] |
| 2 | [Next action] | [Expected state] |
| 3 | [Continue] | [Expected outcome] |

**Postconditions:**
- [State after successful execution]
- [Cleanup needed, if any]

---

### TC-002: [Next test case]
[...same structure...]

---

### Traceability Matrix

| Acceptance Criteria | Test Cases | Coverage |
|---|---|---|
| AC-1: [title] | TC-001, TC-002 | Full |
| AC-2: [title] | TC-003, TC-004 | Full |
| AC-3: [title] | TC-005 | Partial -- [reason] |
| ... | ... | ... |
```

## Priority Classification

| Priority | When to Assign |
|---|---|
| **P0 -- Smoke** | Core functionality that must work. If this fails, nothing else matters. |
| **P1 -- Critical** | Key user flows and primary business logic. |
| **P2 -- Standard** | Edge cases, alternate flows, boundary conditions. |
| **P3 -- Low** | Cosmetic, nice-to-have, minor UX details. |

## Test Type Classification

| Type | What It Covers |
|---|---|
| **Functional** | Verifies the feature works as specified in the happy path |
| **Negative** | Verifies the system handles invalid input, errors, and unauthorized access |
| **Boundary** | Tests at min/max limits of inputs, data sizes, counts |
| **Integration** | Verifies interaction between components, services, or APIs |
| **Accessibility** | Verifies keyboard navigation, screen reader support, ARIA labels |
| **Performance** | Verifies response times, load handling, resource usage |

## Test Case Design Techniques to Apply

1. **Equivalence Partitioning** -- divide inputs into valid and invalid classes; test one representative from each.
2. **Boundary Value Analysis** -- test at exact boundaries (min, min+1, max-1, max, max+1).
3. **Decision Table** -- when multiple conditions combine to produce different outcomes.
4. **State Transition** -- when the feature has distinct states (e.g., pending -> active -> expired).
5. **Error Guessing** -- based on experience, what typically breaks? (null, empty, special chars, concurrency).

## Quality Checklist

Before delivering the test cases, verify:
- [ ] Every AC has at least one test case mapped to it
- [ ] Traceability matrix is complete with no orphaned ACs
- [ ] Each test case has specific test data (not "valid email" but `test@example.com`)
- [ ] Steps are numbered and start from a known state
- [ ] Expected results are stated for every step, not just the final step
- [ ] Negative test cases cover at least: empty input, invalid format, unauthorized access, duplicate submission
- [ ] Boundary conditions are tested where numeric/text inputs exist
- [ ] Preconditions clearly state what must be set up before execution
- [ ] Priority assignments are justified by business impact
- [ ] No two test cases test the exact same thing

## Example

**User input:**
- Story: "As a customer, I want to apply a promo code at checkout so that I get a discount"
- AC-1: Valid promo code reduces total by the discount percentage
- AC-2: Expired promo code shows error message
- AC-3: Only one promo code can be applied per order

**Generated test cases (abbreviated):**

### TC-001: Apply valid percentage-based promo code

**Priority:** P0 | **Type:** Functional | **Linked AC:** AC-1

**Preconditions:**
- Customer is logged in with items in cart (total: $100.00)
- Promo code `SAVE20` exists, active, grants 20% discount

**Steps:**

| # | Action | Expected Result |
|---|---|---|
| 1 | Navigate to checkout page | Checkout page loads with order total $100.00 |
| 2 | Enter `SAVE20` in the promo code field | Code appears in the input field |
| 3 | Click "Apply" | Discount of -$20.00 appears; new total shows $80.00 |

---

### TC-002: Apply expired promo code

**Priority:** P1 | **Type:** Negative | **Linked AC:** AC-2

**Preconditions:**
- Promo code `EXPIRED10` exists but expired yesterday

**Steps:**

| # | Action | Expected Result |
|---|---|---|
| 1 | Navigate to checkout with items in cart | Checkout page loads |
| 2 | Enter `EXPIRED10` and click "Apply" | Error message: "This promo code has expired" |
| 3 | Verify order total | Total remains unchanged |

---

### TC-003: Attempt to apply a second promo code

**Priority:** P1 | **Type:** Negative | **Linked AC:** AC-3

**Preconditions:**
- Promo `SAVE20` already applied to order

**Steps:**

| # | Action | Expected Result |
|---|---|---|
| 1 | Enter a second promo code `EXTRA10` | Code appears in input |
| 2 | Click "Apply" | Error: "Only one promo code can be applied per order" |
| 3 | Verify original discount | `SAVE20` discount remains; total unchanged |

---

### Traceability Matrix

| Acceptance Criteria | Test Cases | Coverage |
|---|---|---|
| AC-1: Valid promo code applies discount | TC-001 | Full |
| AC-2: Expired promo shows error | TC-002 | Full |
| AC-3: Single promo per order | TC-003 | Full |
