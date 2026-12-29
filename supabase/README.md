# tokenmunchers backend (Supabase)

The database schema, row-level security (RLS), scheduled jobs and Edge Functions behind [tokenmunchers](../README.md).

Production project: `tokenmunchers` (`fywgkzqgtitpwijweojk`, us-east-2).

## Architecture

```
OMP plugin ──POST /functions/v1/ingest──▶ ingest  ──rpc ingest()─────────▶ Postgres ──Realtime──▶ dashboard
           ──POST /functions/v1/history─▶ history ──rpc ingest_history()──┘   │
munch ─────POST /functions/v1/ingest──────┘                                    ├─ pg_cron: rollups, retention, presence
munch desktop / munch backfill ──POST /functions/v1/contributions─▶ contributions ──rpc publish_contributions()─▶ Postgres
```

- The Edge Functions check every field of a request against an allowlist and hash the API key. They then call `security definer` functions with the secret key. No client role can write usage data.
- `munch` (the [local proxy](../proxy/README.md)) is a second client of `ingest`. It uses the same API key and sends only `usage` events, one per call it sees; it sends no `session_start`, `heartbeat` or `session_end`. Presence still works, because `ingest` also marks a session live from a fresh main-agent usage event.
- Each API key is limited to 600 hits per minute, shared between `ingest`, `history` and `contributions` (history and contribution requests count as 10).
- Measured on the live project: an ingest round trip takes ~0.2–0.3 s warm. From a model call finishing to the dashboard showing it takes 0.45–1.0 s.

## Data model

