---
name: privacy-first-analytics
description: Platform-agnostic, privacy-first analytics and launch-readiness workflow for testing, playtesting, hosting or launching any online project, with any vendor or self-built pipeline. Use whenever the user wants to test/host/launch an app, game, website or service; is choosing or configuring analytics, telemetry, product metrics, or behavioural tracking; asks what data they may collect; or asks about identifiers (IPs, UUIDs, cookies, fingerprinting), session replay, consent/opt-out, retention, or auditing an existing analytics setup. Starts by asking what kind of application will be built, maps every data flow to a purpose, then selects the lowest sufficient level of identification for that app.
---

# Privacy-First Analytics & Launch

**The essence:** collect the least identifiable data that answers a stated question, for one stated purpose, for the shortest necessary time, with the user able to say no — and prove it from actual data flows, not vendor claims.

This skill is platform-agnostic. It names no vendor and assumes no stack. Apply the same principles to a hosted analytics service, a self-hosted tool, a CDN/host dashboard, or analytics built into the application itself.

> Guidance, not legal advice. Laws vary by where users are and where the project is established — identify the applicable regimes in Step 1 and flag specialist counsel / research-ethics review where needed.

## Core principles (the non-negotiables)

1. **Purpose before collection.** Every data item answers a named question for a named purpose. “Might be useful someday” collects nothing.
2. **Necessity & proportionality.** Use the lowest level of identification that answers the question (Step 2).
3. **Separation of purposes.** Security logs, operational metrics, product analytics, research data, and marketing/attribution are different purposes with different legal bases, retentions, and audiences. Never silently reuse one for another.
4. **Transparency before collection.** Users learn what is collected, why, by whom, where it goes, and for how long — *before* it is collected, in language they understand.
5. **User control.** Non-essential behavioural tracking is opt-in (or opt-out where clearly lawful and low-risk), withdrawable without penalty, and withdrawal actually stops collection.
6. **Identifier hygiene.** Pseudonymous is still personal: a persistent random ID, an IP address, device/browser fingerprints, and precise timestamps all identify behaviour even without a name. Control *linkability* — who can join which datasets, and when identifiers are rotated or destroyed.
7. **Lifecycle discipline.** Retention is a scheduled deletion, not a sentence in a policy. Every store has an owner, an expiry, and a tested deletion path, including backups.
8. **Processor accountability.** You remain responsible for data sent to any vendor. Know each processor's region, sub-processors, contract terms, and how to export/delete your data and leave.
9. **Special care for the vulnerable.** Children, students, patients, and employees cannot meaningfully “consent” the same way. Research on people needs ethics review *in addition to* privacy notice. When in doubt, raise the gate, don't lower it.
10. **Verifiability.** Settings screens and marketing pages are claims. Evidence is the actual network payload, storage keys, server-side enrichment, and stored records.

## Step 0 — Ask first: what kind of application will be built?

**First action: ask this prompted question** (use the question tool when available). Do not re-ask if the user already stated the app type — state the assumption and proceed.

> **What kind of application will be built?**
> - **Game** — browser/native game, playtest, jam or coursework build
> - **Consumer app / web service** — accounts, content, community, tool for the public
> - **Commercial / monetised** — payments, subscriptions, ads or marketing measurement planned
> - **Education / research** — data collected to study people and publish, present, or be graded on it
> - **Content / campaign site** — pages, blog, landing or portfolio site
> - **Internal system** — team/admin-only tool, or monitoring of staff/students
> - **Something else** — the user describes it

Then ask only the follow-ups that change the identification level (max ~3):
1. **People:** which countries will most users be in? Any likely under-13s, students, patients, or employees?
2. **Money & accounts:** login required? Payments, advertising, or third-party trackers planned?
3. **Recognition & reuse:** must you recognise the *same person tomorrow*, or are aggregate/per-session answers enough? Will per-person results be published?

Record the answers in a short spec before configuring anything: app type, audience, purposes, identification level, processors/regions, retention.

## Step 1 — Map data before collecting it

Build a one-table inventory; one row per data item or flow:

| Data item | Purpose (one only) | Needed to answer which question? | Identifier link | Recipient / region | Retention | Jurisdiction basis |
|---|---|---|---|---|---|---|

Rules while mapping:
- Identify applicable privacy laws from **user location, project establishment, and targeting** — then check that regime's notice/consent duties, user rights, breach-notification clock and recipient, minor rules, and cross-border transfer conditions. Do not assume one country's law covers everyone.
- Split purposes ruthlessly: e.g. “prevent abuse” (security, transient network identifiers) is not “understand players” (product analytics) is not “publish a case study” (research).
- Mark anything that can be dropped, bucketed (ranges instead of exact values), coarsened (country instead of city; device class instead of full user-agent), or aggregated before storage.
- Flag the highest-risk rows early: persistent identifiers, precise location, free-text/user-generated content, recordings of screens, children's data, health/biometric data. These need explicit justification or removal.

