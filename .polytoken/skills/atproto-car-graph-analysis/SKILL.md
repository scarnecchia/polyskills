---
name: atproto-car-graph-analysis
description: Safely turn whole-account AT Protocol CAR snapshots into locally cross-referenced graphs and, only after explicit confirmation, a budgeted mutation batch.
polytoken:
  tags: [atproto, ops]
---

# atproto-car-graph-analysis — snapshot, join, and guard the write

<polytoken-ref type="skill" name="using-goat"/>
<polytoken-ref type="skill" name="respecting-atproto-rate-limits"/>

## 1. Define the run before touching the network

Write down the source account(s), requested relationship, time/snapshot scope, candidate rule, exclusions, output directory, and intended mutation. Treat the result as a snapshot: record the retrieval time and source identifier, and do not silently mix snapshots from different runs. Run artifacts must never contain live credentials or operator data.

For a whole account, choose one unauthenticated repository CAR export (one `getRepo` call). Do not replace it with per-collection `listRecords` paging. If several accounts are required, make the account list explicit and cache each CAR.

## 2. Collect and decode

Export each selected repository to a run-specific, access-controlled working directory. Verify that the CAR exists and is non-empty before proceeding; retain the source name, retrieval timestamp, and a checksum if the analysis must be auditable. Never print tokens, passwords, session material, or `.env` contents.

Unpack the CAR into a separate run directory, preserving the decoded JSON records and commit metadata. Treat decoded files as untrusted input: inspect collection/type and required fields before joining, tolerate missing or malformed records, and keep the original export unchanged. A failed or partial export is a stop condition, not a reason to mutate.

## 3. Cross-reference locally

Build candidate sets from the decoded records with local `jq`, a small script, or SQLite. Normalize identities to DIDs and relationship targets to a canonical form; deduplicate by DID/record identity; reject empty, malformed, self, and unresolved targets. Keep a manifest of inputs, filters, exclusions, candidate count, and output hash.

For follow/block analysis, derive separate sets such as `following`, `followers` (when available in the chosen data/index), `blocked`, and `candidate`. Join locally to answer questions such as mutual follows, candidates already followed, and candidates excluded by prior blocks. A useful exclusion expression is conceptually `candidate - self - following - mutuals - already_blocked`; adapt it to the actual direction and policy, and document every assumption. Do not infer a relationship merely because an account appears in a post or because a handle resolves.

Prefer an index service for cross-account fan-out rather than an N×M loop of PDS reads. Follow the referenced rate-limit skill for unavoidable online lookups.

Before any write, produce a review artifact containing:

- total candidates, excluded counts by reason, and final DIDs;
- the exact local query/filter and input snapshot identifiers;
- a sample with resolved handles only as convenience (DIDs remain authoritative);
- uncertainty, malformed-record, and lookup failures;
- proposed operation and batch size.

## 4. Guarded bulk mutation (dry-run first)

**DRY-RUN is the default and must produce no authenticated write.** First render the exact operation list, counts, exclusions, batch partition, and estimated request/write cost. Stop if the list is empty, changed since review, contains duplicates, includes the actor themselves, violates the requested mutual/follow exclusions, or has unresolved identities. Re-run the exclusion join immediately before a write; never trust a stale candidate file alone.

Budget before batching: cost each intended mutation at its weighted units under the referenced rate-limit contract, include any required reads, and compare the total and per-batch cost with the currently applicable limits and the remaining budget reported by the rate-limit response headers. Reserve headroom for retries and choose a conservative batch size. Use the rate-limit contract for numeric limits and 429 handling; do not invent quotas for other endpoints. If the budget cannot be demonstrated, remain in dry-run.

A real mutation requires an explicit operator confirmation after the complete dry-run artifact is shown. Confirmation must identify the reviewed snapshot, operation, final count, exclusions, batch plan, and acceptance that blocking severs the follow relationship in both directions, unblocking does not restore it; the blocked account is not notified but will see the block state on the profile. A generic “continue” or confirmation from an earlier run is insufficient. If confirmation is absent or ambiguous, do not write.

After confirmation, execute one bounded batch at a time, persist successful and failed DIDs, and stop on a 429, authentication error, changed candidate set, or unexpected response. Retry only under the rate-limit contract; never blindly replay an uncertain batch. Re-check that every batch member still passes the exclusions, and report exact outcomes. A later batch requires the same unchanged-manifest and budget checks; do not expand scope mid-run.

## Credential and session hygiene

Source app-password values from environment references such as `~/.config/atproto/.env` (`ATP_DID` and `ATP_APP_PASSWORD`), with restrictive permissions, rather than embedding them in prompts, files, command arguments, process listings, or logs. Do not echo environment values. Follow `using-goat` and `respecting-atproto-rate-limits` for session reuse. Keep session state access-controlled, and scrub generated logs/artifacts if they could contain authorization headers or sensitive account data.
