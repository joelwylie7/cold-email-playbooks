# cold-email-playbooks — Master Build Plan

> Internal planning doc. Lives in the repo during the build; moves to `docs/` or gets
> deleted before the repo goes public.

## What this is

A public Claude Code skills library for cold email, published as a lead magnet under
Joel's personal GitHub. Modeled on Eric's (GrowthEngineX) `coldoutboundskills` repo
structure — MIT licensed with a README credit to his repo as the structural
inspiration — but built on our stack and our doctrine.

**Positioning line (README):** Built by Joel Wylie / Pipeline Playbooks from the
system that runs ~10 live client accounts. Personal voice throughout
("Joel-proven defaults"), authority-through-expertise, no hard sell. Single
branded link to pipelineplaybooks.com in the README.

## Locked decisions

| Decision | Answer |
|---|---|
| Name / home | `cold-email-playbooks`, Joel's personal GitHub |
| Stack | AI Ark (lists) · Kitt (verification — bring-your-own lists ONLY; AI Ark exports are never re-verified; no LeadMagic in v1) · EmailBison (sending) · Dynadot + Zapmail (infra, adapted from Eric's with credit — confirmed) |
| Doctrine depth | Full doctrine, sanitized (client names/data stripped; the moat is execution) |
| Code | Runnable TypeScript scripts (`npx tsx`), zero-dependency `_lib.ts` pattern, bring-your-own keys via `.env` |
| Packaging | Every skill folder fully self-contained so it can be given away standalone; whole-repo and per-skill giveaway both supported. Website pages / deck = later phase. |
| Scope v1 | Offers · Copywriting · List Building · Infrastructure · Sending · **Reply Handling** + kickoff orchestrator + starter-kit tutorial. Cold email ONLY — no LinkedIn/HeyReach, no ops/weekly-rhythm track (v2 candidates). |
| Voice | Joel personally |
| License | MIT + credit Eric's repo in README |
| Bundled data | None (AI Ark ToS risk; skills teach list building instead) |
| Branding | README only (no per-skill footer — revisit if individual skills start circulating alone) |

## Structural conventions (stolen from Eric, verified good)

- Frontmatter: `name` + `description` only; description is long and stuffed with
  trigger phrases ("Triggers on 'write my copy', 'new variant'…").
- Every SKILL.md ends with **What to do next** (literal next slash-command) +
  **Related skills**. Skills chain; nobody is left asking "now what?".
- **Shared artifact contracts** between skills: `profile.yaml` (ICP + offer),
  `leads.csv`, `variants.yaml`. Schemas documented in the uploading skill's
  `references/`. This is what makes 20 skills feel like one system.
- **Safety rails as policy**: campaign uploads are DRAFT-only (no activate flag in
  the code at all); anything that spends money confirms interactively first.
- Scripts: `#!/usr/bin/env tsx`, keys from env only (never flags, never logged),
  `_lib.ts` shared runtime (env parser, retry, CSV, concurrency, confirm prompt),
  root `.env.example` sectioned by service with signup URL + click-path comments,
  `verify-credentials.ts` pings every configured API → ✅/⚠️/❌ table.
- `.gitignore` blocks user outputs by filename pattern (`campaign-plan-*.md`,
  `leads-*.csv`) so nobody's real data lands in a PR.
- One recurring numeric doctrine repeated across skills for coherence (Eric: the
  1% rule; ours: **interested-reply thresholds — 20%+ great / 10%+ good / <5% bad**).

**Eric's mistakes to NOT replicate:** dead skill references (his `/email-waterfall`
is referenced 9× and doesn't exist), advertised reference dirs that don't exist,
missing `package.json` while the README says `npm install`, inconsistent skill
counts and cost figures between README and starter kit, 500MB of zips in git,
missing `name:` frontmatter on one skill. → Final audit phase greps for all of these.

## Proposed skill list (v1 — ~19 skills, 6 tracks)

### Track 1 — Strategy & Offers
| Skill | Source material | Notes |
|---|---|---|
| `cold-email-kickoff` | new (Eric's pattern) | Guided entry point: ICP → offer → strategy → plan, hands off to next skill |
| `icp-builder` | onboarding form + strategy-doc process | Conversational intake → `profile.yaml` (the shared artifact everything reads) |
| `offer-framing` | `offer-framing` doctrine | Distance-from-point-of-sale; service offer first, else lead magnet; no-cost is the strongest lever |
| `offer-testing-roadmap` | offer-testing-roadmap system | Angle roadmap, one offer per week/campaign; spray-many only for discovery |
| `lead-magnet-builder` | BFY doctrine + offer clinic | "We just built [asset] for {COMPANY}" shape, past tense, payoff → "want me to show you?" |

### Track 2 — Copywriting
| Skill | Source material | Notes |
|---|---|---|
| `cold-email-copywriting` | `copywriting.md` templates | OF + BFY as BASES, poke/hook as LAYERS; house style: name inline (no "Hey"), value question IS the CTA, exact metrics, `ps:` lowercase; NO links/emails/domains ever; no calls/time in CTAs; lowercase subjects |
| `sequence-architecture` | sequence doctrine | step1 → +3d step2 → +30d step3 (new thread/offer) → +3d step4; min 3-day gaps always |
| `spintax-depth` | spintax doctrine | When and how deep: >~2k cumulative sends/variant → deepen body spintax |

### Track 3 — List Building
| Skill | Source material | Notes |
|---|---|---|
| `ai-ark-list-builder` | `ai-ark-cli` + list-building skill | Search → export → poll by trackId; targeting patterns |
| `ai-ark-api` | AI Ark gotchas | Reference: person keywords ignored (use `account.keyword`), `job_duration_min` = months, placeholder webhook + polling |
| `email-verification` | Kitt scripts | **Rule #1: AI Ark exports need NO re-verification.** Kitt is for bring-your-own lists (scraped, bought, CRM exports); CONC≤3 |
| `list-hygiene` | exclusion doctrine | Mimecast/Barracuda MX exclusion (hard rule, silent + automatic), dedup, catch-all handling, exclusion lists |

### Track 4 — Infrastructure
| Skill | Source material | Notes |
|---|---|---|
| `domain-inbox-setup` | Eric's `zapmail-domain-setup-public` (MIT, credited) | Dynadot purchase → Zapmail inboxes → export to EmailBison; adapt + rewrite in our voice |
| `deliverability-triage` | bounce-triage doctrine | Diagnose FIRST (ESP + SMTP + verdict), never reflex re-verify; sustained >6% (2+ days) not one-day spikes; disconnect thresholds |

### Track 5 — Sending (EmailBison)
| Skill | Source material | Notes |
|---|---|---|
| `emailbison-api` | pre-launch-qa.md §API + memory | Reference: pagination 15/page ALWAYS to last_page, PATCH resets booleans (re-send plain_text/auto-replies/open_tracking + diff), `{{VARIABLE}}` double-curly UPPERCASE, `<br>` line breaks, workspace creation is UI-only |
| `emailbison-campaign-launch` | launch-build + emailbison-cli | Create campaign, upload variants + leads, ONE campaign per list, all senders attached — **DRAFT-only, user activates manually** |
| `pre-launch-qa` | `pre-launch-qa.md` (sanitized) | THE gate: checklist that runs before any launch/resume; plain_text by campaign type, open tracking off, auto-replies excluded, sender/schedule/variable checks |
| `sender-scaling` | sender-scaling doctrine | 1/day until proven; strong reply + interested → 3/day + more senders; senders govern volume, not campaign limits |

### Track 6 — Reply Handling
| Skill | Source material | Notes |
|---|---|---|
| `reply-classification` | interested-classifier doctrine | Buckets; interested = only yes/accept, info-request, or technical question; thresholds 20/10/5% |
| `reply-drafting` | reply doctrine (sanitized) | Deliver the promise (never withhold for a call), soften time asks, clickable calendar anchor pattern, suggest two exact-time slots |
| `reply-followups` | follow-up doctrine | 8 follow-ups: new angle each touch, named case-study numbers, varied CTA on the calendar anchor; HTML for reply follow-ups (clickable anchor) |

### The starter kit — `cold-email-starter-kit`
SKILL.md is a **router** (Eric's pattern): expectations → prerequisites → escape
hatches → reading-order table → symptom table → Joel-proven defaults → scripts index.
Content lives in numbered `references/`:

```
00-getting-started.md          accounts, costs, .env, verify, hello-world
01-deliverability-basics.md    why separate infra, SPF/DKIM/DMARC, warmup, volume math
02-offers-and-strategy.md      offer framing + testing roadmap (condensed)
03-copywriting.md              the copy system (condensed from track 2)
04-sequence-structure.md       the 4-step architecture + a complete example sequence
05-domain-inbox-setup.md       Dynadot + Zapmail walkthrough
06-list-building-ai-ark.md     AI Ark end to end
07-verification.md             when to verify (own lists) vs not (AI Ark), Kitt how-to
08-emailbison.md               EmailBison orientation + trap table
09-reply-handling.md           classification + drafting + follow-ups (condensed)
10-legal-compliance.md         CAN-SPAM / GDPR / unsubscribe / physical address
11-pre-launch-checklist.md     the QA gate
12-troubleshooting.md          symptom → cause → fix
13-fast-track.md               the "launch this week" timed walkthrough
```
Note: Eric duplicates full skill content into starter-kit references and the copies
drifted. We **condense + link** instead of duplicating.

### Scripts (in `cold-email-starter-kit/scripts/` + per-skill `scripts/`)
- `_lib.ts` — zero-dep runtime (write fresh, Eric-style)
- `setup-env.sh`, `verify-credentials.ts` (AI Ark, Kitt, EmailBison, Dynadot, Zapmail)
- `dynadot-generate-domains.ts`, `dynadot-bulk-purchase.ts` (confirm-before-spend), `zapmail-setup.ts` — adapted from Eric's (MIT)
- `ai-ark-export.ts` (search → export → poll by trackId → CSV) — sanitized from `ai-ark-cli`
- `kitt-verify.ts` — sanitized from `kitt-verify-*.ts` (bring-your-own lists only)
- `mx-exclusion-check.ts` — Mimecast/Barracuda MX filter, from `build-exclusion-lists.py` logic (port to TS)
- `emailbison-create-campaign.ts`, `emailbison-upload-leads.ts`, `emailbison-pull-analytics.ts` — sanitized from `emailbison-cli` (DRAFT-only, no activate)

## Repo layout

```
cold-email-playbooks/
  README.md            # index: 6 tracks, getting started, API key table,
                       # recommended paths, costs, ethics note, credit to Eric, MIT
  PLAN.md              # this file (remove before publish)
  LICENSE              # MIT, Copyright Joel Wylie
  .env.example         # sectioned by service, signup URL + click-path per key
  .gitignore           # .env, node_modules, output patterns (leads-*.csv, plan-*.md), /profiles
  package.json         # tsx dep — Eric forgot his
  docs/roadmap.md      # situation → skill map (Eric's best nav idea)
  skills/<name>/SKILL.md [+ scripts/ references/]
  profiles/            # user's own profile.yaml etc — gitignored
```

## Sanitization rules (every skill gets audited against these)

1. No client names, slugs, domains, or campaign data — examples use fictional companies.
2. No internal infra: no Supabase, no Slack channel IDs, no dashboard URLs, no cloud
   routines, no internal file paths.
3. No API keys or key names tied to our accounts; env var names generic per service.
4. Doctrine numbers that are OUR published benchmarks (20/10/5% interested-reply,
   3-day gaps, 6% bounce) are fine — they're the value. Client-specific results
   need Joel's OK before appearing as case-study numbers.
5. Everything runnable by a stranger with fresh accounts: no assumptions about
   existing workspaces, blocklists, or tables.

## Build phases

1. **Scaffold** — README skeleton, LICENSE, .gitignore, .env.example, package.json, docs/roadmap.md stub ✅ (this session starts it)
2. **Shared runtime** — `_lib.ts`, `verify-credentials.ts`, `setup-env.sh`
3. **Scripts** — sanitize ai-ark, kitt, emailbison CLIs; adapt Eric's dynadot/zapmail
4. **Doctrine skills** — tracks 1, 2 (offers + copy) from knowledge/
5. **List building + verification skills** — track 3
6. **Sending + infra skills** — tracks 4, 5
7. **Reply handling** — track 6
8. **Starter kit references + kickoff orchestrator** — after skills exist to point at
9. **Audit pass** — per-skill audit (sanitization rules + dead-reference grep +
   trigger-phrase quality + does-it-run test), README final index, counts consistent
10. **Publish** — create GitHub repo (Joel confirms), push, then distribution phase
    (per-skill website pages, deck) as v1.1

## Status (2026-07-31): BUILD COMPLETE, ready for Joel's read-through

Phases 1-9 done. 21 skills + starter kit (router + 14 refs) + kickoff + roadmap +
17 scripts. Live-tested: verify-credentials (AI Ark + EmailBison real APIs),
MX checker, EmailBison analytics (real workspace), full AI Ark export cycle
(10-record paid test, submit → poll → CSV). Independent reviewer pass ran;
all must-fixes applied (doc-script drift, money-confirm gates, gitignore
coverage, real-stat generalization).

Done 2026-08-01: GitHub repo created at github.com/joelwylie7/cold-email-playbooks
(private), local pushed as `main`. README clone URL updated to the real repo.
Added a "Before you start" lead-time section (README + 00-getting-started.md +
starter-kit SKILL.md + .env.example + setup-env.sh) covering EmailBison
(invite-only, $599/mo flat, apply early) and AI Ark (free tier 100 credits/mo,
paid from $49/mo) with real researched pricing/signup info. Mimecast/Barracuda
messaging simplified repo-wide to a flat "we exclude it automatically" policy,
no stats cited.

Remaining before publish:
1. Joel does a final read-through.
2. Flip the GitHub repo from private to public when happy
   (gh repo edit joelwylie7/cold-email-playbooks --visibility public).
3. Delete PLAN.md and docs/api-extract-INTERNAL.md in the publish commit.

## Open questions (running list)

- Case-study numbers: real results generalized for now; Joel can OK specifics.
- GitHub repo visibility timing: build private first, flip public when audited.

## Resolved (2026-07-31)

- Dynadot + Zapmail confirmed for the infra track ("yes use this").
- README credibility wording: say **"all my clients"**, never a number
  (e.g. "the system that runs every Pipeline Playbooks client account").
- Verification: Kitt only, no LeadMagic in v1. AI Ark exports are NEVER
  re-verified; Kitt is strictly for lists users bring from elsewhere.
- Skill list approved as proposed (19 skills, 6 tracks).