## Step 2 — Choose the lowest sufficient identification level

| Level | What it answers | Identifiers | Typical use |
|---|---|---|---|
| **L0 — None / operational** | Is it up? How many requests/errors? | None stored | Health checks, capacity, internal tools |
| **L1 — Aggregate** | How many visits, from which country/source, how fast? | No persistent ID; network address used transiently at most and discarded before storage | Content sites, launch traffic, performance |
| **L2 — Session-scoped** *(default)* | What happens *within a visit*: funnels, completion, drop-off | Ephemeral session ID, in memory, regenerated each session, never linked to an account | Playtests and product flows; most dashboards live here |
| **L3 — Persistent / identified** | What does the *same person* do over time? Retention, cohorts, per-person history | Persistent random ID and/or account ID, joinable across sessions | Only with opt-in consent and a retention schedule |

Separately assess **captured content**: automatic capture of interactions or screen recordings is a risk class of its own, above any level. Prefer named, custom events. Enable recording/autocapture only with explicit consent, masking of sensitive screens, and a short retention — and only when a named question cannot be answered with events.

Decision shortcuts:
- “Same person tomorrow?” No → L1/L2, no persistent ID.
- “Watch their screen?” Almost never → named events instead.
- “Exact IP or city?” No → discard IP before storage; country only.
- “Publish per-person behaviour?” → L3 **plus** research-ethics consent; publish aggregates (small groups re-identify people).

### App-type starting points (adjust via Step 0)

- **Game:** start L2. Custom gameplay events with enum/bucketed properties. Security/anti-abuse identifiers stay transient, short-lived, and unjoined to analytics.
- **Consumer app/service:** start L1→L2. Account-linked analytics (L3) only for a consented product purpose; feature delivery must not depend on analytics consent.
- **Monetised/commercial:** transaction records are operations, not analytics — keep payment data out of analytics entirely. Ads/attribution change the legal picture (sharing/sale, consent) — re-run Step 1 before adding any marketing pixel.
- **Education/research:** L3 only with informed consent and ethics approval; heightened care for minors/students. A privacy notice never substitutes for research consent.
- **Content/campaign site:** L1.
- **Internal system:** L0/L1, plus a monitoring notice to the people observed and tight access control over the analytics itself.

## Step 3 — Judge any platform by capabilities, not brand

A platform (hosted, self-hosted, or hand-built) is eligible for behavioural analytics only if it can do all of these. “Cannot” → use it only for lower levels, or choose another.

**Collection control**
- [ ] IP/network identifiers can be **discarded before storage** (not merely truncated in reports)
- [ ] Geolocation enrichment can be disabled entirely, or reduced to the coarsest geography needed
- [ ] Operates without persistent client storage (no mandatory cookie/local identifier) for L1/L2
- [ ] Event capture is **allowlist-based**: named events and named, constrained properties; unknown fields rejected server-side
- [ ] Automatic interaction/screen capture is off by default and can be masked/excluded per screen
- [ ] Server-side enrichment (auto-attached IP, location, device, identity) can be inspected and disabled — enrichment silently re-introduces discarded fields

**Identity control**
- [ ] Identifiers are random, never derived from IP/device/browser fingerprint
- [ ] Session identifiers expire/rotate; persistent identifiers only where L3 is justified
- [ ] Identity linking (anonymous → account) happens only with consent, and can be kept separate/unlinked
- [ ] Opt-out is enforced *before* collection (client and ingestion), persists across sessions/devices where promised, and clearing/withdrawing stops collection without penalty

**Lifecycle & accountability**
- [ ] Per-person / per-event deletion and full export actually work (tested, including backups purge)
- [ ] Retention/TTL is configurable per data type and deletion runs on a schedule with observable success
- [ ] Data region is selectable/known; processor contract (DPA), sub-processor list, and breach duties are available
- [ ] Access is role-based and audited; team members see only what they need
- [ ] Exit is possible: data can be exported in usable form and deleted at the vendor

## Step 4 — Configure the defaults (any stack)

- **Network identifiers:** never store raw IP in application/analytics databases, event streams, or logs. Use transiently in memory for security decisions, or as a keyed, daily-rotated token retained ≤24h for counting/rate-limiting (plain hashes of IPs are reversible). Store at most coarse geography (country). Never store building blocks of a fingerprint (full user-agent + IP + precise timestamp) alongside a behaviour ID.
- **Separation:** security counters/logs and analytics/research stores live in different stores with **no shared join key**. Never store (behaviour ID, network token) together.
- **Events, not surveillance:** one event schema, reviewed like code. Ban by default: names, emails, account IDs (unless L3 consented), free text, chat content, precise timestamps where buckets suffice, URLs with query strings/tokens, anything from auth/payment/private screens.
- **Capture scope:** nothing automatic by default. Screens that must never be captured (login, payment, private dashboards, settings) are excluded/masked in code, not just in a console toggle.
- **Logs & errors:** scrub headers, URLs, and payloads before logging; error tools must not become a shadow analytics database.
- **Preferences:** the privacy choice is stored server-side when improvement requires it, honoured by every collector (client, server, SDK, proxy), and survives logout/device change as promised.

