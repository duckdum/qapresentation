# QA Automation Agents
## Automating Release Communications, Code Reviews, and Test Planning

---

# Slide 1: Problem Statement

## Current Challenges

**Release Communications**
- Manual, inconsistent release notes
- PRs listed without context or grouping
- Duplicates and missing information
- No automated notifications for release state changes

**Code Reviews (Playwright)**
- Inconsistent review quality
- Best practices not enforced systematically
- Naming conventions drift over time
- Manual effort for every PR

**Test Planning**
- Ad-hoc test plan creation
- No automatic Qase case linking
- Context scattered across PR, Asana, and docs
- Time-consuming manual process

---

# Slide 2: Solution Overview

## Three-Agent Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      SLACK CHATBOT (Hub)                        │
│                                                                 │
│  Commands:                                                      │
│  • /qa release summarize <PR>                                   │
│  • /qa release post-results <release-id> <links>                │
│  • /qa test plan <PR|Asana link>                                │
└──────────────────┬────────────────────────┬─────────────────────┘
                   │                        │
         ┌─────────▼─────────┐    ┌─────────▼─────────┐
         │  RELEASE AGENT    │    │  TESTING AGENT    │
         │                   │    │                   │
         │ Sources:          │    │ Sources:          │
         │ • GitHub PRs      │    │ • GitHub PRs      │
         │ • Asana tasks     │    │ • Asana tasks     │
         │                   │    │ • Qase            │
         │ Outputs:          │    │                   │
         │ • Release summary │    │ Outputs:          │
         │ • Issue alerts    │    │ • Test plans      │
         │ • Test results    │    │ • Code reviews    │
         │ • Deploy status   │    │ • Qase mapping    │
         └───────────────────┘    └───────────────────┘
```

**Outcome:** Unified Slack interface for all QA automation needs

---

# Slide 3: Release Agent - Overview

## Purpose
Automates and improves release communications, driven by GitHub and Asana events, with interactive Slack control.

## Data Sources
| Source | Information Extracted |
|--------|----------------------|
| GitHub | PR titles, descriptions, labels, authors, files changed |
| Asana | Release task state, linked issues, custom fields |
| CI/CD | Test results, pass rates, failure details |

## Output Channel
`#dev-release-mgmt` on Slack

---

# Slide 4: Release Agent - Capability 1

## Improved GitHub Action Messages

### Current Problems
- PRs listed in random order
- No grouping by area or type
- Duplicates appear
- Missing PR context and links

### Improvements
- **Group PRs** by label, area, or author
- **Include PR links** with titles and short summaries
- **Remove duplicates** automatically
- **Consistent formatting** for readability

### Example Output
```
## Release v2.5.0

### Features
- [#1234] Add payment retry logic - @alice
- [#1235] New onboarding flow - @bob

### Bug Fixes
- [#1240] Fix checkout crash on iOS - @charlie
- [#1241] Resolve login timeout issue - @alice

### Backend Changes
- [#1250] Database migration for user preferences - @dave
```

---

# Slide 5: Release Agent - Capability 2

## Release PR Summarization

### Slack Command
```
/qa release summarize <release PR URL>
```

### Output Format
| Section | Content |
|---------|---------|
| **Overview** | One paragraph summary of the release |
| **Notable Changes** | Bullet list of key changes |
| **Risk Areas** | Known risks based on touched areas |
| **Callouts Needed** | Teams to notify (backend, mobile, etc.) |

### Example Output
```
📦 Release v2.5.0 Summary

This release focuses on payment infrastructure improvements
and fixes several critical mobile bugs affecting checkout.

Notable Changes:
• Payment retry logic with exponential backoff
• New user onboarding flow (A/B test ready)
• iOS checkout crash fix affecting 2% of users

Risk Areas:
⚠️ Payment service - core transaction flow modified
⚠️ Database - migration required for user preferences

Callouts Needed:
📱 Mobile team - iOS changes require smoke test
💳 Payments team - verify retry behavior in staging
```

---

# Slide 6: Release Agent - Capability 3

## Asana-Driven Notifications

### Trigger: Release Task State Changes
When release task moves to specific states, bot posts automatically.

