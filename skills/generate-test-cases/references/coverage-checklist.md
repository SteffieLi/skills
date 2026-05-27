# Coverage Checklist

Use this checklist to pressure-test every generated suite. Include relevant cases across all applicable dimensions; do not force items that are clearly outside the feature scope. For extended or test-plan outputs, include a short coverage summary naming the areas covered and deliberately excluded.

## Functional

- Primary happy path and alternate successful paths
- Required and optional fields
- Validation errors and recovery
- Create, read, update, delete, cancel, retry, undo, and duplicate actions
- Sorting, filtering, searching, pagination, and empty states
- Persistence after refresh, session restart, and navigation
- Notifications, emails, audit logs, webhooks, or downstream events
- Backward compatibility with existing records and saved user settings
- Cross-feature impact and regression areas

## Data And Boundaries

- Minimum, maximum, just below, just above, empty, null, duplicate, malformed, and special-character values
- Dates and times: timezone, daylight saving, start/end of period, expired/future values
- File upload/download: size, type, corrupt file, missing file, duplicate file
- Numeric precision, rounding, unit conversion, limits, thresholds, and quotas
- Unicode, long strings, leading/trailing whitespace, case sensitivity, and normalization
- Data migration, stale cache, deleted records, and partial records

## Access And State

- Roles and permissions: owner, admin, standard user, read-only user, anonymous user
- Entity ownership and cross-tenant access
- State transitions: draft, submitted, approved, rejected, archived, deleted, locked
- Concurrent edits, duplicate submissions, stale data, session timeout, and idempotency
- Direct access to protected resources before and after identity/session changes
- Browser back/forward behavior after logout, submit, cancel, or error

## Identity, Access, And Session When Applicable

- Valid credentials, invalid credentials, unknown identity, inactive identity, deleted identity, restricted account
- Empty identifier, empty secret, malformed identifier, whitespace around credentials, case sensitivity where relevant
- Generic error messages that do not reveal whether an account exists
- Submit loading state, duplicate submit prevention, retry after failure
- Session cookie/token creation, secure attributes, logout invalidation, session timeout
- Rate limiting, lockout, CAPTCHA, MFA, remembered device, password reset, and default credentials if in scope
- Credentials transmitted only over HTTPS and never logged or exposed in UI, URL, local storage, or error details

## Integration And Reliability

- API success, validation failure, authorization failure, timeout, retry, rate limit, and partial failure
- Third-party dependency unavailable or returning unexpected data
- Offline/poor network behavior for client apps
- Backward compatibility with existing records
- Server/client clock skew for time-sensitive flows
- Idempotency for retries and duplicate requests
- Observability: actionable logs, metrics, alerts, trace IDs, and safe error reporting

## Non-Functional

- Accessibility: keyboard flow, focus order, labels, screen reader text, color contrast
- Localization: long text, translated strings, currency, date, number formats
- Performance: large data sets, slow responses, loading states
- Security/privacy: sensitive data masking, injection, authorization checks, auditability
- Compatibility: common browsers, mobile/desktop viewports, touch and keyboard input
- Usability: clear copy, recoverable errors, consistent navigation, meaningful empty/loading states

## Test Suite Balance

- P0/P1 cases tagged `smoke` prove the core business flow works.
- P1/P2 negative cases prove common failures are handled safely.
- Boundary and decision-table cases cover rules without exploding the suite.
- Exploratory charters capture high-risk unknowns that scripted cases may miss.
- Automation candidates are stable, deterministic, and valuable in regression.