| Object | Contents | Retention |
| --- | --- | --- |
| `allowlist` | Invited emails. Sign-up is rejected unless the email is listed. | Managed by hand |
| `profiles` | Handle, display name, avatar. Created by a trigger on sign-up. | Until account deletion |
| `api_keys` | SHA-256 hash and a display prefix. The plaintext `tm_…` key is shown once, when created. | Until revoked or deleted |
| `usage_events` | One row per reported ingest call. The OMP plugin reports calls from inside OMP; `munch` reports supported calls routed through its local proxy. Feeds Realtime, the activity feed, and the today/week totals. | Until the start of UTC day today−8 |
| `usage_daily` | Daily totals per user, provider, model and subagent flag, computed from `usage_events` | Forever |
| `usage_history` | Imported pre-install OMP daily totals per user and device (`/munch backfill` inside OMP) | Forever (each import replaces that device's previous one) |
| `collector_contributions` | Permanently owned Claude Code/Codex canonical metadata, nullable accounting, history/live partition and supersession reservations | Until account deletion; source cleanup never deletes accepted rows |
| `usage_daily_all` (view) | OMP `usage_daily` + `usage_history` + published collector contributions, with unknown-propagating sums, spend coverage and quality flags | n/a |
| `live_sessions` | Presence. A user is live if a heartbeat arrived in the last 90 s. | Pruned after 10 min |

Deleting an account cascades to every row the user owns.

### Why the retention windows line up

`ingest` rejects events older than 7 days, so a late event (from a retry queue) always lands on a UTC day between today−7 and today. Every 10 minutes, the `tokenmunchers-rollup` job recomputes the daily totals for exactly those days. Raw rows are kept until the start of today−8, so a recomputed day always still has all its raw rows. A recompute therefore never replaces a correct daily total with a partial one.

The OMP plugin avoids overlap by uploading history only for calls made before that machine's first live event. Codex and Claude backfill use the contributions ledger instead and require an independently verified pre-proxy window.

### Read access

Members (signed-in users whose profile exists) can read every usage table, view and leaderboard function, plus other members' profiles. Each user can read only their own API keys. Clients have no write access to usage data, cannot read private staging tables, and cannot call `ingest`, `ingest_history` or `publish_contributions`.

The Discord bot operates under a dedicated, read-only role (`tokenmunchers_discord_reader`) with no direct table access and no access to member-only functions. It can only execute the security-definer wrapper `public.discord_leaderboard(p_period)`.
### Functions

| Function | Callable by | Description |
| --- | --- | --- |
| `leaderboard_since(timestamptz)` | Members | OMP raw events (up to 7 days back) plus collector contributions since the original timestamp |
| `leaderboard(p_days int default 7)` | Members | `leaderboard_since(now() − p_days)`, with `p_days` clamped to 1–7 |
| `leaderboard_all_time()` | Members | OMP history, past daily rollups and today's raw events, plus published collector contributions once |
| `recent_activity(p_user_id uuid default null)` | Members | Newest 50 calls across members or newest 25 for the specified member, combining ingest events and committed live exact Claude Code/Codex requests labeled by source |
| `create_api_key(label)` | Members | Creates a key and returns its plaintext once |
| `delete_my_account()` | Members | Deletes the caller's auth user (cascades) |
| `ingest(key_hash, events)` | `service_role` | Stores usage events, updates presence, applies the rate limit |
| `ingest_history(key_hash, action, device_id, reset, rows)` | `service_role` | History status and uploads |
| `publish_contributions(key_hash, request)` | `service_role` | Stages and atomically publishes collector metadata; canonical IDs are permanently deduplicated per user/harness |
| `discord_leaderboard(p_period)` | `tokenmunchers_discord_reader` | Aggregated period totals (`today`/`week`/`all`); zeros only for profiles with no usage, never for unknown accounting |

### Scheduled jobs (pg_cron)

| Job | Schedule | Action |
| --- | --- | --- |
| `tokenmunchers-rollup` | Every 10 min | Recomputes `usage_daily` for today−7 to today |
| `tokenmunchers-retention` | Daily 03:15 UTC | Deletes raw events before today−8 and old rate-limit windows |
| `tokenmunchers-stale-presence` | Every 5 min | Removes sessions with no heartbeat for 10 min |

## Edge Functions

All three functions authenticate API keys themselves (`Authorization: Bearer tm_…`), so they're deployed with `verify_jwt = false` (see [`config.toml`](config.toml)). Shared helpers live in [`functions/_shared/`](functions/_shared/common.ts).

### `POST /functions/v1/ingest`

The body is one event, or `{ "events": [...] }` with up to 100 events. The body can be at most 64 KB. Event kinds are `usage`, `session_start`, `heartbeat` and `session_end`; the field allowlist is in [`functions/ingest/index.ts`](functions/ingest/index.ts). Usage events must be less than 7 days old.

| Status | Meaning |
| --- | --- |
| 200 | `{ accepted, inserted }`. Repeated `event_id`s are accepted but not inserted. |
| 400 | Invalid body or event (`index` and `detail` say which). Nothing is stored. |
| 401 | Unknown or revoked key |
| 413 | Body too large |
| 429 | Rate limited |

### `POST /functions/v1/history`

```jsonc
{ "action": "status", "device_id": "<uuid>" }
// → { "first_event_at": "<timestamp>|null", "device": { "rows", "days", "total_tokens", "uploaded_at" } }

{ "action": "upload", "device_id": "<uuid>", "reset": true, "rows": [ /* ≤ 1000 */ ] }
// → { "written": n }
```

A row has `day`, `provider`, `model`, `is_subagent`, `call_count`, the four token counts and `cost_usd`; unknown fields are rejected. `reset: true` deletes this device's previous upload first. The plugin sets it on the first chunk of each import. Bodies can be at most 256 KB.

### `POST /functions/v1/contributions`

The [Munch desktop collector](../proxy/README.md#desktop-accounting-pilot) posts eligible local Claude Code and Codex requests here. `munch backfill` uses the same endpoint in append-only mode for [Codex](../proxy/README.md#codex-history-backfill) and [Claude Code](../proxy/README.md#claude-code-history-backfill). Backfilled records count in leaderboard totals but do not appear in Activity. The retired native collectors' accepted usage remains in the ledger. Proxy-routed calls use `ingest`; the OMP plugin uses `ingest` and `history`.

`recent_activity` reads committed contributions directly without a second ledger. It excludes historical, reconstructed, scoped-identity and superseded rows, and explicitly applies the UTC cutoff (start of UTC day today−8) only to collector activity, without expiring contributions from the ledger. Ingest activity relies on the existing `usage_events` retention policy. The dashboard polls it roughly every 5 minutes while the tab is visible; the collector table isn't published through Realtime and contributions don't create **Live now** presence. Ingest activity still streams over Realtime.

An observation may publish `is_subagent: null` when its source can't tell main from subagent usage; munch desktop collection always does. The stored observation keeps the null, but leaderboards, daily totals and `recent_activity` count such calls as main.

Each request includes `device_id` (stable source-isolated UUID), `harness` (`claude-code` or `codex`) and `snapshot_id` (UUID retained across exact retries). The first begin registers an immutable source cutoff and harness; another cutoff/harness for that device returns `409 cutoff_conflict`.

```jsonc
{ "action": "begin", "device_id": "<uuid>", "harness": "codex", "snapshot_id": "<uuid>",
  "cutoff": "2026-10-27T12:00:00.000Z", "chunk_count": 2 }
// → { "ok": true, "action": "begin", "snapshot_id": "<uuid>" }
{ "action": "chunk", "device_id": "<uuid>", "harness": "codex", "snapshot_id": "<uuid>",
  "index": 0, "observations": [ /* normalized metadata */ ],
  "superseded_canonical_ids": [], "identity_aliases": [] }
// → { "ok": true, "action": "chunk", "snapshot_id": "<uuid>" }
{ "action": "commit", "device_id": "<uuid>", "harness": "codex", "snapshot_id": "<uuid>" }
// → { "ok": true, "action": "commit", "snapshot_id": "<uuid>", "accepted": 123, "committed": true }
```

For `munch backfill`, `begin` also includes `"backfill_from": "<UTC timestamp>"`. The source's mode and its inclusive `backfill_from` and exclusive `cutoff` are immutable. Only observed requests with four complete token counts and unknown cost commit as history; corrections are rejected. Codex requires a response identity and a session ID. Claude requires the raw `req_…` canonical request ID and raw `msg_…` `response_id`, with null session and parent IDs. The optional `response_id` is reserved for this backfill mode.

Previously accepted or retired identities are skipped across all sources, including retired Claude `request:` and `message:` keys and previously accepted Claude backfill response IDs. Candidates on UTC dates with active reconstructed contributions for the same harness are withheld; Claude also withholds dates with active scoped identities that cannot be joined. `accepted` is the number inserted by the original commit and is returned unchanged on exact replay. This ledger does not deduplicate against proxy ingest: the operator must independently establish a pre-proxy window.

- **Bounds:** streaming UTF-8 body limit 256 KiB before parsing, at most 1,000 chunks, and 1–500 combined observations/correction entries per chunk. Empty snapshots use `chunk_count: 0` and no chunks. Maximum four pending snapshots per user; abandoned staging expires after seven days on the next begin. Begin/commit receipts and exact chunk digests persist; committed chunk payloads are cleared. Requests share the API-key rate budget.
- **Projection:** all normalized fields are required: `harness`, `canonical_id`, `identity_strength`, `grain`, `timestamp`, `interval_start`, `interval_end`, `provider`, `model`, `session_id`, `parent_session_id`, `is_subagent`, four token fields (`input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens`), `call_count`, `cost_usd`, `cost_basis`, `quality`. Local `diagnostics`, paths, cursors and raw source content are forbidden. Unknown keys reject the entire chunk. See [validator](functions/contributions/validation.ts) for exact caps/enums: IDs ≤512 characters, provider ≤64, model/session IDs ≤128, token/call values nullable nonnegative safe integers ≤1e9, cost nullable finite USD ≤10,000. `cost_basis: unknown` iff cost is null. Provider/model unknowns use `"unknown"`.
- **Attribution:** timestamps are valid UTC ISO strings at/after 1970, no more than five minutes in the future. Timestamp-null observations and `session_summary` grains are withheld, not assigned invented days. Reconstructed intervals require both endpoints on the recorded UTC date, ordered endpoints, reconstructed quality and null calls; cutoff-straddling intervals reject at commit. Original `timestamp < cutoff` is history; equality/after is live. Both live and history share the same canonical contribution table, with no seven-day age restriction.
- **Atomicity/retention:** chunks never affect published totals; commit checks every chunk then publishes in one transaction. Neither mode deletes entries absent from the new snapshot. Exact replay is idempotent, changed chunks return `409 snapshot_conflict`, and an older uncommitted snapshot cannot overwrite a newer committed one (`409 stale_snapshot`).
- **Ownership:** canonical keys are `(user_id, harness, canonical_id)` and retain their owning source UUID. A normal (non-backfill) snapshot upserts same-source entries and receives `409 ownership_conflict` for identities accepted by another normal source or reserved by another source. The exception is an accepted identity owned by another backfill source: the normal snapshot leaves that row untouched but includes the observation in its `accepted` receipt, which counts all submitted observations. A valid alias may retire the normal source's request identity in favor of an active backfill response; cross-source supersession is still rejected. Append-only backfill skips already accepted or reserved identities. Scoped/weak identities cannot prove independently renamed/forked archive equivalence.
- **Corrections only:** optional `superseded_canonical_ids` atomically tombstones same-owner reconstructed intervals when newer evidence proves overlap. Retirement reservations persist even if the original interval never reached the server: no fabricated observation is stored, a late same-owner interval stays excluded, and another owner cannot claim the identity. Requests cannot be arbitrarily removed. Optional `identity_aliases: [{from,to}]` upgrades a same-owner request-strength fallback to a response-strength observation in the same snapshot; source IDs stay reserved, aliases cannot chain/cycle or retarget, and late fallback replays never resurrect them. Corrections are permanent evidence-led ledger state, never inferred from missing source files. Aliases/supersession collisions reject the entire commit. Newly discovered conflicts in previously accepted strong-response metadata are surfaced locally; this protocol does not silently retract prior accepted requests.
- **Rate limits:** every contributions request costs 10 of the API key's 600 hits per UTC minute window, shared with OMP `ingest`/`history` (so one minute fits begin plus 59 chunks). A limited request returns `429` with `Retry-After: <seconds>` and the same integer in the body, `{ "error": "rate_limited", "retry_after_seconds": 1..60 }`, computed as the whole seconds until the current window resets. Limited requests still count against that window, and there is no bypass. Clients wait out the window, then retry the same request (same snapshot, same chunk), not chunk zero; staged chunks and receipts persist while waiting. `429 staging_limit` (four pending snapshots) has no `Retry-After` because it clears only when snapshots are committed or expire.
- **Status:** `400` invalid body/observations/incomplete snapshot, `401` invalid/revoked key, `409` ownership/cutoff/snapshot/supersession/alias conflicts or stale snapshot, `413` oversized body, `429` shared rate limit (with `Retry-After`) or staging limit (without), `502` storage failure. Do not drop ownership errors or replace source IDs to bypass them.

### Nullable totals and accounting quality

Unknown is absorbing in the existing daily and leaderboard totals: a missing output/cost/call count is `null`, not zero or a silently partial sum. Quality flags are `has_unknown_tokens`, `has_unknown_cost`, `has_unknown_calls`, `has_estimated_cost`, `has_reconstructed`. `usage_daily_all` and the member leaderboard RPCs also return `known_cost_usd` (sum of priced rows, `null` if no rows were priced, with actual zero retained) and `unpriced_tokens` (zero if none are unpriced, `null` if any unpriced row has an unknown token count). The dashboard shows known spend with unpriced token coverage and **Unknown** for all-unpriced usage, with estimates labeled separately. Imported OMP history cost is marked estimated, and collector estimated USD is not an invoice. Reconstructed intervals are not fabricated calls. The Discord contract still uses its existing strict totals.

### Parent-run validation and database smoke

No runtime checks are implied by the presence of these tests. From the repository root:

```bash
node --test supabase/test/contributions-validation.test.mjs
# With an installed Deno runtime:
deno check supabase/functions/contributions/index.ts
# Real PostgreSQL/WASM fallback when no server/psql/container is available:
npm install --prefix /tmp/tokenmunchers-db @electric-sql/pglite
PGLITE_MODULE_DIR=/tmp/tokenmunchers-db/node_modules node supabase/test/contributions-smoke.mjs
```

The permanent smoke harness executes every real migration and exercises staged RPC/rollups, replay, interruption, empty cleanup snapshots, committed payload clearing, staging-limit and seven-day staging expiry, partition equality, old post-cutoff recovery, cutoff/harness immutability, copied ownership, nullable output/cost/calls, evidence-led supersession (including before initial delivery), request/response alias upgrades, cross-chunk duplicates, stale snapshots, cutoff-straddling rejection, member/nonmember RLS, bot-role privileges, rate-limit reset timing and key revocation. The rate scenario stages begin plus 59 chunks inside one real minute window. It checks that the limited commit's `retry_after_seconds` equals the seconds remaining in that window, and that in-window retries stay limited and nothing publishes. It then sleeps exactly that long and commits the already-staged chunks. It aligns itself to the clock first, so the smoke takes up to about a minute longer. OMP raw-today/past-rollup/history accounting is seeded alongside collector metadata to check it still counts once. Only Supabase `auth.users`/`auth.uid`, cron scheduler functions and the Realtime publication are stubbed; real pgcrypto and PostgreSQL execute accounting SQL. The harness explicitly clears its synthetic rate-limit windows between independent scenario groups and ages abandoned staging to exercise normal begin-time expiry. PGlite's official [extension documentation](https://pglite.dev/extensions/#pgcrypto) provides `@electric-sql/pglite/contrib/pgcrypto`, and its [API](https://pglite.dev/docs/api) documents `exec`/`query`. Auth-provider integration, actual cron scheduling, Realtime transport, hosted Edge Function bearer requests, multi-connection races and deployed Supabase extension/role permissions still require a real Supabase environment. Fresh installs use all migrations; existing installs apply both `20261028000000_collector_contributions.sql` and `20261028010000_quality_accounting.sql` in order.

#### Scenario-to-regression map

These are available checks, not claims that any gate has run.

| Accepted scenario | Behavioral coverage |
| --- | --- |
| Reimport/replay; genuinely new child work versus copied prefixes | SQL smoke replay/ownership |
| Source cleanup and re-delivery | SQL smoke empty snapshot and late replay |
| Original timestamp, delayed pre-cutoff flush and old live recovery | SQL smoke cutoff equality, since-query and straddling rejection |
| Unknown output/provider/cost/calls, estimates, subagents and reconstruction | `supabase/test/contributions-validation.test.mjs`; SQL nullable/quality/attribution cases; `dashboard/test/accounting.test.mjs`; `discord-bot/src/leaderboard.test.ts` |
| Legacy/modern transition, counter reset/overflow | SQL smoke permanent interval retirement |
| Historical snapshot spans multiple requests or loses acknowledgments | SQL smoke incomplete snapshot, changed chunk, duplicate identity and stale commit cases |
| Large snapshot exceeds one rate window | `supabase/test/contributions-validation.test.mjs` `Retry-After` response contract; SQL smoke 59-chunk burst with reset-timed commit resume |
| Archive copied to another installation | SQL smoke accepted and never-uploaded-retired identity ownership cases |
| Real-session reconciliation of final output | Requires authenticated real evidence; synthetic fixtures cannot establish final output |
| UI presentation and deployed transport | Actual dashboard browser smoke with clearly synthetic metadata; hosted authenticated endpoint/database/Realtime gates remain separate from the local SQL harness |



## Project setup

To run your own instance:

1. **Create a Supabase project** and link it (see [Deploying](#deploying)).
2. **Apply the migrations:** `supabase db push`. The pg_cron and pgcrypto extensions are enabled by the first migration.
3. **Deploy the Edge Functions:** `supabase functions deploy ingest history contributions`.
4. **Enable OAuth providers.** Authentication → Sign In / Providers → GitHub and/or Discord. Each needs an OAuth app on that platform, with the callback URL shown in Supabase. Turn **off** the Email provider; it isn't used.
5. **Set redirect URLs.** Authentication → URL Configuration: set Site URL to the dashboard URL. Under Redirect URLs, add the production URL and `http://localhost:3000/**`.
6. **Point the dashboard, plugin and munch at the project.** Use the dashboard's env vars (see the [dashboard README](../dashboard/README.md)). For the plugin, set `TOKENMUNCHERS_URL`, or change `DEFAULT_INGEST_URL` in [`plugin/src/config.ts`](../plugin/src/config.ts). For [munch](../proxy/README.md), run `munch login --url <ingest url>` or set `TOKENMUNCHERS_URL`.

### Inviting members

In the SQL editor:

```sql
insert into public.allowlist (email) values ('friend@example.com');
```

Use the email of the person's GitHub or Discord account. It must be lowercase.

### Provisioning the Discord bot database user

The Discord bot connects to PostgreSQL and reads aggregated leaderboard totals. It is intentionally sandboxed to the minimum necessary database privileges:

1. **Role and least privilege:**
   Migration `20261026000000_discord_leaderboard.sql` creates the `tokenmunchers_discord_reader` role as `NOLOGIN`. It is granted `USAGE` on schema `public` and `EXECUTE` on `public.discord_leaderboard(text)`.
   - The role has **no** `SELECT`, `INSERT`, `UPDATE`, or `DELETE` grants on any tables (`usage_events`, `usage_daily`, `profiles`, `api_keys`, `allowlist`).
   - The wrapper function `public.discord_leaderboard(p_period)` runs as `SECURITY DEFINER` with `SET search_path = ''`. Its execution is revoked from `PUBLIC`, `anon`, and `authenticated`.
   - The wrapper only exposes aggregated totals (`handle`, `display_name`, `total_tokens`, `subagent_tokens`, `cost_usd`) and strictly validates `p_period` (`today` for UTC day start, `week` for rolling 7 days, or `all` for all-time totals).

2. **Create a dedicated LOGIN role:**
   In the Supabase SQL Editor, provision a separate login user that inherits the reader role:

   ```sql
   CREATE ROLE tokenmunchers_bot WITH LOGIN PASSWORD 'strong-random-password' IN ROLE tokenmunchers_discord_reader;
   ```

   **Never** grant this user `SUPERUSER`, `BYPASSRLS`, `CREATEDB`, or `CREATEROLE`. Never use the Supabase `service_role` key or postgres administrative credentials for the Discord bot.

3. **Construct the connection string:**

   ```bash
   # Option A: Direct connection (requires IPv6 connectivity or Supabase IPv4 Add-on)
   postgresql://tokenmunchers_bot:<escaped_password>@db.<project-ref>.supabase.co:5432/postgres?sslmode=verify-full

   # Option B: Shared session pooler (for IPv4-only or unrouted IPv6 hosts)
   postgresql://tokenmunchers_bot.<project-ref>:<escaped_password>@<pooler_host>:5432/postgres?sslmode=verify-full
   ```

   - **Connection modes & hostnames:**
     - **Direct connection (port 5432):** Connect to `db.<project-ref>.supabase.co:5432` with username `tokenmunchers_bot` when IPv6 connectivity or the Supabase IPv4 Add-on is available. Direct Supabase database domains resolve to IPv6 addresses by default; on IPv4-only hosts or hosts without an IPv6 default route, connection attempts will fail with `ENETUNREACH`.
     - **Shared session pooler (port 5432):** For IPv4-only hosts or networks without IPv6 routing, connect via Supabase's shared session pooler on port `5432`. Obtain the exact pooler hostname from the Supabase Dashboard under **Connect → Session pooler** (e.g., `aws-0-<region>.pooler.supabase.com`); do **not** derive the pooler hostname from the AWS region name.
     - **Custom role pooler username:** Pooler connections require the username format `[role].[project-ref]` (e.g., `tokenmunchers_bot.<project-ref>`). Direct connections use plain `tokenmunchers_bot`.
   - **Prepared statements supported on port 5432:** Both direct and session pooler modes on port 5432 fully support prepared statements (`prepare: true`), which the bot requires.
   - **Transaction pooler (port 6543) incompatible:** Do **not** use Supabase transaction pooling on port 6543 because transaction poolers do not support prepared statements.
   - **Official documentation:** See the [Supabase Postgres Connection Guide](https://supabase.com/docs/guides/database/connecting-to-postgres) for upstream details on direct vs. session pooler modes and custom role username syntax.
   - **Password escaping:** If the generated password contains special characters (such as `@`, `:`, `/`, `?`, or `#`), URL-encode them (e.g. `@` becomes `%40`).
   - **Verified TLS:** Always require `sslmode=verify-full`. Do not omit `sslmode` or use `sslmode=require`, as omitting it allows plaintext and `require` may skip certificate verification. While `sslmode=verify-full` is standard in the connection URL, explicit driver TLS options verify the certificate chain and hostname in code.

4. **TLS Certificate Authority & Trust:**
   Connections to Supabase PostgreSQL instances use certificates issued by Supabase's production root Certificate Authority (`Subject: Supabase Root 2021 CA`, expires `2031-04-26 10:56:53 UTC`). Because Node.js does not bundle this CA in its default trust store, direct connections require trusted CA configuration to avoid `SELF_SIGNED_CERT_IN_CHAIN` errors.
   - **Automated bot trust:** The Discord bot automatically loads the official bundled Supabase production root CA (`discord-bot/certs/supabase-prod-ca.crt`) alongside Node's standard root certificates, maintaining strict TLS certificate chain validation and hostname verification (`rejectUnauthorized: true`).
   - **Official sources:**
     - Root CA download: [https://supabase-downloads.s3-ap-southeast-1.amazonaws.com/prod/ssl/prod-ca-2021.crt](https://supabase-downloads.s3-ap-southeast-1.amazonaws.com/prod/ssl/prod-ca-2021.crt)
     - Supabase Studio source references: [custom-content.json#L63](https://github.com/supabase/supabase/blob/master/apps/studio/hooks/custom-content/custom-content.json#L63) and [SSLConfiguration.tsx#L114-L121](https://github.com/supabase/supabase/blob/master/apps/studio/components/interfaces/Settings/Database/SSLConfiguration.tsx#L114-L121)
   - **Operator maintenance & rotation:** The bundled root CA certificate is valid through **2031-04-26**. On rotation or before expiration, replace `discord-bot/certs/supabase-prod-ca.crt` strictly from the official Supabase source and restart the bot process.
   - **Security rules:** Never disable TLS verification (`rejectUnauthorized: false`), never use `NODE_TLS_REJECT_UNAUTHORIZED=0`, and do not configure `NODE_EXTRA_CA_CERTS` inside `.env` (Node `--env-file` cannot evaluate it before internal TLS startup).

## Deploying

```bash
# One-time: install the CLI (or prefix every command with `npx supabase@latest`)
brew install supabase/tap/supabase

supabase login
supabase link --project-ref fywgkzqgtitpwijweojk   # asks for the database password

supabase db push --dry-run     # check what will be applied
supabase db push
supabase functions deploy ingest history contributions
```

Deploy server changes **before** publishing a plugin or Munch version that depends on them. Codex backfill requires [`20261122040000_codex_backfill.sql`](migrations/20261122040000_codex_backfill.sql) and Claude Code backfill requires [`20261122050000_claude_backfill.sql`](migrations/20261122050000_claude_backfill.sql), each with the matching `contributions` Edge Function. Both were deployed to production on 2026-11-22; apply and deploy them for your own instance as well.

Apply the database migrations **before** deploying a dashboard that uses `recent_activity` and spend coverage.

If `supabase migration list` shows versions that don't match the local file names (for example, migrations applied by hand in the SQL editor), fix the history table with `supabase migration repair --status applied|reverted <version>` before pushing. This only edits the history table and never runs SQL.

## Design notes

- **Ranking:** by tokens by default, with a Cost toggle. Subagent calls count by default, with a toggle to exclude them.
- **Presence** is the `live_sessions` table pushed over Realtime, rather than a Realtime presence channel. An Edge Function can't hold a presence connection open, and the table survives page reloads.
- **Rollups** run every 10 minutes instead of nightly. "Today" and "All time" combine daily totals with exact raw counts, so totals never lag behind the feed.
- **Cost** is what OMP reports for live events. Imported history uses OMP's stats estimates, which price subscription usage at public API rates.
