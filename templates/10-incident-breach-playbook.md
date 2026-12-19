<!-- INTERNAL procedure. Keep private. Fill in BEFORE launch; walk through it once and record the date. -->

# Incident & Breach Playbook — [project]

**Owner:** [name] · **Last walked through:** [date] · **Review trigger:** team/vendor/jurisdiction change, any real incident

## 1. Contacts (keep current)
| Role | Person | Contact | Backup |
|---|---|---|---|
| Incident lead | [name] | [phone/email] | [name] |
| Privacy/DPO contact | [name] | [email] | [name] |
| Regulator filings | [per jurisdiction below] | [portal links] | — |
| Key vendors (host, auth, email) | [support channels] | [links] | — |

Monitored privacy inbox: [address — checked daily by whom]

## 2. First hour
1. **Contain:** revoke compromised keys/sessions, snapshot logs *before* rotation, preserve evidence — do not wipe first.
2. **Start the clock:** record **discovery timestamp** (when you became aware) — deadlines run from awareness.
3. **Scope:** what data, whose, which systems/vendors, still ongoing?
4. **Decide:** is this a personal-data breach (unauthorised access/disclosure/loss)? When unsure, treat as one and escalate.

## 3. Notification clocks (fill in yours — examples shown)
| Regime (example) | Notify | Deadline | Notes |
|---|---|---|---|
| Malaysia PDPA s.12B | Commissioner (JPDP DBN portal); affected users if significant harm | **72 hours** from becoming aware; written reasons if late | [portal link] |
| US states (examples) | Affected residents; state AG over thresholds | Often 30–60 days / “without unreasonable delay” — operate to 30d | [per-state list] |
| EU/UK GDPR (if applicable) | Supervisory authority; users if high risk | 72 hours | [if targeting] |
| [Your regimes] | […] | […] | […] |

## 4. Templates (prepare drafts now, fill facts later)
- Regulator report: [link to official form/guideline]
- User notification: [draft — what happened, what data, what you're doing, what they can do, contact]
- Vendor evidence request: [what to ask the processor, response SLA]

## 5. After-action (within 2 weeks)
- Root cause + fix verified · Data deleted/rotated as needed · Playbook updated · Lesson logged below

| Date | Incident / drill | What worked | What to fix |
|---|---|---|---|
| [date] | [tabletop walkthrough] | […] | […] |
