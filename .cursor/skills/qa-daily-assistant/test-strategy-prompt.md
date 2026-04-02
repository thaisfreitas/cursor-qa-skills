# Test Strategy Builder

## Instructions

Generate a comprehensive test strategy document based on a project description or product context. The strategy should be a living document that guides all testing decisions, not a one-time artifact. It must be practical, actionable, and proportional to the project's complexity.

## Required Input

Ask the user for as much of the following as available:
1. **Project/product description** -- what the system does, who uses it
2. **Architecture** -- monolith, microservices, serverless, frontend-only, etc.
3. **Tech stack** -- languages, frameworks, databases, infrastructure
4. **Team size and structure** -- how many developers, QA engineers, DevOps
5. **Deployment model** -- CI/CD pipeline, release cadence, environments
6. **Business criticality** -- revenue impact, compliance requirements, user base size

If the user provides only a brief description, ask the 3 most impactful clarifying questions before generating. Do not ask more than 3 questions at a time.

## Output Template

```markdown
# Test Strategy: [Project Name]

**Version:** 1.0
**Date:** [YYYY-MM-DD]
**Author:** [name/role]
**Status:** Draft | Under Review | Approved

---

## 1. Project Overview
[Brief description of the product, its purpose, and target users]

### Key Business Flows
1. [Most critical user journey]
2. [Second most critical]
3. [Continue...]

---

## 2. Quality Objectives
- [Measurable objective, e.g., "Zero critical bugs in production per release"]
- [e.g., "All P0 test cases automated and running in CI"]
- [e.g., "Bug escape rate below 5%"]

---

## 3. Scope

### In Scope
| Area | Test Types |
|---|---|
| [Feature/Service A] | Unit, Integration, E2E |
| [Feature/Service B] | Unit, API, Contract |
| ... | ... |

### Out of Scope
- [What will NOT be tested and why]

---

## 4. Test Levels

### Test Pyramid

```
              /  E2E Tests  \              ~5%
             / (Critical     \
            /  user journeys) \
           /───────────────────\
          / Integration Tests   \          ~25%
         / (APIs, DB, queues)    \
        /─────────────────────────\
       / Unit Tests                \       ~70%
      / (Business logic, utils)     \
     /───────────────────────────────\
