# Release Risk Assessment Generator

## Instructions

Generate a structured release risk assessment that evaluates whether a release is safe to deploy. The assessment scores risk across multiple dimensions, identifies gaps, and provides a clear go/no-go recommendation with supporting evidence.

## Required Input

Ask the user for:
1. **Release scope** -- what changes are included (features, fixes, refactors)
2. **Current defect status** -- open bugs by severity, deferred items
3. **Test coverage status** -- what has been tested, what hasn't
4. **Deployment context** (optional) -- target environment, rollback plan, deployment window

If the user provides partial information, identify the gaps and ask for the most critical missing pieces before generating the assessment.

## Output Template

```markdown
# Release Risk Assessment

**Release:** [version or name]
**Target Date:** [YYYY-MM-DD]
**Assessed By:** [name/role]
**Assessment Date:** [YYYY-MM-DD]

---

## 1. Overall Risk Score

| Dimension | Score (1-5) | Weight | Weighted Score |
|---|---|---|---|
| Change Scope | [1-5] | 20% | [calculated] |
| Test Coverage | [1-5] | 25% | [calculated] |
| Open Defects | [1-5] | 25% | [calculated] |
| Deployment Risk | [1-5] | 15% | [calculated] |
| External Dependencies | [1-5] | 15% | [calculated] |
| **Total Risk Score** | | | **[sum] / 5.0** |

**Risk Level:** LOW (1.0-2.0) | MEDIUM (2.1-3.0) | HIGH (3.1-4.0) | CRITICAL (4.1-5.0)

---

## 2. Change Scope Analysis

**Score: [1-5]**

| Change Category | Count | Complexity | Risk Notes |
|---|---|---|---|
| New features | [N] | High / Medium / Low | [notes] |
| Bug fixes | [N] | High / Medium / Low | [notes] |
| Refactors | [N] | High / Medium / Low | [notes] |
| Config changes | [N] | High / Medium / Low | [notes] |
| Database migrations | [N] | High / Medium / Low | [notes] |
| Dependency updates | [N] | High / Medium / Low | [notes] |

**High-risk changes:**
- [Specific change and why it's high risk]
- [Another high-risk change]

---

## 3. Test Coverage Gaps

**Score: [1-5]**

| Area | Expected Coverage | Actual Coverage | Gap |
|---|---|---|---|
| [Feature A] | E2E + Integration | E2E + Integration | None |
| [Feature B] | E2E + API tests | API tests only | E2E not executed |
| [Feature C] | Regression suite | Not tested | Full gap -- [reason] |

**Untested areas and justification:**
- [Area]: [reason it wasn't tested and associated risk]

---

## 4. Open Defect Analysis

**Score: [1-5]**

### Defects by Severity

| Severity | Open | Fixed (Verified) | Deferred | Risk Accepted? |
|---|---|---|---|---|
| Critical | [N] | [N] | [N] | [Yes/No -- by whom] |
| Major | [N] | [N] | [N] | [Yes/No] |
| Minor | [N] | [N] | [N] | [Yes/No] |
| Trivial | [N] | [N] | [N] | [Yes/No] |

### Open Defects Requiring Decision

| ID | Severity | Summary | User Impact | Workaround | Recommendation |
|---|---|---|---|---|---|
| [ID] | [sev] | [summary] | [impact] | [Yes/No] | Ship / Block / Defer |

---

## 5. Deployment Risk

**Score: [1-5]**

| Factor | Status | Risk |
|---|---|---|
| Rollback plan | Documented / Not documented | Low / High |
| Database migration reversible? | Yes / No / Partial | Low / Medium / High |
| Feature flags available? | Yes / No | Low / High |
| Deployment window | Off-peak / Peak hours | Low / High |
| Canary/gradual rollout? | Yes / No | Low / High |
| Monitoring & alerting ready? | Yes / Partial / No | Low / Medium / High |
| On-call team available? | Yes / No | Low / High |

---

## 6. External Dependencies

**Score: [1-5]**

| Dependency | Status | Risk |
|---|---|---|
| [Third-party API / service] | Stable / Degraded / Outage | Low / Medium / High |
| [Payment provider] | [status] | [risk] |
| [Infrastructure (CDN, DNS, etc.)] | [status] | [risk] |

---

## 7. Historical Context

| Question | Answer |
|---|---|
| Last release had issues? | [Yes/No -- what happened] |
| Similar changes caused bugs before? | [Yes/No -- context] |
| This area has high bug density? | [Yes/No -- data] |

---

## 8. Recommendation

**Decision: GO / NO-GO / CONDITIONAL GO**

### If GO:
- [Justification based on scores and evidence]
- **Post-release monitoring plan:** [what to watch, for how long]

### If CONDITIONAL GO:
- **Must-fix before release:**
  1. [Specific item]
  2. [Specific item]
- **Must-do during release:**
  1. [e.g., "Deploy behind feature flag, enable for 5% of users first"]
  2. [e.g., "Monitor payment success rate for 1 hour post-deploy"]

### If NO-GO:
- **Blocking reasons:**
  1. [Specific blocker]
  2. [Specific blocker]
- **Required actions to unblock:**
  1. [Action with owner and estimated timeline]
  2. [Action]

---

## 9. Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| QA Lead | [name] | [GO/NO-GO] | [date] |
| Engineering Lead | [name] | [pending] | [date] |
| Product Owner | [name] | [pending] | [date] |
```

## Risk Score Guide

| Score | Meaning | Criteria |
|---|---|---|
| **1** | Very Low | Minimal changes, full test coverage, no open defects, robust rollback |
| **2** | Low | Small scope, good coverage, minor open defects with workarounds |
| **3** | Medium | Moderate scope, some coverage gaps, open major defects with workarounds |
| **4** | High | Large scope, significant gaps, open major defects, limited rollback |
| **5** | Critical | Fundamental changes, critical open defects, no rollback, untested areas |

## Quality Checklist

Before delivering the assessment, verify:
- [ ] All five risk dimensions are scored with justification
- [ ] Overall risk score is calculated correctly
- [ ] Open defects are listed with a clear ship/block/defer recommendation per defect
- [ ] Test coverage gaps are identified with associated risk
- [ ] Deployment risk factors are evaluated
- [ ] Historical context is considered (past incidents, bug-prone areas)
- [ ] Recommendation is one of three options: GO, NO-GO, CONDITIONAL GO
- [ ] Conditional GO includes specific conditions and monitoring plan
- [ ] Sign-off section includes all required stakeholder roles

## Example

**User input:** "We're releasing v3.0 tomorrow. It includes a new checkout flow, 5 bug fixes, and a database migration. We have 2 open major bugs (both have workarounds). E2E tests passed but performance testing wasn't done."

**Generated scores (abbreviated):**

| Dimension | Score | Rationale |
|---|---|---|
| Change Scope | 4 | New checkout flow + DB migration is high risk |
| Test Coverage | 3 | E2E passed but no performance testing on a new checkout flow |
| Open Defects | 3 | 2 open majors, both have workarounds |
| Deployment Risk | 3 | DB migration -- need to verify rollback plan |
| External Dependencies | 2 | No known issues with external services |
| **Total** | | **3.1 -- HIGH** |

**Recommendation: CONDITIONAL GO**
1. Verify database migration rollback script works in staging before production deploy
2. Run a 30-minute load test on the new checkout flow (even abbreviated)
3. Deploy behind feature flag, enable for 10% of users, monitor for 2 hours
4. On-call team must be available for 4 hours post-deploy