| Asana State | Slack Notification |
|-------------|-------------------|
| "Ready to Deploy" | 🚀 Release X is ready for deployment |
| "Completed" | ✅ Release X deployment completed |
| "Apps Published" | 📱 Apps for Release X are live |

### Trigger: New Issue Added to Release
When a new issue is linked to the release board:

```
🐛 New Issue Added to Release v2.5.0

Issue: Checkout fails for guest users
Possible Introducing PR: #1234 (Payment retry logic)
Severity: High
Assigned: @charlie

[View in Asana] [View PR]
```

**Prerequisite:** Create a dedicated Release Board in Asana with custom fields for PR linking.

---

# Slide 7: Release Agent - Capability 4

## Automation Results Digest

### Slack Command
```
/qa release post-results <release-id> <test-results-links...>
```

### Bot Formats and Posts
| Field | Description |
|-------|-------------|
| Suite Name | E.g., "Regression Suite", "Smoke Tests" |
| Pass Rate | Percentage with visual indicator |
| Total/Passed/Failed | Count breakdown |
| Key Failing Areas | Grouped failure categories |
| Links | Direct links to detailed results |

### Example Output
```
🧪 Test Results: Release v2.5.0

Regression Suite
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Pass Rate: 94.2% (847/899)
❌ Failed: 52 tests

Key Failing Areas:
• Payments (23 failures) - likely flaky
• Checkout (18 failures) - needs investigation
• Login (11 failures) - known issue #456

[View Full Report] [View Failures Only]
```

---

# Slide 8: Release Agent - Capability 5

## CI Analytics Integration (Investigation)

### Question
Can/should we include CI analytics in the Slack chatbot?

### Potential Features
- Build success/failure trends
- Flaky test identification
- Average build times
- Deployment frequency metrics

### Investigation Items
- [ ] Evaluate data sources (GitHub Actions, CI platform APIs)
- [ ] Assess token consumption for analytics queries
- [ ] Define useful metrics for the team
- [ ] Prototype basic analytics command

---

# Slide 9: Code Review Agent - Overview

## Purpose
Create a code review agent focused on the Playwright test suite that reviews PR diffs and reports violations of documented conventions.

## Scope
- **Only evaluates** changes under `playwright/**`
- **Deterministic findings** with file paths and line references
- **No guessing** - every finding maps to a documented rule

## Key Principle
> "Every finding must reference a specific rule from the documentation"

---

# Slide 10: Code Review Agent - Rule Set

## Best Practices (AGENT_RULES.md)

### Playwright Patterns
| Rule | Description |
|------|-------------|
| Test Isolation | Each test must be independent |
| Fixtures Usage | Use fixtures for setup/teardown |
| Auto-waiting | Prefer auto-waiting over manual waits |
| Flake Prevention | No arbitrary timeouts, use proper assertions |

### Selector Strategy
| Preferred | Avoid |
|-----------|-------|
| `getByRole()` | Complex CSS selectors |
| `getByTestId()` | XPath expressions |
| `getByText()` | Brittle class-based selectors |

### TypeScript Best Practices
- Proper typing (no unsafe `any` unless justified)
- Correct async/await patterns
- Proper error handling

### ESLint Compliance
- Consistent imports
- No unused variables
- Proper promise handling

---

# Slide 11: Code Review Agent - Naming Conventions

## Enforced Conventions (CONVENTIONS.md)

### Test Files
```
Pattern: <feature>.<type>.spec.ts

Examples:
✅ checkout.e2e.spec.ts
✅ login.smoke.spec.ts
✅ payment.regression.spec.ts

❌ testCheckout.ts
❌ checkout-tests.spec.ts
```

### Page Objects
```
Pattern: <PageName>Page.ts

Examples:
✅ CheckoutPage.ts
✅ LoginPage.ts
✅ UserSettingsPage.ts

❌ checkout-page.ts
❌ CheckoutPO.ts
```

### Required Page Object Structure
```typescript
export class CheckoutPage {
  constructor(private page: Page) {}

  // Locators as readonly properties
  readonly submitButton = this.page.getByRole('button', { name: 'Submit' });

  // Actions as methods
  async fillShippingAddress(address: Address) { ... }
}
```

---

# Slide 12: Code Review Agent - GitHub Action

