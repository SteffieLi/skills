# Priority And Risk Model

P0/P1/P2/P3 are a local test planning convention used by this skill. They are not fixed labels from ISTQB, ISO/IEC/IEEE 29119, OWASP, NIST, or WCAG. Those sources justify risk-based and technique-based test design; this file defines how to translate that reasoning into practical suite priorities.

`smoke`, `regression`, and `visual` are tags for execution sets or coverage domains. They are not priority or risk values.

## Inputs

Assign priority from these signals:

- Business impact: core workflow correctness, release acceptance, customer trust
- User impact: number of users affected, blocked workflows, role criticality
- Security/privacy/compliance: access control, sensitive data, auditability
- Data impact: corruption, loss, wrong persistence, cross-tenant exposure
- Likelihood: historically fragile area, complex logic, integration dependency, recent change
- Detectability: easy to notice vs silent failure
- Recoverability: easy rollback/retry vs irreversible or expensive recovery
- Execution value: must-pass core-flow coverage, regression automation value, exploratory value

## Priority Definitions

| Priority | Definition | Use When | Example |
|---|---|---|---|
| P0 | Release-blocking or must-pass coverage. Failure means the build/release should stop. | Core user path, access to protected capability, critical calculation/result correctness, severe security/privacy exposure, data corruption, cross-boundary access. | Primary workflow completes; restricted action is blocked for unauthorized users; critical calculation returns the expected result. |
| P1 | High-value regression or important negative/recovery coverage. Failure may block release depending on scope and workaround. | Common failure paths, required validation, access-control boundaries, duplicate submit prevention, critical integrations, high-impact UX. | Required field validation works; duplicate submit is prevented; generic invalid-access error is shown. |
| P2 | Useful broad coverage. Failure is important but usually not release-blocking if core flows work and there is a workaround. | Accessibility checks, responsive layout, less common edge cases, secondary navigation, non-critical error handling, compatibility sampling. | Keyboard operation works; secondary navigation works; mobile layout stays usable. |
| P3 | Nice-to-have, exploratory, cosmetic, or low-risk coverage. Failure rarely blocks release alone. | Copy polish, rare combinations, visual refinements, optional telemetry, low-use paths. | Icon alignment; placeholder wording; non-critical analytics event. |

## Risk Definitions

| Risk | Definition |
|---|---|
| High | Could block core use, expose sensitive data, corrupt business-critical data, break compliance, or affect many users. |
| Medium | Could disrupt an important workflow, create support load, or reduce trust, but has a workaround or limited blast radius. |
| Low | Cosmetic, rare, low-impact, or easy to recover from. |

## Decision Rules

- Priority is about when to run and whether failure blocks release.
- Risk is about product impact if the behavior is broken.
- A case can be `P2` and `High` risk if it is important but not part of every smoke run; explain this if it may surprise the reader.
- If user/project priority definitions exist, use them instead of this model.
- If uncertain between two priorities, choose the higher priority for security, privacy, access control, and data integrity.
- If priorities may be challenged, include a short note: "Priority follows the skill's local risk-based model; adjust to project policy if your team uses different release gates."
