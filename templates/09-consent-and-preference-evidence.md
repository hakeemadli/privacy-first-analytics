<!-- INTERNAL evidence. Keep private. Store evidence of what users were told and chose — never store the personal data itself here. -->

# Consent & Preference Evidence — [project]

**Owner:** [name] · **Last tested:** [date]

## What users are told (versioned)
| Notice version | Effective date | Where shown | Material changes vs previous |
|---|---|---|---|
| [Privacy Notice vX.Y] | [date] | [footer link, first-run screen, signup] | [summary] |
| [Research consent vX.Y, if any] | [date] | [separate consent flow] | [summary] |

## Collection gates (defaults must be OFF for optional tracking)
- [ ] Optional analytics/replay initialized **opted-out by default**; collection starts only after opt-in (`opt_in` equivalent) — verified [date]
- [ ] Essential operation (sign-in session, security rate-limiting) separated from optional analytics in code and in the notice
- [ ] Opt-out (`opt_out` equivalent) stops client **and** server-side capture, not just the UI: tested [date, result]
- [ ] Preference persisted as promised (per account/device) and honoured after logout/login and on new devices: tested [date]
- [ ] Cookieless/aggregate modes, if used, do not silently re-enable persistent identification (no `identify()` with email/name/account without consent): verified [date]

## Evidence snapshots (property names & keys only)
- Browser storage after first load: [keys present — e.g. none / session-only / persistent after consent]
- Network payload fields leaving the browser: [field list — confirm no IP/UA/email/free-text leaks]
- Stored event property keys (sample): [list — confirm banned fields absent]

## Known gaps & fixes
| Gap | Impact | Fix | Due / done |
|---|---|---|---|
| [e.g. data collected before notice existed] | [purpose excluded / records deleted] | [action] | [date] |
