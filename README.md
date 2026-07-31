# Cold Email Playbooks

Open-source [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for cold email: offers, copywriting, list building, infrastructure, sending, and reply handling. Built by [Joel Wylie](https://pipelineplaybooks.com), founder of Pipeline Playbooks. This is the sanitized version of the system that runs every client account at the agency.

Clone the repo, bring your own API keys, point Claude Code at it, and go from zero to a running campaign.

**New here?** Invoke `/cold-email-kickoff`. It walks you through ICP, offer, strategy, and plan in one guided flow, then hands you to the right next skill.

## What's in here

19 skills plus a full starter kit, organized in 6 tracks.

### Track 1: Strategy & Offers (before you send anything)
- **`cold-email-kickoff`**: the guided "start here" orchestrator (recommended entry point)
- **`icp-builder`**: conversational intake that produces your `profile.yaml`, the file every other skill reads
- **`offer-framing`**: the doctrine that decides what your emails actually offer (most campaigns fail here, not in the copy)
- **`offer-testing-roadmap`**: a testing roadmap of offer angles so every week has a plan
- **`lead-magnet-builder`**: build a free asset worth replying to

### Track 2: Copywriting
- **`cold-email-copywriting`**: the full copy system: two base frameworks, layered hooks, house style rules
- **`sequence-architecture`**: the 4-step sequence structure with correct timing
- **`spintax-depth`**: when and how deep to spin your copy

### Track 3: List Building
- **`ai-ark-list-builder`**: build targeted lead lists with AI Ark, end to end
- **`ai-ark-api`**: API reference with the gotchas that cost me real money to learn
- **`email-verification`**: when to verify (your own lists, with Kitt) and when not to (AI Ark exports)
- **`list-hygiene`**: dedup, exclusions, and the MX rules that protect your sending reputation

### Track 4: Infrastructure
- **`domain-inbox-setup`**: buy domains on Dynadot, provision inboxes on Zapmail, export to your sender
- **`deliverability-triage`**: diagnose bounces and deliverability problems before touching anything

### Track 5: Sending (EmailBison)
- **`emailbison-api`**: API reference: pagination, the PATCH trap, variables, campaign settings
- **`emailbison-campaign-launch`**: create the campaign, upload copy and leads. Always lands as DRAFT; you press start.
- **`pre-launch-qa`**: the checklist that runs before any launch or resume. No checklist, no launch.
- **`sender-scaling`**: start at 1/day per sender, scale on proven replies

### Track 6: Reply Handling
- **`reply-classification`**: what actually counts as an interested reply, and the rates that matter
- **`reply-drafting`**: reply rules that book meetings: deliver the promise, never gatekeep behind a call
- **`reply-followups`**: the 8-touch follow-up system for replies that go quiet

### The starter kit
- **`cold-email-starter-kit`**: the end-to-end tutorial. Numbered reference docs (00-13) plus runnable scripts for every step. Use this if you want to learn each piece deeply rather than move fast.

## Getting started

### 1. Install Claude Code

This repo is designed for Claude Code. Install from https://claude.com/claude-code.

### 2. Clone and configure

```bash
git clone https://github.com/REPLACE-ME/cold-email-playbooks ~/cold-email-playbooks
cd ~/cold-email-playbooks
npm install
cp .env.example .env
# Edit .env with your API keys (you only need the ones for skills you'll use)
```

### 3. Verify credentials

```bash
npm run verify
```

### 4. Start

```
/cold-email-kickoff
```

## API keys required (bring your own)

| Service | Env var | What it's for | Minimum setup? |
|---|---|---|---|
| AI Ark | `AI_ARK_API_KEY` | List building | Yes |
| EmailBison | `EMAILBISON_API_KEY` + `EMAILBISON_BASE_URL` | Sending platform | Yes |
| Dynadot | `DYNADOT_API_KEY` | Buy domains | Yes (skip if you have inboxes) |
| Zapmail | `ZAPMAIL_API_KEY` | Create inboxes | Yes (skip if you have inboxes) |
| Kitt | `KITT_API_KEY` | Verify emails on lists you bring from elsewhere | Only if importing your own lists |

## Recommended paths

**Never run cold email before:**
1. `/cold-email-kickoff`
2. Follow its handoff (infrastructure setup or list building, depending on what you have)
3. `/pre-launch-qa` before you press start. Always.

**Experienced, switching to this stack:**
1. `/icp-builder` then `/offer-framing`
2. `/ai-ark-list-builder`
3. `/emailbison-campaign-launch`

**Debugging a campaign that isn't working:**
1. `/deliverability-triage` (rule out infrastructure first)
2. `/reply-classification` (are the replies you get positive?)
3. `/offer-framing` (volume is fuel, not the fix: offer, then framing, then audience)

## Directory layout

```
cold-email-playbooks/
  README.md
  .env.example          # template for your API keys
  docs/roadmap.md       # "which skill do I need right now" map
  skills/
    <skill-name>/
      SKILL.md          # the skill definition (required)
      scripts/          # runnable code (npx tsx)
      references/       # deeper docs
  profiles/             # YOUR profile.yaml + outputs (gitignored, never ships)
```

Every skill folder is self-contained: copy one folder out and it still works on its own.

## A note on ethics

Cold email is legal when done right, and it only stays effective if you treat inboxes with respect. Don't spam. Don't email consumers. Honor opt-outs instantly. Include a real physical address. Send emails you'd be glad to receive.

## Credit

The structure of this repo is inspired by [GrowthEngineX's cold outbound skills](https://github.com/growthenginenowoslawski/coldoutboundskills) by Eric Nowoslawski, which proved that a skills library like this is the right shape for sharing an outbound system. The doctrine, stack, and code here are my own.

## License

MIT. Use it, fork it, profit from it. Attribution appreciated but not required.
