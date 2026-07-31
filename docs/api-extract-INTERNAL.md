# API mechanics extract — INTERNAL, delete before publish

> Source material for writing the public scripts and API-reference skills.
> Extracted 2026-07-31 from the internal ai-ark-cli, kitt-verify scripts, and
> emailbison-cli. Contains no credentials, but references internal file paths.
> Remove this file (and PLAN.md) before the repo goes public.

## AI Ark

- Base: `https://api.ai-ark.com/api/developer-portal/v1`
- Auth: `X-TOKEN: <key>` header (NOT Bearer) + `Content-Type: application/json` on every call, GETs included.
- Endpoints: `POST /companies` (search), `POST /people` (search), `POST /people/export`
  (async paid export, max 10k/req, ~1 credit per record), `GET /people/export/{trackId}/inquiries/statistics`
  (poll), `GET /people/export/{trackId}/inquiries?page=&size=` (results), `GET /payments/credits` (balance).
  RESOLVED 2026-07-31: `/{trackId}/statistics` verified live (10-record test export polled to DONE
  and fetched successfully). The public script uses it, with `/inquiries/statistics` as a 404 fallback.
- Search body: `{account?, contact?, page (0-based), size}`; size 0-100 search, 1-10000 export.
- Filter shapes: SearchMatch fields (`industries`, `technologies`, `keyword`, titles...) use
  `{"any":{"include":{"mode":"SMART|WORD|STRICT","content":[...]},"exclude":{...}}}` — the doc'd flat
  `{any:{mode,content}}` form silently returns UNFILTERED results. AllAny fields (`location`, `seniority`,
  `domain`...) use `{"any":{"include":[...],"exclude":[...]}}`. Ranges: `{"type":"RANGE","range":[{"start":50,"end":200}]}`.
- Company keyword exclude needs the `sources` shape:
  `{"any":{"exclude":{"sources":[{"mode":"WORD","source":"DESCRIPTION"},...],"content":[...]}}}`;
  source enum NAME|KEYWORD|SEO|DESCRIPTION|INDUSTRY. Wrong shape → 401; wrong source value → 400.
- Export flow: POST → `{trackId, state:"PENDING"}` → poll every ~10-30s (409 = still processing, retry)
  until state DONE/COMPLETED/FAILED → page `/inquiries?page=N&size=100` until `last:true`.
  Envelope is Spring-style `{content:[], last, totalElements}`. Email at `content[i].email.output[0].address`.
- `webhook` field is REQUIRED on export (400 without) — pass a placeholder URL you control and poll.
- Gotchas for the public docs: person-level keywords unreliable → put keywords on `account.keyword`;
  `job_duration` is in MONTHS; invalid department value silently returns 0 results; results are NOT
  randomly ordered (worst matches cluster at the back — inspect the last pages for quality);
  no free count endpoint (a size-1 export reads totalElements for ~1 credit).
- Rate limits: 5/sec, 300/min, 18000/hr; on 429 back off exponentially.
- Env: `AI_ARK_API_KEY`.

## Kitt

- Single endpoint: `POST https://api.trykitt.ai/job/verify_email`, header `x-api-key: <key>`,
  body `{"email":"...","realtime":true,"treatAliasesAsValid":true}`.
- Read `validity` (fallback `displayText`): `valid` usable, `valid-risky` = catch-all, `invalid` drop.
- Concurrency 3 max (realtime API throttles hard); retry up to ~12 attempts, backoff `min(20s, 3s*attempt)`.
- 402 is OVERLOADED: throttle OR out-of-credits. Disambiguate by body text containing fund/credit/balance
  → stop gracefully (resumable); otherwise retry. Credit exhaustion can also arrive as a raw 500 —
  check EVERY non-2xx body for the funds keywords before retrying.
- Write state to disk after every chunk (resumable); skip already-verified on resume; cap per run.
- Public env var: `KITT_API_KEY` (internal repo has legacy TRYKITT_API_KEY/KITT_API_KEY duplication —
  public standardizes on KITT_API_KEY).

## EmailBison

- Base URL is per-instance (white-label), no default: `EMAILBISON_BASE_URL`. Auth `Authorization: Bearer <key>`;
  keys are hard-scoped per workspace. Workspace creation is UI-only.
- AUTH FAILURES LOOK LIKE SUCCESS: bad key → 200-shaped `{"data":{"success":false,"message":...}}`.
  If `data` is an object where an array is expected → auth/shape error, never "zero results".
