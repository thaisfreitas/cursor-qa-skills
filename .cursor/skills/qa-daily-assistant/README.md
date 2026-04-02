# QA Daily Assistant -- Cursor Agent Skills

A collection of AI-powered skills that help QA professionals with their daily activities directly inside Cursor IDE. Each skill produces structured, professional-grade artifacts following industry best practices.

## Available Skills

| # | Skill | What It Produces | Prompt File |
|---|---|---|---|
| 1 | **Bug Ticket Creator** | Structured bug reports ready for Jira/Linear/GitHub | `bug-ticket-prompt.md` |
| 2 | **Acceptance Criteria Writer** | Given/When/Then ACs for user stories | `acceptance-criteria-prompt.md` |
| 3 | **Test Case Generator** | Detailed test cases with traceability matrix | `test-cases-prompt.md` |
| 4 | **Regression Test Planner** | Impact analysis + prioritized regression suite | `regression-tests-prompt.md` |
| 5 | **Test Strategy Builder** | Full test strategy document for a project | `test-strategy-prompt.md` |
| 6 | **Exploratory Testing Charter** | Time-boxed session charters with heuristics | `exploratory-charter-prompt.md` |
| 7 | **Test Summary Report** | Test execution report with go/no-go recommendation | `test-summary-report-prompt.md` |
| 8 | **Release Risk Assessment** | Risk-scored release readiness evaluation | `release-risk-assessment-prompt.md` |

## How to Use

### Quick Start

Open Cursor chat and describe what you need. The agent will automatically pick the right skill based on your request. Here are example prompts for each activity:

### 1. Bug Ticket

> "Create a bug ticket: when I try to export a report as PDF on the dashboard, the download starts but the file is empty. This happens on Chrome and Firefox but works on Safari."

> "Write a bug report for a 500 error on the /api/users endpoint when the request body contains unicode characters."

### 2. Acceptance Criteria

> "Write acceptance criteria for this user story: As a team admin, I want to invite new members via email so that I can grow my team without contacting support."

> "Generate ACs for a password change feature. Users should be able to change their password from the settings page."

### 3. Test Cases

> "Generate test cases for the following story and ACs:
> Story: As a customer, I want to filter products by price range.
> AC-1: User can set min and max price using a slider.
> AC-2: Results update in real-time as the slider moves.
> AC-3: An error message shows when min > max."

> "Create test cases for the login feature. Here are the ACs: [paste ACs]"

### 4. Regression Tests

> "Create a regression test plan. We refactored the user authentication module to use OAuth2 instead of session-based auth. All login, signup, password reset, and session management flows were affected."

> "Generate a regression plan for our checkout flow. We changed the payment provider from Braintree to Stripe."

### 5. Test Strategy

> "Create a test strategy for our project: a B2B SaaS platform for project management. It's a React frontend with a Node.js backend, PostgreSQL database, deployed on AWS. Team of 8 developers and 2 QA engineers. We deploy weekly."

> "Build a test strategy for a mobile banking app. We have iOS and Android apps, a REST API backend, and need to comply with PCI-DSS."

### 6. Exploratory Testing Charter

> "Create an exploratory testing charter for our new notification preferences page. Users can configure email, push, and SMS notification settings per category."

> "Generate an exploratory charter for the search feature. We recently added autocomplete and faceted filters."

### 7. Test Summary Report

> "Write a test summary report for Sprint 23. We ran 200 test cases: 185 passed, 10 failed, 5 blocked. Found 12 bugs -- 2 critical (both fixed), 4 major (1 still open), 6 minor."

> "Create a test execution report for the v4.2 release. All smoke tests passed. We had environment issues on Tuesday that blocked integration testing for half a day."

### 8. Release Risk Assessment

> "Assess the risk for our v5.0 release. It includes: new payment flow, migration from MySQL to PostgreSQL, 3 open major bugs (all have workarounds), and we didn't have time for performance testing."

> "Do a release risk assessment. We're deploying a hotfix for the login bug. The fix touches the auth middleware. We ran the auth regression suite and it all passed."

## Tips for Best Results

1. **Provide context upfront.** The more detail you give in your initial prompt, the better the output. Include user stories, ACs, error messages, environment details -- whatever is relevant.

2. **Iterate.** The first output is a draft. Ask the agent to refine specific sections: "Make the steps to reproduce more detailed" or "Add more negative test cases."

3. **Chain skills together.** Use the natural QA workflow:
   - Start with a user story
   - Generate **acceptance criteria**
   - Generate **test cases** from those ACs
   - Plan **regression tests** for the feature
   - Create an **exploratory charter** for areas that need manual exploration

4. **Paste real data.** Instead of describing your test results, paste the actual numbers, bug lists, or PR descriptions. The agent works better with concrete data.

5. **Ask for specific formats.** If your team uses a specific template or tool format, mention it: "Format this for Jira" or "Output as a CSV table" or "Use our team's bug template."

## Customization

### Adapting to Your Team's Conventions

Each prompt file is a plain markdown file that you can edit. Common customizations:

- **Bug ticket fields**: Add or remove fields to match your Jira/Linear configuration
- **Severity definitions**: Adjust the severity guide to match your team's classification
- **AC format**: Switch from Given/When/Then to another format if your team prefers it
- **Test case template**: Add columns like "Automation Status" or "Test Environment" if your team tracks those
- **Risk score weights**: Adjust the dimension weights in the risk assessment to match your organization's priorities

### Adding New Skills

To add a new QA skill:

1. Create a new file in this folder: `your-skill-prompt.md`
2. Follow the same structure: Instructions, Required Input, Output Template, Quality Checklist, Example
3. Add an entry to the routing table in `SKILL.md`

### Making It Personal vs. Project-Wide

- **Current location** (`.cursor/skills/`): Shared with anyone who clones this repository
- **Personal**: Move to `~/.cursor/skills/qa-daily-assistant/` to use across all your projects without sharing

## File Structure

```
.cursor/skills/qa-daily-assistant/
  SKILL.md                              # Main skill -- routes requests to prompts
  README.md                             # This file
  bug-ticket-prompt.md                  # Bug report creation
  acceptance-criteria-prompt.md         # AC writing (Given/When/Then)
  test-cases-prompt.md                  # Test case generation + traceability
  regression-tests-prompt.md            # Regression planning + impact analysis
  test-strategy-prompt.md               # Full test strategy document
  exploratory-charter-prompt.md         # Exploratory session charters
  test-summary-report-prompt.md         # Test execution summary reports
  release-risk-assessment-prompt.md     # Release risk scoring + go/no-go
```
