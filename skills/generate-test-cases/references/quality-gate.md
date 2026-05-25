# Quality Gate

Run this checklist before returning test cases.

## Completeness

- Every known field, role, rule, behavior, and state has coverage.
- Every high-risk area has positive, negative, and recovery coverage.
- Boundary rules use explicit boundary values.
- Decision rules are represented with combinations, not one-off guesses.
- State flows include invalid transitions and repeated actions.
- Security, accessibility, reliability, and regression are considered.

## Readability

- Titles describe behavior and outcome.
- Preconditions are concrete and testable.
- Test data is specific enough to execute.
- Steps and expected results are paired or easy to map.
- Expected results are observable in UI, API response, database, log, notification, or audit trail.

## Importability

- IDs are stable and unique.
- Priorities and tags are consistent.
- YAML parses as YAML.
- CSV has one header, consistent columns, escaped quotes, and no unescaped commas/newlines.

## Honesty

- Assumptions are not hidden as facts.
- Unknown requirements become open questions or out-of-scope notes.
- Inferred behavior is captured in assumptions or open questions rather than hidden inside test cases.
- The suite does not claim security, accessibility, or compliance completeness without enough evidence.