## Workflow Configuration

```yaml
name: Playwright Code Review

on:
  pull_request:
    paths:
      - 'playwright/**'

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Playwright Code Review Agent
        uses: ./actions/playwright-review
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Post Review Comments
        # Agent posts findings as PR review comments
```

## Behavior
- Triggers automatically on PR open/update
- Only runs when `playwright/**` files change
- Posts review comments with line-specific feedback
- References rule documentation in each comment

---

# Slide 13: Code Review Agent - Example Output

## PR Review Comment Example

```markdown
### 🔍 Playwright Code Review

Found 3 issues in this PR:

---

**playwright/tests/checkout.spec.ts:45**
❌ Rule Violation: `selector-strategy`

Using CSS selector `.btn-primary` instead of role-based selector.

Suggested fix:
- await page.click('.btn-primary');
+ await page.getByRole('button', { name: 'Continue' }).click();

📖 Reference: AGENT_RULES.md#selector-strategy

---

**playwright/pages/CheckoutPage.ts:1**
❌ Rule Violation: `page-object-naming`

File should follow pattern: `<Name>Page.ts`
Current: `CheckoutPage.ts` ✅ (This one passes)

---

**playwright/tests/login.spec.ts:23**
⚠️ Warning: `manual-wait`

Using `page.waitForTimeout(2000)` - prefer auto-waiting assertions.

📖 Reference: AGENT_RULES.md#flake-prevention
```

---

# Slide 14: Test Plan Agent - Overview

## Purpose
Given a PR link or Asana task link, generates a detailed, actionable test plan with references and Qase mapping.

## Input Sources
| Input Type | Information Extracted |
|------------|----------------------|
| PR URL | Title, description, labels, files changed, commits |
| Asana Task | Title, description, subtasks, linked PRs, custom fields |
| Plain Text | Direct request for test plan |

## Output
Structured test plan with risk assessment and Qase integration

---

# Slide 15: Test Plan Agent - Context Gathering

## Step 1: Input Parsing

### PR Metadata Resolution
```
PR #1234: Add payment retry logic

Files Changed:
- src/services/payment.ts
- src/api/checkout.ts
- tests/payment.test.ts

Labels: payments, backend, high-priority
Author: @alice
```

### Asana Task Resolution
```
Task: Implement payment retry

Description: Add retry logic with exponential backoff...
Subtasks:
- [ ] Backend implementation
- [ ] Update API docs
- [x] Write unit tests

Linked PR: #1234
Custom Fields:
- Component: Payments
- Priority: High
```

### Impacted Areas Detection
Based on files changed + labels + components:
- **Payment Service** (core business logic)
- **Checkout Flow** (API changes)
- **Error Handling** (new retry behavior)

---

# Slide 16: Test Plan Agent - Output Format

## Test Plan Template

```markdown
# Test Plan: Payment Retry Logic (#1234)

## Summary of Change
Implements retry logic for failed payment transactions with
exponential backoff (3 attempts, 1s/2s/4s delays).

## Risk Areas
| Area | Risk Level | Reason |
|------|-----------|--------|
| Payment Processing | 🔴 High | Core transaction flow modified |
| Checkout UX | 🟡 Medium | Error messages may change |
| Performance | 🟢 Low | Retry delays are bounded |

## Suggested Manual Checks
- [ ] Verify retry triggers on transient failures
- [ ] Confirm no retry on permanent failures (invalid card)
- [ ] Check error messages display correctly
- [ ] Validate timeout behavior after max retries
- [ ] Test concurrent payment attempts

## Existing Automation Coverage
- ✅ payment.retry.spec.ts - basic retry flow
- ✅ checkout.e2e.spec.ts - end-to-end checkout
- ⚠️ No coverage for concurrent payments

## Links
- PR: github.com/org/repo/pull/1234
- Asana: app.asana.com/task/5678
- Qase: See linked cases below
```

---

# Slide 17: Test Plan Agent - Qase Integration

## Qase Linking Strategy

### Finding Relevant Cases

| Method | Description | Reliability |
|--------|-------------|-------------|
| Explicit IDs | Case IDs mentioned in PR/Asana text | ✅ High |
| Component Tags | Map repo paths to Qase components | ✅ High |
| Keyword Search | Search by feature keywords | ⚠️ Medium (can be noisy) |

