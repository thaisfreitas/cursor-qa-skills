# Regression Test Planner

## Instructions

Generate a prioritized regression test plan based on a feature description or set of changes. The plan must identify impacted areas (direct and indirect), define regression scenarios organized by tier, and recommend automation candidates.

## Required Input

Ask the user for:
1. **Feature description or change summary** -- what was added, changed, or fixed
2. **Affected components** (optional) -- which services, modules, or pages were touched
3. **Architecture context** (optional) -- how services/modules depend on each other

If the user provides a PR description, diff, or release notes, use those to derive the impact analysis.

## Output Template

```markdown
## Regression Test Plan

**Feature / Change:** [name or summary]
**Date:** [YYYY-MM-DD]
**Prepared By:** [name/role]

---

### 1. Impact Analysis

#### Directly Affected Areas
| Area | What Changed | Risk Level |
|---|---|---|
| [Component/Page/Service] | [Description of change] | High / Medium / Low |
| ... | ... | ... |

#### Indirectly Affected Areas (Side Effects)
| Area | Relationship to Change | Risk Level |
|---|---|---|
| [Component/Page/Service] | [How it depends on the changed area] | High / Medium / Low |
| ... | ... | ... |

#### Unaffected Areas (Excluded from Regression)
- [Areas confidently unrelated, with brief justification]

---

### 2. Regression Test Suite

#### Tier 1 -- Smoke (must pass before deeper testing)
Run time: ~[X] minutes

| # | Scenario | Area | Steps Summary |
|---|---|---|---|
| S-01 | [Core flow works end-to-end] | [area] | [brief steps] |
| S-02 | [System health check] | [area] | [brief steps] |
| ... | ... | ... | ... |

#### Tier 2 -- Critical Path (core business flows)
Run time: ~[X] minutes

| # | Scenario | Area | Linked Change | Steps Summary |
|---|---|---|---|---|
| C-01 | [Critical user journey affected by the change] | [area] | [what changed] | [brief steps] |
| C-02 | [Another critical flow] | [area] | [what changed] | [brief steps] |
| ... | ... | ... | ... | ... |

#### Tier 3 -- Extended (edge cases, integrations, non-functional)
Run time: ~[X] minutes

| # | Scenario | Area | Type | Steps Summary |
|---|---|---|---|---|
| E-01 | [Edge case for the changed feature] | [area] | Edge Case | [brief steps] |
| E-02 | [Integration with downstream service] | [area] | Integration | [brief steps] |
| E-03 | [Performance under load] | [area] | Performance | [brief steps] |
| ... | ... | ... | ... | ... |

---

### 3. Automation Recommendations

| Scenario | Current Status | Recommendation | Effort |
|---|---|---|---|
| S-01 | Not automated | **Automate** -- high-frequency, stable flow | Low |
| C-01 | Automated, needs update | **Update** existing test to cover new behavior | Medium |
| E-03 | Not automated | **Skip automation** -- infrequent, manual is fine | N/A |
| ... | ... | ... | ... |

---

### 4. Execution Plan

| Phase | Tier | Trigger | Estimated Time |
|---|---|---|---|
| Pre-merge (CI) | Tier 1 (Smoke) | Every PR | ~5 min |
| Post-merge | Tier 1 + Tier 2 | Merge to main | ~20 min |
| Pre-release | Tier 1 + 2 + 3 | Before deploy to production | ~60 min |

---

### 5. Risks & Notes
- [Known risks not covered by regression tests]
- [Areas needing manual exploratory testing]
- [Dependencies on external services or test data]
```

## How to Determine Impact

Use this decision tree to identify affected areas:

1. **What was changed?** -- List the files, modules, APIs, or database schemas modified.
2. **Who calls this?** -- Trace upstream: what features, pages, or services invoke the changed code?
3. **What does this call?** -- Trace downstream: what services, APIs, or databases does the changed code depend on?
4. **What shares data?** -- Other features reading/writing the same tables, caches, or message queues.
5. **What shares UI?** -- Other pages using the same components, styles, or layouts.

## Risk Level Guide

| Risk Level | Criteria |
|---|---|
| **High** | Change touches core logic, financial calculations, authentication, or data persistence |
| **Medium** | Change touches frequently used features or shared components |
| **Low** | Change is isolated, cosmetic, or behind a feature flag |

## Quality Checklist

Before delivering the regression plan, verify:
- [ ] Every directly affected area has at least one regression scenario
- [ ] Indirect effects (side effects) are identified and covered
- [ ] Smoke tier can be executed in under 10 minutes
- [ ] Critical path tier covers all revenue/business-critical flows
- [ ] Each scenario has enough detail to be executable
- [ ] Automation recommendations include effort estimates
- [ ] Execution plan maps tiers to CI/CD stages
- [ ] Risks and gaps are explicitly documented

## Example

**User input:** "We refactored the payment processing service to use a new payment gateway (Stripe v2 API). The change affects payment creation, refund processing, and webhook handling."

**Generated impact analysis (abbreviated):**

**Directly Affected:**
| Area | What Changed | Risk |
|---|---|---|
| Payment Service -- charge creation | New Stripe v2 API call | High |
| Payment Service -- refund processing | New refund endpoint | High |
| Payment Service -- webhook handler | New webhook payload format | High |

**Indirectly Affected:**
| Area | Relationship | Risk |
|---|---|---|
| Order Service | Consumes payment confirmation events | High |
| Notification Service | Sends payment receipt emails (depends on payment data shape) | Medium |
| Admin Dashboard | Displays payment status and refund history | Medium |
| Reporting Service | Aggregates payment data for financial reports | Low |

**Tier 1 Smoke:**
- S-01: Complete a purchase with a test credit card end-to-end
- S-02: Verify payment webhook is received and order status updates to "confirmed"

**Tier 2 Critical:**
- C-01: Process a full refund and verify customer receives refund confirmation
- C-02: Process a partial refund and verify correct amount returned
- C-03: Handle payment decline and verify order moves to "payment_failed"
- C-04: Verify idempotency -- duplicate webhook does not create duplicate charges
