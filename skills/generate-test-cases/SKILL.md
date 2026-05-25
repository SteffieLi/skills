---
name: generate-test-cases
description: Use when designing or generating comprehensive QA test cases, test scenarios, acceptance tests, regression suites, or test data from requirements, user stories, designs, APIs, bug reports, or feature notes, especially when the user wants readable output in Markdown, YAML, or CSV.
---

# Generate Test Cases

## Overview

Create comprehensive, readable QA test cases that are easy to execute, automate, and import into a test management system. Use risk-based coverage and established test design techniques; optimize for traceability and clear expected results over raw volume.

## Workflow

1. Identify the target under test: feature, requirement, screen, API, workflow, bug fix, integration, or regression area.
2. Extract test basis: explicit rules, acceptance criteria, roles, permissions, data states, constraints, dependencies, success criteria, and non-functional expectations.
3. Derive comprehensive test conditions before cases. Cover happy paths, alternatives, validation, boundaries, negative paths, permissions, states, integrations, security, accessibility, reliability, localization, compatibility, and regression impact.
4. Read `references/coverage-checklist.md` and apply all relevant coverage dimensions. Omit only items that are clearly out of scope or unsupported by the test basis, and list important omissions as assumptions/open questions.
5. Read `references/priority-risk-model.md` before assigning P0/P1/P2/P3 or High/Medium/Low risk.
6. Use the test design techniques below internally to derive strong coverage.
7. Group cases by scenario or capability so a tester can scan the suite quickly.
8. Generate cases with stable IDs, priority, type, risk, preconditions, test data, steps, expected results, tags, and automation suitability.
9. Run `references/quality-gate.md` before final output. Remove duplicates, split overloaded cases, and call out assumptions and open questions.
10. Output in the requested format. Default to Markdown when no format is specified.

## Test Design

Use the smallest set of cases that gives meaningful confidence. Apply these techniques deliberately:

| Technique | Use For |
|---|---|
| Equivalence partitioning | Valid/invalid input classes, roles, file types, status values, API parameter classes |
| Boundary value analysis | Numeric, date, time, length, quota, pagination, retry, lockout, and threshold rules |
| Decision table testing | Business rules with multiple conditions and different outcomes |
| State transition testing | Session flows, approvals, lifecycle status, retry/cancel/submit workflows |
| Use-case/scenario testing | End-to-end user journeys and cross-system business flows |
| Pairwise/combinatorial testing | Browser/device/role/config matrices when exhaustive testing is wasteful |
| Error guessing and exploratory charters | Likely human mistakes, stale data, interruptions, network failures, and historical bug patterns |
| Security and abuse testing | Identity, access control, session handling, injection, sensitive data, and rate limiting |
| Accessibility testing | Keyboard, focus, labels, status messages, contrast, screen reader behavior |

Read `references/authoritative-methods.md` when the user asks for authoritative methods, security or access-control testing, or accessibility.

Always use `references/coverage-checklist.md` as the coverage backstop.

Always use `references/priority-risk-model.md` before assigning P0/P1/P2/P3 or High/Medium/Low risk.

## Output Formats

Read `references/output-formats.md` before producing YAML or CSV, or when the user asks for multiple formats or import-ready output.

- **Markdown**: Use grouped sections and a readable table. Include notes and assumptions before the case table.
- **YAML**: Use a top-level `test_suite` object and a `test_cases` list. Keep step/action/expected pairs structured.
- **CSV**: Use one row per test case. Put multi-step instructions in numbered text inside the `steps` and `expected_results` columns.

If the user asks for multiple formats, preserve the same IDs, titles, priorities, and meaning across every format.

## Quality Bar

Every generated suite must be:

- **Readable**: tester-friendly titles, plain language, no ambiguous "verify it works" expectations.
- **Executable**: concrete preconditions, data, actions, and expected results.
- **Traceable**: include suite-level source/test basis and clear assumptions/open questions.
- **Balanced**: include positive, negative, boundary, permission, and regression cases without padding duplicates.
- **Prioritized**: P0/P1/P2/P3 or Critical/High/Medium/Low, matching the user's convention if provided.
- **Risk-based**: highest-risk business, security, data, compliance, and critical user flows appear first.
- **Honest**: call out missing requirements, assumptions, and questions separately from test cases.

## Quality Gate

Before finalizing, verify:

- Each known rule, behavior, field, role, and state has at least one case.
- Critical flows have positive, negative, and recovery coverage.
- Every validation rule has valid, invalid, and boundary coverage where applicable.
- Identity, access-control, and session features include generic failure messages, session behavior, rate-limit assumptions, and sensitive-data handling when applicable.
- Accessibility checks cover keyboard operation, visible focus, labels, status/error messages, and screen reader-relevant feedback.
- Expected results are observable and specific.
- No case combines unrelated validations that should fail independently.
- YAML is valid and CSV is import-safe.

## Case ID Convention

Use `TC-001`, `TC-002`, etc. unless a project prefix is known. Preserve stable IDs across multiple formats in the same answer.

## Clarifying Questions

Ask at most three concise questions only when missing context would materially change the suite, such as role model, platform, compliance domain, or exact output target. If reasonable assumptions are possible, proceed and list them.

## Common Mistakes

- Generating only happy paths.
- Hiding expected results inside steps.
- Creating many duplicate low-value cases instead of a compact risk-based suite.
- Omitting required data state, user role, or environment.
- Mixing multiple unrelated validations into one case.
- Producing CSV with unescaped commas or line breaks that break import.
