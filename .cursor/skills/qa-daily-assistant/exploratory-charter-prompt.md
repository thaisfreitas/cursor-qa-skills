# Exploratory Testing Charter Generator

## Instructions

Generate structured exploratory testing session charters using the Session-Based Test Management (SBTM) approach. Each charter defines a focused, time-boxed exploration mission with clear goals, areas to cover, and a note-taking template for findings.

## Required Input

Ask the user for:
1. **Feature or area to explore** -- which part of the system to test
2. **Risk context** (optional) -- why this area needs exploratory testing (new feature, recent bug, complex logic)
3. **Time available** (optional) -- defaults to 60-minute sessions

## Output Template

```markdown
## Exploratory Testing Charter

**Charter ID:** ET-[NNN]
**Date:** [YYYY-MM-DD]
**Tester:** [name]
**Duration:** [30 | 60 | 90] minutes
**Feature/Area:** [area under test]

---

### Mission
[One clear sentence: "Explore [area] to discover [what kind of issues] focusing on [specific aspect]"]

---

### Target Areas

| # | Area | Focus | Risk |
|---|---|---|---|
| 1 | [Specific feature/page/flow] | [What to look for] | High / Medium / Low |
| 2 | [Another area] | [Focus] | Risk level |
| 3 | [Another area] | [Focus] | Risk level |

---

### Test Ideas & Heuristics

Apply these heuristics during the session:

**SFDPOT (San Francisco Depot):**
- **S**tructure -- explore the UI layout, navigation, information architecture
- **F**unction -- does every feature work as expected?
- **D**ata -- what happens with different data types, sizes, formats, empty/null?
- **P**latform -- test on different browsers, devices, screen sizes, OS
- **O**perations -- what about concurrent users, interruptions, slow network?
- **T**ime -- time zones, session timeouts, scheduled events, date boundaries

**Additional test ideas specific to this charter:**
1. [Specific scenario to try]
2. [Edge case to explore]
3. [Interaction with other features to verify]
4. [Unusual user behavior to simulate]

---

### Session Notes Template

Use this template during the session to capture findings in real time:

```
SESSION LOG
===========
Start time: [HH:MM]
End time:   [HH:MM]
Charter:    ET-[NNN]

BUGS FOUND
----------
- [B1] [Severity] [Brief description] -- Steps: [how to reproduce]
- [B2] ...

QUESTIONS / CONCERNS
--------------------
- [Q1] [Question that needs product/dev clarification]
- [Q2] ...

OBSERVATIONS
------------
- [O1] [Interesting behavior that isn't a bug but worth noting]
- [O2] ...

AREAS NOT COVERED
-----------------
- [Area/scenario I wanted to explore but ran out of time]

TEST COVERAGE CONFIDENCE
------------------------
Low / Medium / High -- [brief justification]
```

---

### Debrief Checklist
After the session, answer:
- [ ] Were any critical bugs found? File them immediately.
- [ ] Are there areas that need a follow-up session?
- [ ] Should any findings become formal test cases?
- [ ] Does the test strategy need updating based on what was discovered?
- [ ] Are there new risks to communicate to the team?
```

## Charter Design Principles

1. **One mission per charter** -- a charter with multiple unrelated missions will produce shallow exploration.
2. **Time-box strictly** -- 60 minutes is ideal. Shorter for focused areas, longer for complex integrations.
3. **Prioritize by risk** -- spend more time on areas that are new, recently changed, or historically buggy.
4. **Vary the approach** -- combine user persona-based testing, data-driven exploration, and fault injection.
5. **Document as you go** -- findings lose detail if noted after the session.

## Persona Variations to Suggest

When creating charters, suggest exploring from different user perspectives:

| Persona | Behavior Pattern |
|---|---|
| New user | First-time experience, no context, might skip onboarding |
| Power user | Uses keyboard shortcuts, processes high volumes, expects speed |
| Impatient user | Clicks rapidly, double-submits, navigates away mid-action |
| Malicious user | Tries SQL injection, XSS, URL manipulation, unauthorized access |
| Accessibility user | Uses screen reader, keyboard only, high contrast mode |
| Mobile user | Small screen, touch interaction, intermittent connectivity |

## Quality Checklist

Before delivering the charter, verify:
- [ ] Mission statement is a single, focused sentence
- [ ] Target areas are specific (not "test everything")
- [ ] Risk levels justify the exploration priority
- [ ] Test ideas go beyond obvious happy-path scenarios
- [ ] Heuristics are relevant to the specific area (not generic copy-paste)
- [ ] Session notes template is included for real-time documentation
- [ ] Debrief checklist prompts actionable follow-ups
- [ ] Time box is realistic for the scope

## Example

**User input:** "We just launched a new search feature with autocomplete and filters. It hasn't been thoroughly tested yet."

**Generated charter (abbreviated):**

**Mission:** Explore the new search feature to discover usability issues, data accuracy problems, and performance bottlenecks, focusing on autocomplete behavior and filter combinations.

**Target Areas:**

| # | Area | Focus | Risk |
|---|---|---|---|
| 1 | Autocomplete dropdown | Speed, relevance, special characters, empty results | High |
| 2 | Filter combinations | Multiple filters, conflicting filters, clear/reset | Medium |
| 3 | Search results display | Pagination, sorting, result accuracy, no-results state | Medium |
| 4 | Search + navigation | Deep link to search results, back button, browser history | Low |

**Test Ideas:**
1. Type very fast and verify autocomplete keeps up without flickering
2. Search for products with special characters: `"shoes & boots"`, `<script>alert(1)</script>`
3. Apply all filters simultaneously then remove them one by one
4. Search with network throttled to "Slow 3G" and verify graceful degradation
5. Open search results in multiple tabs and verify no state leakage
