# Documentation templates — privacy-first analytics pack

Fill-in templates for the evidence pack described in `../SKILL.md`. Copy what a project needs into that project's own repo/docs (public templates published, internal templates kept private), replace every `[bracket]`, and delete guidance notes before publishing.

## Public vs internal

| File | Audience | Publish? |
|---|---|---|
| `01-privacy-notice.md` | Users | **Public** — link from app/website footer & signup |
| `02-terms-of-service.md` | Users | **Public** — link from signup/footer |
| `03-data-inventory.md` | Internal evidence | Private |
| `04-processor-register.md` | Internal evidence | Private (summarise in the privacy notice) |
| `05-retention-deletion-and-rights-sop.md` | Internal procedure | Private (user-facing summary in the notice) |
| `06-security-baseline.md` | Internal evidence | Private — never include secrets, endpoints, or keys |
| `07-dpo-assessment.md` | Internal evidence | Private |
| `08-impact-assessment-lite.md` | Internal evidence | Private |
| `09-consent-and-preference-evidence.md` | Internal evidence | Private |
| `10-incident-breach-playbook.md` | Internal procedure | Private |
| `11-licence-and-asset-inventory.md` | Internal + public notices | Private inventory; publish only the required attribution notices |

## Rules of use

1. **Date and version everything.** Git history is your timestamp evidence — keep internal docs version-controlled where possible.
2. **No secrets in evidence docs.** No tokens, keys, passwords, or real personal data in examples — use schema/property names only.
3. **Review on triggers, not just dates:** new data collected, new vendor, new purpose (ads, payments, research), user-count milestones, or a jurisdiction change.
4. **Record tests, not just intentions:** opt-out test, deletion test, backup-restore check — date + result in the relevant SOP.
5. **Templates are starting points, not legal documents.** Have the public notice/terms reviewed for your jurisdictions before relying on them (see `01`/`02` headers).
