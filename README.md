# Privacy-First Analytics

A platform-agnostic agent skill for setting up analytics ethically — before, during, and after you test or host any project online.

It names no vendor and assumes no stack. Whether analytics is a hosted service, a self-hosted tool, your host/CDN's built-in metrics, or pipelines you build yourself, the skill applies the same essence:

> **Collect the least identifiable data that answers a stated question, for one stated purpose, for the shortest necessary time, with the user able to say no — and prove it from actual data flows, not vendor claims.**

## When to use it

Load this skill when an agent is asked to:

- test, playtest, host, or launch an app, game, website, or service
- choose, configure, or audit analytics / telemetry / product metrics on any platform
- decide what behavioural data may ethically be collected (IPs, cookies, UUIDs, fingerprints, session replay, autocapture)
- write the privacy, consent/opt-out, retention, or deletion parts of a launch
- review an existing analytics setup for over-collection

## How it works

1. **Ask first** — *“What kind of application will be built?”* (game, consumer app, monetised product, research study, content site, internal tool, other), plus audience, accounts/money, and whether the same person must be recognised tomorrow.
2. **Map every data flow** to one purpose, one question, one retention — and separate security, operational, product, research, and marketing purposes.
3. **Pick the lowest sufficient identification level:**
   - **L0** None/operational — uptime and error totals
   - **L1** Aggregate — visits, country, performance, no persistent ID
   - **L2** Session-scoped — funnels within a visit, ephemeral ID *(default for playtests)*
   - **L3** Persistent/identified — returning-user history, consent-required
   - Screen recording/autocapture is assessed separately and almost always off.
4. **Judge any platform by capabilities** — IP discard before storage, enrichment control, allowlist event schemas, pre-collection opt-out, tested deletion/export, region/DPA, retention jobs, exit path.
5. **Verify with evidence** on synthetic data: inspect real payloads, storage keys, and stored records; test opt-out and deletion end-to-end.
6. **Launch gates & operation** — layered notice before collection, working privacy controls, rights paths, minor/research safeguards, breach playbook, and monthly schema/retention reviews.

## Install

**OpenCode** (per-user skills directory):

```sh
git clone https://github.com/hakeemadli/privacy-first-analytics.git \
  ~/.config/opencode/skills/privacy-first-analytics
```

Or symlink a checkout, so edits to the repo take effect immediately:

```sh
ln -s "$PWD" ~/.config/opencode/skills/privacy-first-analytics
```

**Other harnesses** (Claude Code, Cursor, Codex) read the same `SKILL.md` format — copy or symlink the folder into that agent's skills directory.

## Layout

```
SKILL.md                  # the whole workflow: principles, identification levels, platform capability checklist
templates/                # fill-in documentation pack — copy into each project
  README.md               #   public vs internal handling + rules of use
  01-privacy-notice.md    #   public notice template (versioned, per-purpose table)
  02-terms-of-service.md  #   public terms template (headings + drafting prompts)
  03-data-inventory.md    #   internal master map of every data flow
  04-processor-register.md
  05-retention-deletion-and-rights-sop.md
  06-security-baseline.md
  07-dpo-assessment.md    #   trigger checklist + recorded decision (incl. “not required, because…”)
  08-impact-assessment-lite.md
  09-consent-and-preference-evidence.md
  10-incident-breach-playbook.md
  11-licence-and-asset-inventory.md
README.md                 # this file
LICENSE                   # MIT
```

**Using the templates:** copy the ones a project needs into that project's docs, replace every `[bracket]`, and delete guidance notes before publishing. Public templates (01–02) are published and linked from the app/website; the rest stay private evidence — versioned and dated so timestamps prove the history. Review on triggers (new data, new vendor, scale milestones), not just by calendar.

## Scope & limits

This is an agent workflow for ethical, privacy-first measurement — **not legal advice**. Applicable law depends on where users are and where the project is established; the skill's first steps identify the relevant regimes (notice/consent, rights, minors, breach clocks, cross-border transfers) and flag when qualified counsel or research-ethics review is needed.

## License

MIT — see `LICENSE`.
