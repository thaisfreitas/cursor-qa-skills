# Test Summary Report Generator

## Instructions

Generate a professional test execution summary report suitable for sharing with stakeholders, product managers, and engineering leadership. The report must present data clearly, highlight risks, and provide a recommendation.

## Required Input

Ask the user for:
1. **What was tested** -- feature, sprint, release, or milestone
2. **Test execution data** -- pass/fail counts, or a description of results (the user may not have exact numbers)
3. **Defects found** (optional) -- list of bugs with severity
4. **Context** (optional) -- timeline, blockers, environment issues

If the user provides rough data ("most tests passed, we found a few bugs"), ask for specific numbers or help them estimate.

## Output Template

```markdown
# Test Summary Report

**Project / Release:** [name]
**Sprint / Version:** [sprint number or version]
**Test Period:** [start date] -- [end date]
**Prepared By:** [name/role]
**Date:** [YYYY-MM-DD]

---

## 1. Executive Summary

[2-3 sentences: what was tested, overall result, and recommendation. Written for a non-technical audience.]

**Overall Status:** PASS / PASS WITH RISKS / FAIL

---

## 2. Scope

### Features Tested
| Feature | Test Type | Status |
|---|---|---|
| [Feature A] | Functional, E2E | Pass |
| [Feature B] | Functional, API | Pass with issues |
| [Feature C] | Regression | Not tested -- [reason] |

### Out of Scope
- [Features or areas intentionally excluded and why]

---

## 3. Test Execution Metrics

### Summary

| Metric | Count | Percentage |
|---|---|---|
| **Total Test Cases** | [N] | 100% |
| Passed | [N] | [X]% |
| Failed | [N] | [X]% |
| Blocked | [N] | [X]% |
| Skipped | [N] | [X]% |
| Not Executed | [N] | [X]% |

### By Priority

| Priority | Total | Passed | Failed | Pass Rate |
|---|---|---|---|---|
| P0 (Smoke) | [N] | [N] | [N] | [X]% |
| P1 (Critical) | [N] | [N] | [N] | [X]% |
| P2 (Standard) | [N] | [N] | [N] | [X]% |
| P3 (Low) | [N] | [N] | [N] | [X]% |

### By Test Type

| Type | Total | Passed | Failed |
|---|---|---|---|
| Functional | [N] | [N] | [N] |
| Regression | [N] | [N] | [N] |
| Integration | [N] | [N] | [N] |
| E2E | [N] | [N] | [N] |
| Performance | [N] | [N] | [N] |

---

## 4. Defect Summary

### Overview

| Severity | Open | Fixed | Deferred | Total |
|---|---|---|---|---|
| Critical | [N] | [N] | [N] | [N] |
| Major | [N] | [N] | [N] | [N] |
| Minor | [N] | [N] | [N] | [N] |
| Trivial | [N] | [N] | [N] | [N] |
| **Total** | **[N]** | **[N]** | **[N]** | **[N]** |

### Open Defects Requiring Attention

| ID | Title | Severity | Status | Impact | Workaround |
|---|---|---|---|---|---|
| BUG-001 | [title] | Critical | Open | [impact description] | Yes / No |
| BUG-002 | [title] | Major | In Progress | [impact] | [describe] |

### Deferred Defects (Accepted Risk)

| ID | Title | Severity | Reason for Deferral |
|---|---|---|---|
| BUG-003 | [title] | Minor | [justification] |

---

## 5. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| [Untested area due to time constraint] | Medium | High | [Plan to cover in next sprint] |
| [Open major bug] | High | Medium | [Workaround documented, fix in hotfix branch] |
| [Environment instability during testing] | Low | Medium | [Re-executed affected tests, results verified] |

---

## 6. Environment & Infrastructure

| Environment | Version | Status During Testing |
|---|---|---|
| [Staging] | [v2.3.1] | Stable / Unstable -- [details] |
| [QA] | [v2.3.1-rc2] | Stable |

**Blockers encountered:**
- [Any environment issues, downtime, or data problems that affected testing]

---

## 7. Recommendation

**Release Decision:** GO / NO-GO / CONDITIONAL GO

**Justification:**
[Clear explanation of why the release should or should not proceed, based on the data above]

**Conditions (if Conditional GO):**
1. [Condition that must be met, e.g., "BUG-001 must be fixed before production deploy"]
2. [Another condition]

**Follow-up Actions:**
- [ ] [Action item with owner and deadline]
- [ ] [Another action]
```

## Status Classification

| Status | Criteria |
|---|---|
| **PASS** | All P0/P1 tests pass, no open Critical/Major defects, metrics within targets |
| **PASS WITH RISKS** | All P0 tests pass, minor open issues with workarounds, documented accepted risks |
| **FAIL** | P0/P1 test failures, open Critical defects, or insufficient test coverage for release |

## Quality Checklist

Before delivering the report, verify:
- [ ] Executive summary is understandable by non-technical stakeholders
- [ ] All numbers add up (total = passed + failed + blocked + skipped + not executed)
- [ ] Open defects are listed with their impact and workaround status
- [ ] Risk assessment connects to specific gaps or issues found
- [ ] Recommendation is clear (GO / NO-GO / CONDITIONAL) with justification
- [ ] Action items have owners and deadlines
- [ ] Environment issues that affected testing are documented
- [ ] The report is factual, not optimistic or pessimistic

## Example

**User input:** "We tested the v2.5 release this sprint. Ran 150 test cases. 142 passed, 5 failed, 3 blocked. Found 8 bugs total -- 1 critical (payment rounding error), 3 major, 4 minor. The critical one is being fixed right now."

**Generated executive summary:**

> Testing for v2.5 release covered 150 test cases with a 94.7% pass rate. One critical defect was found in payment rounding logic (BUG-001) which is currently being fixed. Three test cases remain blocked due to a staging environment issue with the notification service. **Recommendation: Conditional GO** -- release is approved once BUG-001 is verified fixed and the 3 blocked test cases are re-executed.

**Overall Status:** PASS WITH RISKS