## Step 5 — Verify with evidence, on synthetic data first

1. Use a **separate staging analytics environment** and test/internal accounts excluded server-side. Never tune settings against real users' data.
2. Inspect the **actual payloads** (browser network tab / server logs): fields sent, storage keys written, identifiers assigned, enrichment added server-side.
3. Inspect **stored records** — property *keys* first; confirm banned fields are absent, allowlist rejects junk, and discarded identifiers truly are absent.
4. Test opt-out end-to-end (off → zero collection anywhere → on) and account/data deletion end-to-end, including backups and derived aggregates.
5. Confirm region, retention job, and access list in the platform itself — not from documentation alone.

A closed beta/playtest with real invited people is still real processing. Only purely synthetic/internal testing is exempt in practice.

## Step 6 — Transparency, consent, and rights

- **Layered notice before collection**, in the languages users actually use: what, why (per purpose), who receives it and where, how long, and every choice available. No false absolutes (“we never process IPs” when a CDN must, transiently, to deliver the service).
- **Choices that work:** a visible privacy control wired to the real collection switch; withdrawal as easy as granting; continuing to use the core service without penalty where the analytics is non-essential.
- **Rights paths:** access, correction, export, and deletion — in-product where feasible, plus a monitored contact route. State response times you can actually meet.
- **Minors & vulnerable users:** age-appropriate gates, no knowing collection from children without the required parental consent mechanism, delete-on-discovery. If the audience may include children and children's consent infrastructure isn't built, that is a launch blocker, not a disclaimer.
- **Research:** separate informed consent + ethics approval; anonymise/aggregate before publication; consider that small samples identify people even without names.

## Step 7 — Launch gates & operation

Launch only when: inventory complete (Step 1) → level justified (Step 2) → platform capabilities pass (Step 3) → defaults set (Step 4) → evidence tests pass (Step 5) → notice/choices live (Step 6).

Then, monthly:
- List actual event/record property keys — schema creep is how emails/IPs/free-text return.
- Confirm retention/deletion jobs ran; review who can access raw data (access is itself a purpose).
- Re-check processors, regions, pricing-driven feature changes, and applicable law/guidance quarterly.

Keep a one-page incident playbook *before* launch: who detects, who decides “breach,” each jurisdiction's notification recipient and clock (discovery-based deadlines are short), and a monitored privacy contact. That duty cannot be outsourced to a vendor.

## Auditing an existing setup

- Evidence hierarchy: **actual payloads/storage/records > platform settings > documentation > marketing.** Settings alone rarely prove what collectors send.
- Ask the user to log in themselves (in-app browser) or share redacted screenshots/config snippets. **Never** ask for passwords, one-time codes, or full API keys/tokens in chat; never repeat secrets or personal data encountered during an audit. Report property *keys* and counts, not people's values.
- Read-only unless the user explicitly authorises changes.
- Look specifically for: server-side auto-attachment re-adding discarded fields; identifiers joining datasets that were meant to stay separate; defaults that were never reviewed (autocapture, recordings, enrichment, indefinite retention); data collected before any notice existed.
- Deliver findings as: what is collected (with evidence), which purpose each flow serves, the smallest fix per flow, and what historical data should be deleted or excluded from further use.

## Documentation pack (evidence, dated)

Written-down beats well-intentioned. If this skill's repo ships a `templates/` folder, copy the templates a project needs into that project's docs and fill them in — do not improvise the evidence from scratch:

- **Public:** privacy notice, terms of service (link from footer/signup, version + effective date).
- **Internal evidence (private, version-controlled, no secrets or real personal data in examples):** data inventory, processor register, retention/deletion + rights SOP, security baseline, DPO assessment memo (including the recorded reasons if *no* DPO is required), impact assessment for high-risk activities, consent/preference evidence log, incident/breach playbook, and licence/asset inventory.
- Review the pack on triggers (new data, new vendor/purpose, scale milestones) rather than only by calendar; record tests (opt-out, deletion, restore) with dates and results.

## Deliverable format

1. App-type spec from Step 0 (assumptions flagged).
2. Purpose/data inventory (Step 1 table).
3. Chosen identification level + why lower levels were insufficient.
4. Platform capability check (Step 3) for the chosen stack.
5. Minimal event schema: allowlisted events/properties + explicitly banned fields.
6. Retention schedule and deletion/export paths (including backups).
7. Notice/consent outline and user-control points.
8. Verification evidence (Step 5 tests) and open decisions that would change the level.
