---
name: generate-test-cases
description: Use when the user asks to create, review, prioritize, format, or export QA test cases, E2E test suites or validation coverage.
---

# Generate Test Cases

## Core Workflow

1. Extract the test basis into `Rule`, `Data`, `Constraint`, `Out of Scope`, and `Meta`.
2. Choose the smallest suite shape that gives meaningful confidence.
3. Select test design techniques based on the known rules, data, states, and risks.
4. Use `references/coverage-checklist.md` as the coverage backstop.
5. Use `references/priority-risk-model.md` before assigning priorities or risk.
6. Apply the requested output format and run the quality gate before answering.

## Application Discovery

When the user's input is incomplete, ambiguous, or depends on the current behavior of a runnable application surface, gather evidence from the actual app when feasible.

Prefer browser-level exploration for UI/E2E flows, such as an existing URL, a locally started frontend/backend, or a test environment. Use Playwright CLI or equivalent browser tooling to inspect rendered UI, navigation, validation, loading states, and observable outcomes.

If browser exploration is unavailable or blocked, fall back to static inspection such as HTML, source code, API routes, or requirements. Clearly separate confirmed behavior from assumptions.

## Suite Size Defaults

Unless the user requests a different scope:

- Small feature or story: **6-10** cases.
- Complex workflow, business rules, API behavior, or regression suite: **10-15** cases.
- Exhaustive matrices: only when the user explicitly asks for full combinations.

When the request is E2E-focused, apply these defaults unless the user overrides them:

- Build a compact suite of **4-10** cases total.
- Case mix target: **1 happy path, 2 key negative/validation paths, 1 recovery/resume path**, then add only high-risk extras.
- Cover user-visible business outcomes, not low-level field permutations.
- Prefer cross-page/system transitions and critical checkpoints (auth, submit, payment, confirmation, notification).
- Put highest business-risk path first.

If the user asks for "only E2E", skip unit-like or purely field-level cases and list omitted dimensions in assumptions.

## Test Basis Sanitization

Before derivation, extract the provided context into one of: `Rule`, `Data`, `Constraint`, `Out of Scope`, `Meta`.

- Only `Rule` / `Data` / `Constraint` may produce test conditions.
- `Meta` and `Out of Scope` content must never appear in steps/expected results.
- If classification confidence is low, keep it as an assumption instead of generating a case.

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

Read `references/output-formats.md` before producing YAML, CSV, multiple formats, import-ready output, or an extended Markdown suite with automation fields or coverage summary.

- **Markdown**: Use grouped sections and a readable table. Include notes and assumptions before the case table.
- **YAML**: Use a top-level `test_suite` object and a `test_cases` list. Keep step/action/expected pairs structured.
- **CSV**: Use one row per test case. Put multi-step instructions in numbered text inside the `steps` and `expected_results` columns.

If the user asks for multiple formats, preserve the same IDs, titles, priorities, and meaning across every format.

## Tags

Include tags in generated test cases by default. Use tags for execution suites and coverage domains, not release impact.

- Use this default vocabulary unless the user provides a project taxonomy: `smoke`, `regression`, `visual`, `e2e`, `api`, `manual`, `automated`, `auth`, `security`, `accessibility`, `performance`, `reliability`.
- Keep `Priority` separate from tags: `P0`/`P1` describe release impact; `smoke`/`regression` describe when or why to run the case.
- Prefer 2-5 stable lowercase tags per case. Avoid one-off tags that cannot be reused for filtering.
- Use `visual` only for layout, screenshot, responsive, rendering, or visual-regression checks.
- Use `smoke` only for the small set of must-pass cases that prove the core flow is usable.

## Output Contract (Markdown default)

When output format is Markdown, use this strict shape for consistency:

1. `### Scope` (1-3 bullets)
2. `### Assumptions` (0-5 bullets)
3. `### Test Cases` (single table)
4. `### Open Questions` (0-3 bullets)

Required table columns and order:
`ID | Title | Priority | Risk | Tags | Type | Preconditions | Test Data | Steps | Expected Results`

Do not add extra sections unless requested. Use the extended Markdown format from `references/output-formats.md` when the user asks for automation candidates, coverage summary, import-ready output, or a more complete test plan.

## Quality Bar

Every generated suite must be:

- **Readable**: tester-friendly titles, plain language, no ambiguous "verify it works" expectations.
- **Executable**: concrete preconditions, data, actions, and expected results.
- **Traceable**: include suite-level source/test basis and clear assumptions/open questions.
- **Balanced**: include positive, negative, boundary, permission, and regression cases without padding duplicates.
- **Prioritized**: P0/P1/P2/P3 or Critical/High/Medium/Low, matching the user's convention if provided.
- **Risk-based**: highest-risk business, security, data, compliance, and critical user flows appear first.
- **Honest**: call out missing requirements, assumptions, and questions separately from test cases.
- **Concise**: remove non-test narrative and keep each case focused.

## Quality Gate

Before finalizing, verify:

- Each known rule, behavior, field, role, and state has at least one case.
- Critical flows have positive, negative, and recovery coverage.
- Every validation rule has valid, invalid, and boundary coverage where applicable.
- Identity, access-control, and session features include generic failure messages, session behavior, rate-limit assumptions, and sensitive-data handling when applicable.
- Accessibility checks cover keyboard operation, visible focus, labels, status/error messages, and screen reader-relevant feedback.
- Expected results are observable and specific.
- No case combines unrelated validations that should fail independently.
- No meta/background text appears inside case steps or expected results.
- Step text is atomic and action-only; expected results contain assertions only.
- For E2E requests, suite size and mix follow E2E-First defaults unless overridden.
- Each case has 2-5 stable lowercase tags from the default vocabulary or the user's project taxonomy.
- Tags describe execution suites or coverage domains; `Priority` and `Risk` do not contain tag values such as `smoke`, `regression`, or `visual`.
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
- Treating descriptive/background text as test steps.
- Producing CSV with unescaped commas or line breaks that break import.
