# Bug Ticket Creator

## Instructions

Generate a structured, professional bug report ready to be filed in a ticket tracking system (Jira, Linear, GitHub Issues, etc.). The report must be clear enough that any developer can reproduce the issue without additional context.

## Required Input

Ask the user for:
1. **What happened** -- the observed behavior
2. **Where** -- which feature, page, endpoint, or component
3. **When** -- conditions under which the bug occurs (always, intermittently, after specific action)

If the user provides minimal input (e.g., "login is broken"), ask clarifying questions before generating the ticket.

## Output Template

```markdown
## Bug Report

**Title:** [ACTION] [COMPONENT] -- [SYMPTOM]

**Severity:** [Critical | Major | Minor | Trivial]
**Priority:** [P0 | P1 | P2 | P3]
**Type:** Bug
**Component/Module:** [affected area]
**Reported By:** [name/role]
**Date:** [YYYY-MM-DD]

---

### Environment
- **Application Version / Build:** [version or commit hash]
- **OS / Device:** [e.g., macOS 14.2, iPhone 15, Windows 11]
- **Browser / Client:** [e.g., Chrome 120, Safari 17, Mobile App v3.2]
- **Environment:** [Production | Staging | QA | Local]
- **User Role / Permissions:** [e.g., Admin, Regular User, Guest]

---

### Description
[1-2 sentence summary of the issue and its user-facing impact]

---

### Steps to Reproduce
1. [Precise first step, including navigation path]
2. [Second step]
3. [Continue until the bug manifests]

**Reproduction Rate:** [Always | ~X% of attempts | Intermittent]

---

### Expected Behavior
[What should happen when following the steps above]

### Actual Behavior
[What actually happens, including exact error messages, codes, or visual glitches]

---

### Supporting Evidence
- **Screenshots / Video:** [attach or describe]
- **Console Errors:** [paste relevant console output]
- **Network Logs:** [relevant request/response details, status codes]
- **Log Entries:** [server-side logs if available]

---

### Impact Analysis
- **User Impact:** [How many users are affected? What can't they do?]
- **Business Impact:** [Revenue loss, blocked workflow, SLA breach, etc.]
- **Workaround Available:** [Yes/No -- describe if yes]

---

### Additional Context
- **Related Tickets:** [links to related bugs or stories]
- **Suggested Fix Area:** [optional -- file, service, or module likely responsible]
- **Regression:** [Yes/No -- was this working before? If yes, since which version/deploy?]
```

## Severity Classification Guide

| Severity | Criteria | Examples |
|---|---|---|
| **Critical** | System down, data loss, security breach, no workaround | Payment processing fails for all users; user data exposed |
| **Major** | Core feature broken, significant impact, workaround is painful | Cannot add items to cart; search returns no results |
| **Minor** | Feature works but with issues, easy workaround exists | Date format incorrect; sorting doesn't persist |
| **Trivial** | Cosmetic, no functional impact | Typo in label; icon misaligned by 2px |

## Priority Classification Guide

| Priority | Meaning | Response Time |
|---|---|---|
| **P0** | Fix immediately, blocks release or production is down | Hours |
| **P1** | Fix in current sprint, significant user impact | Days |
| **P2** | Fix soon, moderate impact | Current or next sprint |
| **P3** | Fix when convenient, low impact | Backlog |

## Quality Checklist

Before delivering the bug report, verify:
- [ ] Title is concise and searchable (includes component + symptom)
- [ ] Steps to reproduce are numbered, specific, and start from a clear state
- [ ] Expected vs actual behavior are clearly distinct
- [ ] Severity and priority are justified by the impact description
- [ ] Environment details are specific enough to reproduce
- [ ] No assumptions -- another person can reproduce without asking questions

## Example

**User input:** "The checkout page crashes when I apply a coupon code on mobile"

**Generated title:** `[Checkout] Apply coupon crashes page on mobile devices`

**Severity:** Major (core checkout flow broken on mobile)
**Priority:** P1 (affects revenue-critical path for mobile users)

**Steps to Reproduce:**
1. Open the application on a mobile device (iPhone 15, Safari 17)
2. Add any product to the cart
3. Navigate to the checkout page
4. In the "Promo Code" field, enter a valid coupon code (e.g., `SAVE20`)
5. Tap "Apply"
6. **Result:** Page becomes unresponsive and displays a blank white screen

**Expected:** Coupon is applied and the order total is recalculated with the discount.

**Actual:** Page crashes with a blank white screen. Console shows `TypeError: Cannot read properties of undefined (reading 'discount')`.
