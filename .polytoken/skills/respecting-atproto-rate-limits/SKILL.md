---
name: respecting-atproto-rate-limits
description: AT Protocol rate limits and 429 backoff discipline — hosted Bluesky PDS quotas (3,000 req/5 min per IP global, getRepo 6,000/5 min, createSession 30/5 min + 300/day, repo writes 5,000/hour weighted), rate-limit headers, and polite paging. Load before scripting any atproto API automation or goat CLI work.
polytoken:
  tags: [atproto, ops]
---

# respecting-atproto-rate-limits — the numbers and the discipline

Scope: **hosted Bluesky PDS / bsky.social** unless noted. Self-hosted PDS deployments may configure differently. AppView endpoints have **no published numeric quotas** — never fabricate numbers for them; if throttled on `api.bsky.app`, contact Bluesky.

## limits

| bucket | limit |
|---|---|
| overall API, per IP | 3,000 req / 5 min (`getRepo` excluded) |
| `com.atproto.sync.getRepo`, per IP | 6,000 / 5 min |
| `com.atproto.server.createSession`, per account | 30 / 5 min **and** 300 / day |
| `com.atproto.server.createAccount`, per IP | 100 / 5 min |
| `com.atproto.identity.updateHandle`, per account | 10 / 5 min and 50 / day |
| repo writes, per account | 5,000 / hour and 35,000 / day — weighted: create=3, put=2, delete=1 |

AppView (`api.bsky.app`, cached mirror `public.api.bsky.app`) is unauthenticated-only and throttled separately, with no public numbers.

Source: https://docs.bsky.app/docs/advanced-guides/rate-limits · implementation: `packages/pds/src/rate-limits.ts` in bluesky-social/atproto (PR #5082).

## headers and 429 handling

Rate-limited responses carry `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` (unix seconds), and `RateLimit-Policy`. On 429: sleep `Retry-After` seconds if present; otherwise sleep until `RateLimit-Reset` plus jitter, retry **once**, then back off hard (exponential with a cap).

## the discipline

1. **Cache aggressively.** Anything fetched twice should have been cached once.
2. **Persist sessions.** Never call `createSession` per command — each login burns the 30/5-min and 300/day account buckets. `goat` caches its session for you.
3. **One CAR export beats paging.** Whole-account reads: a single `goat repo export` (one unauthenticated `getRepo` call), never pages of `com.atproto.repo.listRecords` (per-collection, cursor-managed, limit max 100 / default 50). See `using-goat`.
4. **Page politely when unavoidable**: limit 100, sleep between pages, persist cursors so restarts resume instead of restarting from zero.
5. **Fan-out reads belong in indexes.** Cross-account interaction/engagement queries go to third-party indexes — `constellation`, `slingshot` — not N×M loops over PDS APIs.
