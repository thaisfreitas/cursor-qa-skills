# cursor-qa-skills

A portable collection of Cursor Agent Skills for QA engineers. Drop them into any project and get AI-powered QA assistance directly inside Cursor IDE — no setup, no API keys, no extra tooling.

## What's inside

| Skill | Location | What it does |
|---|---|---|
| **QA Daily Assistant** | `.cursor/skills/qa-daily-assistant/` | Creates bug tickets, acceptance criteria, test cases, regression plans, test strategies, exploratory charters, test reports, and release risk assessments |
| **Playwright E2E** | `.cursor/rules/playwright-e2e/` | Guides the AI to write Playwright E2E tests using Page Object Model, fixtures, and best practices |
| **Playwright API** | `.cursor/rules/playwright-api/` | Guides the AI to write Playwright API tests using `APIRequestContext`, typed clients, and fixtures |

---

## How to install in any project

### Option 1 — Copy into your project (recommended for teams)

```bash
# Clone this repo
git clone https://github.com/thaisfreitas/cursor-qa-skills.git

# Copy the .cursor folder into your project root
cp -r cursor-qa-skills/.cursor /path/to/your-project/
```

The skills are now available to everyone who opens the project in Cursor.

### Option 2 — Install globally (for personal use across all projects)

```bash
# Clone this repo
git clone https://github.com/thaisfreitas/cursor-qa-skills.git

# Copy skills to your global Cursor folder
cp -r cursor-qa-skills/.cursor/skills/* ~/.cursor/skills/
cp -r cursor-qa-skills/.cursor/rules/* ~/.cursor/rules/
```

The skills will be available in every project you open in Cursor, without needing to copy files per project.

### Option 3 — Git submodule (for teams that want to track updates)

```bash
git submodule add https://github.com/thaisfreitas/cursor-qa-skills.git .cursor-qa-skills
cp -r .cursor-qa-skills/.cursor .
```

---

## Usage

Open Cursor chat and describe what you need. The agent automatically picks the right skill.

### QA Daily Assistant examples

```
"Create a bug ticket: when I click Export PDF on the dashboard, the file downloads empty. Happens on Chrome and Firefox."

"Write acceptance criteria for: As a user, I want to reset my password via email."

"Generate test cases for the login feature. Here are the ACs: [paste ACs]"

"Create a regression test plan. We refactored the authentication module to use OAuth2."

"Write a test strategy for our project: React + Node.js SaaS, team of 6 devs, 2 QA, weekly deploys."

"Create an exploratory testing charter for the new notification settings page."

"Write a test summary report for Sprint 23: 200 cases, 185 passed, 10 failed, 5 blocked."

"Assess the release risk for v5.0: new payment flow, DB migration, 3 open major bugs."
```

### Playwright E2E examples

```
"Write Playwright E2E tests for the login page using Page Object Model."

"Create a fixture for authenticated users in Playwright."

"Write a Playwright test that mocks the /api/products endpoint."
```

### Playwright API examples

```
"Write Playwright API tests for the POST /users endpoint."

"Create a typed API client for the products service using Playwright APIRequestContext."

"Write tests for authentication — valid login, invalid credentials, and protected endpoints."
```

---

## Skill details

### QA Daily Assistant

8 activities, each with a dedicated prompt file:

| Activity | Trigger keywords | Prompt file |
|---|---|---|
| Bug Ticket | bug, defect, issue, bug report | `bug-ticket-prompt.md` |
| Acceptance Criteria | acceptance criteria, AC, given/when/then | `acceptance-criteria-prompt.md` |
| Test Cases | test case, test scenario, test steps | `test-cases-prompt.md` |
| Regression Tests | regression, regression suite, impact analysis | `regression-tests-prompt.md` |
| Test Strategy | test strategy, test approach, test plan | `test-strategy-prompt.md` |
| Exploratory Charter | exploratory, charter, exploration session | `exploratory-charter-prompt.md` |
| Test Summary Report | test report, test summary, execution report | `test-summary-report-prompt.md` |
| Release Risk Assessment | release risk, go/no-go, risk assessment | `release-risk-assessment-prompt.md` |

### Playwright Skills

Both Playwright skills (`playwright-e2e` and `playwright-api`) live in `.cursor/rules/` and are automatically applied when you ask the agent to write, review, or debug Playwright tests. They enforce:

- Page Object Model for E2E tests
- Typed API clients for API tests
- Custom fixtures for shared setup
- Best practices and anti-patterns

---

## Customising

Every prompt is a plain `.md` file — edit them to match your team's conventions:

- **Bug ticket fields**: Add or remove fields to match your Jira/Linear setup
- **Severity levels**: Adjust to match your team's classification
- **AC format**: Switch from Given/When/Then to another format
- **Test case template**: Add columns like "Automation Status" or "Test Environment"

---

## Repository structure

```
cursor-qa-skills/
  .cursor/
    skills/
      qa-daily-assistant/
        SKILL.md                          # Main skill router
        README.md                         # Usage guide with examples
        bug-ticket-prompt.md
        acceptance-criteria-prompt.md
        test-cases-prompt.md
        regression-tests-prompt.md
        test-strategy-prompt.md
        exploratory-charter-prompt.md
        test-summary-report-prompt.md
        release-risk-assessment-prompt.md
    rules/
      playwright-e2e/
        SKILL.md                          # Playwright E2E patterns + POM
      playwright-api/
        SKILL.md                          # Playwright API testing patterns
  README.md
```

---

## License

MIT
