<!-- INTERNAL procedure. Keep private. The user-facing summary lives in the Privacy Notice (template 01). -->

# Retention, Deletion & Rights SOP — [project]

**Owner:** [name] · **Version:** [x.y] · **Last tested:** [date]

## Retention schedule (deletion is a job, not a sentence)

| Data | Keep for | Delete by | Job/tool + last successful run |
|---|---|---|---|
| [Account records] | [Life of account] | [Cascade on account deletion] | [job name, date] |
| [Security/rate-limit logs] | [7–30 days] | [Scheduled purge] | [date] |
| [Analytics events / profiles] | [X days] | [Vendor retention / manual purge] | [date] |
| [Session recordings, if any] | [X days — shortest feasible] | [Vendor retention] | [date] |
| [Backups] | [Purge deleted data within X days of deletion] | [Rotation overwrite] | [date] |
| [Support/rights correspondence] | [As needed for accountability, minimised] | [Schedule] | [date] |

## Account deletion cascade (test before launch; re-test after schema changes)
1. Auth record + credentials → 2. Sessions/tokens revoked → 3. User content & saves →
4. Uploaded files/objects → 5. Analytics profile/events (delete or anonymise per notice) →
6. Support tickets identifiers → 7. Backups aged out by [X days] → ☐ Tested on [date] with test account [result]

## Export / access / correction
- In-product path: [location] · Email fallback: [monitored inbox]
- Export format: [machine-readable files] · Identity verification: [proportionate check, no photocopied ID unless legally required]

## Rights-request log
| Date | Type (access/correct/delete/withdraw/export) | Identity verified? | Action taken | Completed | Notes |
|---|---|---|---|---|---|
| [date] | [type] | [Y/N] | […] | [date] | [refs only — no personal data dumps here] |

## Withdrawal handling
- Analytics/research consent withdrawn → collectors stop *before* next event (client + server), preference persisted per notice promise.
- Withdrawal of account-necessary processing → explain consequence (e.g. account cannot function) or offer deletion.