```

| Level | Scope | Owner | Tools |
|---|---|---|---|
| Unit | Business logic, utilities, models | Developers | [framework] |
| Integration | API endpoints, database queries, message queues | Developers + QA | [framework] |
| E2E | Critical user journeys through the UI | QA | [framework] |
| Contract | Service-to-service API contracts | Developers | [framework] |

---

## 5. Test Types

| Type | When | Frequency | Owner |
|---|---|---|---|
| Functional | Every change | Per PR | Dev + QA |
| Regression | Before release | Per release | QA |
| Smoke | After deployment | Per deploy | Automated |
| Performance | Before major release | Weekly / Pre-release | QA + DevOps |
| Security | Continuous + periodic | SAST per PR, DAST weekly | Security + QA |
| Accessibility | UI changes | Per PR with UI changes | Dev + QA |
| Exploratory | New features, high-risk areas | Per sprint | QA |

---

## 6. Test Environment Strategy

| Environment | Purpose | Test Types | Data Source |
|---|---|---|---|
| Local | Developer testing | Unit, integration | Fixtures, Docker |
| CI | Automated pipeline | Unit, integration, contract | Synthetic |
| Staging | Pre-production validation | E2E, performance | Anonymized prod clone |
| Production | Post-deploy verification | Smoke, synthetic monitoring | Real (carefully) |

---

## 7. Test Data Strategy
- **Unit/Integration:** Factories and fixtures, deterministic data
- **E2E:** Seeded test accounts, isolated per test run
- **Performance:** Anonymized production data clone
- **Principle:** Every test creates its own data and cleans up. No shared mutable test data.

---

## 8. CI/CD Integration

| Pipeline Stage | Tests Run | Max Duration | Gate |
|---|---|---|---|
| Pre-commit (local) | Linting, unit tests for changed files | 30 seconds | Advisory |
| PR checks | Unit + integration + contract + SAST | 10 minutes | Blocking |
| Merge to main | Full unit + integration + component | 20 minutes | Blocking |
| Pre-deploy | E2E smoke + security scan | 15 minutes | Blocking |
| Post-deploy | Smoke + health checks | 5 minutes | Alerting |

---

## 9. Risk-Based Prioritization

| Area | Risk Level | Justification | Testing Investment |
|---|---|---|---|
| [Critical flow] | P0 | [why] | E2E + Integration + Performance + Monitoring |
| [Important flow] | P1 | [why] | Integration + E2E |
| [Standard flow] | P2 | [why] | Unit + Integration |
| [Low-risk area] | P3 | [why] | Unit only |

---

## 10. Tools & Technology

| Category | Recommended Tool | Justification |
|---|---|---|
| Unit Testing | [tool] | [why] |
| Integration/API | [tool] | [why] |
| E2E | [tool] | [why] |
| Performance | [tool] | [why] |
| Security (SAST) | [tool] | [why] |
| Monitoring | [tool] | [why] |
| Test Reporting | [tool] | [why] |

---

## 11. Entry & Exit Criteria

### Entry Criteria (start testing)
- [ ] Build compiles and deploys successfully
- [ ] Unit tests pass (>80% coverage for new code)
- [ ] Test environment is stable and accessible
- [ ] Test data is seeded

### Exit Criteria (release approval)
- [ ] All P0 and P1 test cases pass
- [ ] No open Critical or Major defects
- [ ] Performance benchmarks within SLO thresholds
- [ ] Security scan shows no critical vulnerabilities
- [ ] Smoke tests pass on staging

---

## 12. Metrics & KPIs

| Metric | Target | How to Measure |
|---|---|---|
| Bug escape rate | < 5 per sprint in production | Prod bugs / total bugs found |
| Test suite reliability | > 99% deterministic | Flaky test rate from CI |
| Code coverage | > 80% for critical services | Coverage reports |
| Mean time to detect (MTTD) | < 5 minutes | Time from bug intro to alert |
| Change failure rate | < 5% | Failed deploys / total deploys |

---

## 13. Roles & Responsibilities

| Role | Responsibilities |
|---|---|
| Developers | Unit tests, integration tests, code review, fix bugs |
| QA Engineers | Test strategy, E2E tests, exploratory testing, regression |
| QA Lead | Strategy ownership, metrics, coaching, cross-team coordination |
| DevOps | CI/CD pipeline, test environments, monitoring |
| Product Owner | Acceptance criteria review, priority decisions |

---

## 14. Review Cadence
- **Weekly:** Review flaky tests, bug escape rate
- **Per sprint:** Review test coverage gaps, update regression suite
- **Quarterly:** Review and update this strategy document
```

## Questions to Ask Before Generating

If the user provides minimal context, ask up to 3 of these (prioritize by impact):

1. What are the 2-3 most revenue-critical or user-critical flows?
2. What is the current architecture (monolith / microservices / serverless)?
3. What is the deployment frequency (daily / weekly / monthly)?
4. What is the team's current testing maturity (no tests / some unit tests / full automation)?
5. Are there compliance requirements (PCI-DSS, HIPAA, GDPR, SOC2)?

## Quality Checklist

Before delivering the strategy, verify:
- [ ] All sections of the template are completed or explicitly marked N/A
- [ ] Test pyramid proportions are realistic for the architecture
- [ ] Risk prioritization is justified by business impact
- [ ] Tool recommendations match the tech stack
- [ ] CI/CD integration has realistic time budgets
- [ ] Entry/exit criteria are measurable, not vague
- [ ] Metrics have specific targets, not "improve testing"
- [ ] Roles are clearly assigned
- [ ] Strategy is proportional to project size (don't over-engineer for a small app)
