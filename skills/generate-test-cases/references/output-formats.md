# Output Formats

Preserve the same case IDs and meaning across formats. If the user provides an import schema, follow it; otherwise use these defaults.

## Markdown

Use this structure:

```markdown
## Test Suite: <feature>

Source/Test Basis:
- <requirement, design, URL, API spec, bug, or feature note summary>

Assumptions:
- <assumption>

Open Questions:
- <question>

Coverage Summary:
- <coverage area>: <covered / not covered / assumed>

### <Scenario Group>

| ID | Title | Priority | Risk | Tags | Type | Preconditions | Test Data | Steps | Expected Results |
|---|---|---|---|---|---|---|---|---|---|
| TC-001 | ... | P0 | High | smoke;regression | Functional | ... | ... | 1. ...<br>2. ... | 1. ...<br>2. ... |
```

## YAML

Use valid YAML with strings quoted only when needed:

```yaml
test_suite:
  name: Feature name
  source: Requirement, design, URL, API spec, bug, or feature note summary
  assumptions:
    - Assumption text
  open_questions:
    - Question text
  coverage_summary:
    functional: Covered
    negative: Covered
    boundary: Covered where rules are known
    security: Covered where relevant
    accessibility: Covered at smoke level
  test_cases:
    - id: TC-001
      title: Short readable title
      priority: P0
      risk: High
      tags:
        - smoke
        - regression
      type: Functional
      preconditions:
        - Preconditions
      test_data:
        field: value
      steps:
        - action: User action
          expected: Expected result for that action
      final_expected_result: Overall pass condition
      automation_candidate: true
```

## CSV

Use this header exactly unless the user provides an import schema:

```csv
id,title,priority,risk,tags,type,preconditions,test_data,steps,expected_results,automation_candidate
```

CSV rules:

- Quote any field containing commas, quotes, or line breaks.
- Escape quotes inside quoted fields by doubling them.
- Keep `steps` and `expected_results` as numbered text in a single cell.
- Use semicolon-separated tags inside the `tags` cell.
- Do not include Markdown tables inside CSV output.
- Keep booleans as `true` or `false`.

Example row:

```csv
TC-001,"Submit valid change",P0,High,"smoke;regression",Functional,"User has required permission","entity=active; value=valid","1. Open target page; 2. Enter valid change; 3. Submit","1. Page accepts input; 2. Confirmation appears; 3. Audit record is created",true
```

## Field Guidance

- `priority`: Business/testing urgency. Use `priority-risk-model.md`; P0/P1/P2/P3 are local suite planning labels, not universal ISTQB/ISO labels.
- `risk`: Product risk if broken. Use High/Medium/Low based on business impact, user impact, security/compliance/data exposure, likelihood, and recoverability.
- `type`: Functional, Negative, Boundary, Security, Accessibility, API, Integration, Reliability, Usability, Regression.
- `automation_candidate`: true for deterministic, repeatable cases that are good fits for `regression` or `smoke`; false for exploratory, visual judgment-heavy, or environment-dependent cases.
- `tags`: Use stable lowercase tags from the default vocabulary or the user's project taxonomy. Tags describe execution suites and coverage domains, not release impact.

## Tag Rules

Allowed tag categories:

- Execution suites: `smoke`, `regression`, `visual`, `e2e`, `api`, `manual`, `automated`
- Coverage domains: `auth`, `security`, `accessibility`, `validation`, `routing`, `performance`, `reliability`, `mobile`
- Test nature: `negative`, `positive`, `recovery`, `compatibility`

Rules:

- Use 2-5 tags per case.
- Prefer tags that help filtering or execution planning.
- Keep `Priority` and `Risk` separate from tags.
- Use `visual` only for layout, screenshot, responsive, rendering, or visual-regression checks.
- Use `smoke` only for the small set of must-pass cases that prove the core flow is usable.
- Do not tag field names, links, buttons, or one-off implementation details.
- Do not add ad hoc sub-detail tags such as `keyboard`, `labels`, `loading`, `responsive`, or `error-handling`; keep that detail in the title/type/steps.
- Keep tags consistent across Markdown, YAML, and CSV.