- Pagination: 15/page ALWAYS (`per_page` ignored). Loop `?page=N` to `meta.last_page`; `meta.total` on page 1.
  Exactly-15 results = presumptive page-1-only bug. Hard cap 1000 pages; beyond that use
  `?pagination_type=cursor` + `meta.next_cursor`. EXCEPTION: `GET /campaigns/{id}/sequence-steps` is
  unpaginated (no meta → take page 1 and stop; `?page=2` returns the same rows forever).
- Campaigns: `POST /api/campaigns {"name","type":"outbound"|"reply_followup"}` → draft.
  `PATCH /api/campaigns/{id}/update` (settings), `/pause`, `/resume` (THE universal activation —
  no /activate or /start exists; `{"status":"active"}` via update is silently ignored).
  Resume prerequisites: schedule + ≥1 step + leads + senders, else opaque "This campaign is incomplete".
- PATCH update RESETS unspecified booleans — always re-send the full boolean set
  (`plain_text`, `open_tracking`, `can_unsubscribe`, `reputation_building`, `include_auto_replies_in_stats`)
  then GET and diff. House defaults: open_tracking false, auto-replies excluded from stats, limits ≥1000,
  plain_text true for outbound / ALWAYS false for reply_followup (clickable calendar anchor).
- Sequence steps: `POST /api/campaigns/{campaign_id}/sequence-steps {"title","sequence_steps":[...]}` —
  all variants of a step in ONE call; first item primary, rest `"variant":true`.
  `PUT /api/campaigns/sequence-steps/{SEQUENCE_ID}` where SEQUENCE_ID is the CAMPAIGN's sequence_id
  (from GET /campaigns/{id}), NOT a step id. PUT body needs top-level `title` + each step carrying all 9
  fields (id, order, email_subject, email_body, wait_in_days, active, variant, variant_from_step_id,
  thread_reply) — missing any → silent 500.
  Traps: reads return `variant_from_step`, writes need `variant_from_step_id`; PUT silently CLEARS
  variant parent links (edit variants by DELETE + re-POST, never PUT); PUT prepends "Re: " to
  thread_reply subjects (send bare); sent variants can't be deleted (pause → deactivate → resume);
  deactivating a variant on a running campaign 422s.
- Leads: `POST /api/leads/create-or-update/multiple` (bulk upsert, ~140/batch),
  `POST /api/campaigns/{id}/leads/attach-leads {"lead_ids":[...]}` (batches of 500, idempotent),
  `DELETE /api/campaigns/{id}/leads` (ids in BODY). `custom_variables` MUST be `[{name,value}]` array
  (flat map → 422); names UPPERCASE on write, lowercase on read; never name one COMPANY (collides with
  native merge tag). Bounced leads refuse attach (422); in_sequence leads need move with
  `target_campaign_id`, which is async and half-completing — verify then detach source.
  Platform `unverified` flag is meaningless. Scale: concurrency 10 + 500ms delay ≈ 12 leads/sec.
- Senders: `GET /api/sender-emails?page=N` (workspace), `GET|POST /api/campaigns/{id}/attach-sender-emails
  {"sender_email_ids":[...]}`. Zero senders = silently sends nothing. Capacity = Σ daily_limit connected.
- Stats: `POST /api/campaigns/{id}/stats` (POST not GET); `GET /api/campaigns/{id}/line-area-chart-stats?start_date=&end_date=`
  (both required; the only true daily-volume read); `GET /api/campaigns/{id}/replies?folder=bounced` for bounce reasons.
- Schedule: `POST /api/campaigns/{id}/schedule` with flat day booleans + start_time/end_time/timezone +
  REQUIRED `save_as_template:false`. Schedule `status` unreliable — `emails_sent > 0` is proof of life.
- Variables in copy: `{{DOUBLE_CURLY_UPPERCASE}}`; native tags FIRST_NAME, COMPANY, SENDER_FIRST_NAME;
  `<br>` for line breaks in HTML bodies.

## Internal bugs found while extracting (do NOT replicate publicly)

1. ai-ark-cli env loader has a hardcoded personal Windows path — strip.
2. Statistics endpoint discrepancy (above) — verify live before shipping export script.
3. emailbison-cli `sequence-steps-update` passes a step id where the API needs the campaign's
   sequence_id — fix in public version.
4. ai-ark-cli builds `contact.keyword` filters though the runbook says person keywords don't work —
   public docs teach `account.keyword` as the reliable path.
