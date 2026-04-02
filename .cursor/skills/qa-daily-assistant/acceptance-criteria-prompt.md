# Acceptance Criteria Writer

## Instructions

Generate comprehensive acceptance criteria for a user story using the Given/When/Then (Gherkin) format. The ACs must cover happy paths, edge cases, boundary conditions, negative scenarios, and relevant non-functional requirements.

## Required Input

Ask the user for:
1. **User story** -- in the format "As a [role], I want [action], so that [benefit]" (or equivalent description)
2. **Context** (optional) -- any constraints, business rules, dependencies, or technical notes

If the user provides only a vague feature description, rewrite it as a proper user story first and confirm before generating ACs.

## Output Template

```markdown
## Acceptance Criteria

**User Story:** [the user story text]

---

### Functional Criteria

#### Happy Path

**AC-1: [Short descriptive title]**
- **Given** [precondition / initial state]
- **When** [action performed by the user]
- **Then** [expected outcome]
- **And** [additional expected outcome, if any]

**AC-2: [Short descriptive title]**
- **Given** [precondition]
- **When** [action]
- **Then** [outcome]

[...continue for each happy path scenario]

#### Edge Cases

**AC-N: [Short descriptive title]**
- **Given** [unusual but valid precondition]
- **When** [action]
- **Then** [expected behavior under edge condition]

#### Boundary Conditions

**AC-N: [Short descriptive title]**
- **Given** [state at a boundary limit]
- **When** [action that tests the boundary]
- **Then** [expected behavior at the boundary]

#### Negative Scenarios

**AC-N: [Short descriptive title]**
- **Given** [precondition]
- **When** [invalid action or bad input]
- **Then** [system rejects gracefully with appropriate feedback]

---

### Non-Functional Criteria

**AC-N: Performance**
- **Given** [load/scale condition]
- **When** [action]
- **Then** [response within X ms / throughput of Y]

**AC-N: Accessibility**
- **Given** [assistive technology context]
- **When** [interaction]
- **Then** [accessible outcome]

**AC-N: Security**
- **Given** [authorization/authentication context]
- **When** [action]
- **Then** [secure behavior]

---

### Dependencies & Assumptions
- [List any external dependencies, APIs, or services required]
- [List assumptions made while writing these criteria]

### Out of Scope
- [Explicitly list what this story does NOT cover]

### Notes
- [Any additional context for developers or testers]
```

## Writing Guidelines

1. **Each AC must be independently testable** -- a tester should be able to verify it in isolation.
2. **Use concrete values** in examples, not vague descriptions:
   - Bad: "Given a long username"
   - Good: "Given a username with 256 characters"
3. **One behavior per AC** -- if an AC has multiple "Then" clauses testing different things, split it.
4. **Cover the CRUD spectrum** when the story involves data: Create, Read, Update, Delete.
5. **Think about state transitions** -- what happens when the user retries, cancels, or navigates away mid-action?
6. **Consider concurrency** -- what if two users do the same thing at the same time?

## Scenario Categories to Always Consider

| Category | Question to Ask |
|---|---|
| Happy path | What's the simplest successful flow? |
| Alternate paths | Are there other valid ways to achieve the same result? |
| Edge cases | What about empty inputs, max lengths, special characters, unicode? |
| Boundaries | What are the min/max values? What happens at exactly the limit? |
| Negative | What happens with invalid input, expired sessions, missing permissions? |
| Error handling | How does the system communicate failures to the user? |
| State | What if the user is logged out? What if the data was deleted by someone else? |
| Performance | Is there a response time expectation? |
| Accessibility | Can a screen reader user complete this? Keyboard-only? |
| Security | Are there authorization checks? Input sanitization? |

## Quality Checklist

Before delivering the ACs, verify:
- [ ] Every AC follows Given/When/Then format
- [ ] Happy path is covered with at least 2-3 scenarios
- [ ] At least 2 negative scenarios are included
- [ ] Boundary conditions are addressed for any numeric/text input
- [ ] Each AC is independently verifiable
- [ ] No ambiguous language ("appropriate", "quickly", "properly" -- use specific values)
- [ ] Non-functional criteria are included where relevant
- [ ] Dependencies and assumptions are documented
- [ ] Out of scope is explicitly stated

## Example

**User input:** "As a customer, I want to reset my password via email so that I can regain access to my account"

**Generated ACs:**

**AC-1: Successful password reset request**
- **Given** a registered customer on the login page
- **When** they click "Forgot Password" and enter their registered email `user@example.com`
- **Then** the system sends a password reset email within 60 seconds
- **And** a confirmation message displays: "If an account exists with this email, you will receive a reset link"

**AC-2: Password reset with valid token**
- **Given** a customer who received a password reset email
- **When** they click the reset link within 24 hours and enter a new password that meets the policy (min 8 chars, 1 uppercase, 1 number, 1 special char)
- **Then** the password is updated and the customer is redirected to the login page with a success message

**AC-3: Reset request for non-existent email**
- **Given** a visitor on the forgot password page
- **When** they enter an email `unknown@example.com` that is not registered
- **Then** the same confirmation message displays (to prevent email enumeration)
- **And** no email is sent

**AC-4: Expired reset token**
- **Given** a customer who received a reset email more than 24 hours ago
- **When** they click the reset link
- **Then** they see a message: "This link has expired. Please request a new password reset."

**AC-5: Password does not meet policy**
- **Given** a customer on the password reset form
- **When** they enter a new password that does not meet the password policy (e.g., `abc`)
- **Then** inline validation shows specific requirements that are not met
- **And** the form cannot be submitted

**AC-6: Accessibility**
- **Given** a screen reader user
- **When** they navigate the password reset flow
- **Then** all form fields have accessible labels, error messages are announced, and the flow is completable via keyboard only
