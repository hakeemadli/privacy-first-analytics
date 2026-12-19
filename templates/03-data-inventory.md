<!-- INTERNAL evidence. Keep private. This is the master map every other document derives from. -->

# Data Inventory — [project]

**Owner/controller:** [name] · **Version:** [x.y] · **Last reviewed:** [date]
**Review triggers:** new data, new vendor, new purpose, user-count milestones ([1k/10k/20k]), new country audience

## Applicable regimes (decide first)
[user locations · establishment location · targeting] →
[regimes identified, e.g. MY PDPA / state laws / GDPR if EU targeted]

## Inventory

| # | Data item / flow | Purpose (one only) | Question it answers | Basis / consent | Identifiers in it | Recipient + region | Retention | Security notes |
|---|---|---|---|---|---|---|---|---|
| 1 | [e.g. account email + hashed password / OAuth subject ID] | [Authenticate user] | [Who is signing in?] | [Contract / consent at signup] | [Direct identifier] | [Auth provider, region] | [Life of account] | [Hashed, never logged] |
| 2 | [e.g. session record (hashed token key)] | [Keep user signed in] | [Is this session valid?] | [Necessary] | [Pseudonymous] | [Your DB, region] | [Until logout/expiry] | [httpOnly Secure cookie] |
| 3 | [e.g. security logs: IP, timestamp, endpoint] | [Rate-limit / abuse prevention] | [Is this request abusive?] | [Security necessity] | [Network identifier] | [Host/CDN logs, region] | [7–30 days, auto-delete] | [Never joined to analytics] |
| 4 | [e.g. product/game events (allowlisted)] | [Measure funnel/completion] | [Where do users drop off?] | [Consent/opt-out per notice] | [Ephemeral session ID (L2) / persistent ID (L3)] | [Analytics provider, region] | [X days] | [No free text/emails/IPs] |
| 5 | [e.g. contact-form / newsletter email] | [Reply / send updates] | [Who asked to hear from us?] | [Consent, separate from account] | [Direct identifier] | [Email provider, region] | [Until unsubscribe + X] | [Transactional vs marketing separated] |

## Explicitly not collected (and why)
- [e.g. Raw IP in analytics — discarded before storage; needed only transiently for security]
- [e.g. Screen recordings — question answered by named events instead]
- [e.g. Precise location / full user-agent — country + device class suffice]

## Joinability check
- Which datasets share an identifier? [list] · Which joins are forbidden by design? [e.g. security logs ⨯ analytics]
- Who/what can perform a join? [nobody / role] · Reviewed: [date, initials]