### Output Format
```markdown
## Qase Cases

### Found Cases (5)
| Case ID | Title | Suite |
|---------|-------|-------|
| QA-123 | Payment retry on timeout | Payments |
| QA-124 | Payment failure handling | Payments |
| QA-125 | Checkout error display | Checkout |
| QA-201 | E2E checkout flow | E2E |
| QA-202 | Payment edge cases | Payments |

### Missing Coverage Suggestions
Based on the changes, consider creating:

| Suggested Title | Reason |
|----------------|--------|
| Payment retry with exponential backoff | New feature not covered |
| Concurrent payment retry behavior | Edge case identified |
| Max retry limit validation | Boundary condition |
```

---

# Slide 18: Test Plan Agent - Slack Interaction

## Commands

### Generate Test Plan
```
/qa test plan <PR URL or Asana link>
```

### Follow-up in Thread
```
User: /qa test plan github.com/org/repo/pull/1234

Bot: [Posts test plan]

User: expand on payment edge cases

Bot: [Posts detailed edge cases for payments]
```

### Export for Asana
```
User: export as checklist

Bot:
Here's a pasteable checklist for Asana:

- [ ] Verify retry triggers on transient failures
- [ ] Confirm no retry on permanent failures
- [ ] Check error messages display correctly
- [ ] Validate timeout behavior after max retries
- [ ] Test concurrent payment attempts
- [ ] Run Qase cases: QA-123, QA-124, QA-125
```

---

# Slide 19: Test Plan Agent - Web Execution Investigation

## Investigation Task: Execute Tests on Web

### Scope
Evaluate feasibility of running Playwright tests against web via the agent.

### Options to Evaluate
| Option | Description |
|--------|-------------|
| CI Runner | Playwright in GitHub Actions with browser |
| Controlled Runner | Dedicated test execution environment |
| Local Execution | Run on developer machine with data seeding |

### Deliverable: Recommendation Document

```markdown
# Web Test Execution Feasibility

## Feasibility: Yes / No / Partial

## Security Concerns
- [ ] Credential handling
- [ ] Test data isolation
- [ ] Environment access

## Cost & Maintenance
- Infrastructure costs
- Maintenance overhead
- Token consumption

## Minimal Pilot Scope (if "Yes")
- Smoke test suite only
- Non-production environment
- Limited to specific components
```

---

# Slide 20: Summary - Agent Capabilities

## At a Glance

| Agent | Triggers | Key Outputs |
|-------|----------|-------------|
| **Release Agent** | GitHub events, Asana state changes, Slack commands | Grouped PR summaries, deployment notifications, test result digests |
| **Code Review Agent** | PR changes to `playwright/**` | Automated rule-based reviews, naming convention enforcement |
| **Test Plan Agent** | Slack command with PR/Asana link | Actionable test plans, Qase mapping, risk analysis |

## Integration Points

```
GitHub ──────┬──────► Release Agent ──────┐
             │                            │
Asana ───────┼──────► Test Plan Agent ────┼──► Slack (#dev-release-mgmt)
             │                            │
Qase ────────┴──────► Code Review Agent ──┘
```

---

# Slide 21: Next Steps

## Phase 1: Foundation
- [ ] Set up Slack bot infrastructure
- [ ] Create Release Board in Asana
- [ ] Document AGENT_RULES.md and CONVENTIONS.md

## Phase 2: Release Agent
- [ ] Improve GitHub Action message quality
- [ ] Implement release summarization command
- [ ] Add Asana webhook integration

## Phase 3: Code Review Agent
- [ ] Implement rule-based review logic
- [ ] Create GitHub Action workflow
- [ ] Test with sample PRs

## Phase 4: Test Plan Agent
- [ ] Build context gathering from PR/Asana
- [ ] Implement Qase API integration
- [ ] Add Slack command interface

## Phase 5: Investigation
- [ ] Web test execution feasibility study
- [ ] CI analytics integration assessment

---

# Questions?

## Contact
[Your contact information]

## Resources
- AGENT_RULES.md - Playwright best practices
- CONVENTIONS.md - Naming conventions
- Slack: #dev-release-mgmt
