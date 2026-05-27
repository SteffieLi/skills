# Authoritative Methods

Use this reference to ground generated cases in recognized test design practice. Do not over-explain the standards in the final answer; apply them.

## Primary Sources

- ISTQB CTFL v4.0.1: test techniques support test analysis and design, and are classified as black-box, white-box, and experience-based. Use as the default vocabulary for equivalence partitioning, boundary value analysis, decision table testing, state transition testing, and exploratory/error-guessing coverage. Source: https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf
- ISO/IEC/IEEE 29119 series: internationally agreed software testing standards. Part 4 defines test design techniques. Use as the standards anchor for systematic test design and documentation. Sources: https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html and https://www.iso.org/standard/79430.html
- ISO/IEC 25010: product quality model. Use to derive non-functional coverage such as reliability, usability, security, compatibility, performance, maintainability, and portability. Source: https://www.iso.org/standard/78176.html
- OWASP WSTG and ASVS: use for web application security, access-control, and identity-related coverage. Sources: https://owasp.org/www-project-web-security-testing-guide/ and https://owasp.org/www-project-application-security-verification-standard/
- NIST SP 800-63B: use for digital identity, credential lifecycle, and session assurance expectations when relevant. Source: https://pages.nist.gov/800-63-4/sp800-63b.html
- W3C WCAG 2.2: use for web accessibility coverage. WCAG is designed to be testable through automated and human evaluation. Sources: https://www.w3.org/TR/WCAG22/ and https://www.w3.org/WAI/standards-guidelines/wcag/

## Method Selector

| Need | Technique | Case Pattern |
|---|---|---|
| Input has ranges or classes | Equivalence partitioning | One representative from each valid and invalid class |
| Input has thresholds | Boundary value analysis | min, min-1, min+1, max-1, max, max+1 where meaningful |
| Rules depend on condition combinations | Decision table | One case per meaningful rule column; collapse impossible/duplicate columns |
| Behavior changes by status/session/workflow | State transition | Valid transition, invalid transition, repeated action, recovery path |
| User journey crosses screens/systems | Scenario/use-case testing | End-to-end business path with observable checkpoints |
| Many configurations interact | Pairwise/combinatorial | Pairwise coverage across role, browser, device, locale, and feature flags |
| Historic bugs or likely mistakes exist | Error guessing | Focused negative and exploratory cases with clear charters |
| Identity/access/security is in scope | OWASP/NIST-informed security checks | Credential transport, generic errors, rate limiting, session protection |
| Accessibility is in scope | WCAG-informed checks | Keyboard, focus, labels, status messages, contrast, screen reader behavior |

## Risk-Based Prioritization

Assign higher priority when a defect would:

- Block a primary user journey or release smoke path.
- Create critical business, security, privacy, or compliance exposure.
- Corrupt or lose data.
- Affect many users, roles, tenants, browsers, or locales.
- Be hard to detect, hard to recover from, or expensive to fix late.

## Suite Shape

Default Markdown output includes:

1. Source/test basis.
2. Assumptions and open questions.
3. Test cases with priority, risk, tags, and clear expected results.
4. Explicit assumptions or open questions when requirements are unknown.

Extended or test-plan outputs may also include coverage summary, scenario groups, automation candidates, and explicit out-of-scope items.
