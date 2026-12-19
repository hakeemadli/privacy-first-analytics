<!-- INTERNAL evidence. Keep private. NEVER put secrets, keys, tokens, or internal endpoints in this document. -->

# Security Baseline — [project]

**Owner:** [name] · **Last reviewed:** [date] · **Review triggers:** auth change, new vendor, incident, access change

## Identity & access
- Admin/operator accounts: individual accounts only (no sharing) · MFA enabled: [Y, date verified]
- Access list (who can reach production data/analytics, and why):

| Person | Access | Granted | Removed | Reason |
|---|---|---|---|---|
| [name] | [e.g. analytics read-only] | [date] | [—] | [role] |

- Access reviewed: [date] · Departures/offboarding removes access within: [period]

## Application controls (check + evidence date)
- [ ] Passwords hashed with a modern adaptive KDF at full-strength parameters — or handled entirely by the identity provider (state which). Never logged.
- [ ] Session cookies: `httpOnly; Secure; SameSite` (+ `__Host-` prefix where feasible); session tokens stored hashed; revocation on logout/password change/ban tested [date].
- [ ] CSRF protection on cookie-authenticated mutations; auth endpoints rate-limited per-IP *and* per-account.
- [ ] Password reset / email-change tokens: single-use, expiring, stored hashed; no account enumeration in error messages.
- [ ] Transport encryption everywhere (HTTPS); provider encryption at rest confirmed in vendor docs [date checked].

## Logging discipline
- Logs/error reports must not contain: raw IPs (unless security purpose + scheduled purge), Authorization/session headers, reset tokens, passwords, free-text user content, full URLs with query strings.
- Log location + retention: [service] · purged by [job/schedule, last run date].

## Backups & recovery
- Backup frequency/scope: [—] · Restore tested: [date, result] · Deleted data ages out within: [days] (see template 05)

## Dependencies & change
- Dependency/security updates: [cadence/process] · Secrets stored in: [secret store — name only, never values]
- Pre-launch payload inspection done (template: SKILL.md Step 5): [date, result]
