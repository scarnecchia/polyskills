---
name: microcosm-patterns
description: Build AT Protocol apps with Microcosm services — orientation plus patterns for composing Constellation, Slingshot, Spacedust, and UFOs. Use when building or architecting any atproto/Bluesky app, or working with DIDs, AT-URIs, lexicons, or PDS records — even if the user doesn't name Microcosm. Routes to the per-service skills and covers how they fit together.
polytoken:
  tags: [atproto]
---

# microcosm patterns — building on the AT Protocol

## the mental model

Users own **repositories** of JSON records, identified by a permanent **DID** and a human-readable **handle** (a DNS name). Records are organized into **collections** defined by **lexicon** schemas (e.g. `app.bsky.feed.post`). A user's **PDS** (Personal Data Server) hosts their repo, handles auth, and syncs changes to **relays**, which produce a firehose of events. **AppViews** consume that firehose to build products — feeds, search, notifications. Identity is location-independent: a DID resolves to the current PDS, so users can migrate without losing their data or social graph.

For deeper grounding: https://atproto.com/guides/understanding-atproto

## what's available to you

**Microcosm services** — free, unauthenticated infrastructure that indexes the entire AT Protocol network (not just Bluesky):

- **Constellation** — backlink index for engagement data (likes, reposts, follows, replies). Invoke `/protopack:constellation`.
- **Slingshot** — fast record fetching and identity resolution. Invoke `/protopack:slingshot`.
- **Spacedust** — real-time WebSocket firehose of interactions. Invoke `/protopack:spacedust`.
- **UFOs** — discover what lexicons/apps exist in the network. Invoke `/protopack:ufos`.

**Core protocol skills** — fundamentals and CLI tooling:

- **understanding-atproto** — identity chain, AT-URIs, XRPC, records, and auth model. Invoke `understanding-atproto`.
- **respecting-atproto-rate-limits** — quotas and 429/backoff discipline for any atproto scripting. Invoke `respecting-atproto-rate-limits`.
- **using-goat** — the `goat` CLI: whole-account bulk export, targeted reads, writes. Invoke `using-goat`.
- **writing-atproto-lexicons** — author, validate, and publish lexicon schemas. Invoke `writing-atproto-lexicons`.
- **tapping-the-firehose** — network-wide live event streaming from relays. Invoke `tapping-the-firehose`.
- **administering-a-pds** — PDS inspection, account enumeration, and account ops. Invoke `administering-a-pds`.

**MCP tools** — available directly in your tool list:

- **pdsx** — AT Protocol record CRUD (list, get, create, update, delete), auth, batch operations
- **pub-search** — search published writing across Leaflet, Whitewind, and other atmosphere platforms. Invoke `/protopack:pub-search`.

**Deployment:** **wisp.place** — deploy static sites to the AT Protocol. Invoke `/protopack:wisp`.

**Protocol docs & lexicon schemas** — read these directly (WebFetch) rather than relying on a bundled docs index:

- Concepts & guides: https://atproto.com/guides/overview, glossary at https://atproto.com/guides/glossary
- Specs (records, repos, lexicon, NSID, AT-URI): https://atproto.com/specs/atp
- Bluesky API & lexicon reference: https://docs.bsky.app
- Canonical lexicon JSON (`app.bsky.*`, `com.atproto.*`): https://github.com/bluesky-social/atproto/tree/main/lexicons
- To inspect an unfamiliar lexicon live, fetch a real record of that collection and read its shape (use `/protopack:ufos` to discover which collections exist, then `/protopack:slingshot` to fetch a sample).

## the compose pattern

Most atproto apps combine three services:

1. **Constellation** — historical queries ("how many likes?", "who follows?")
2. **Slingshot** — hydrate references into full records and identities
3. **Spacedust** — real-time updates via WebSocket

Typical flow: get initial counts from Constellation, resolve identities/records via Slingshot, then open a Spacedust WebSocket to keep things live.

### example: engagement counters

1. Fetch like/repost counts from Constellation's `getBacklinksCount` (parallel requests, one per source type per post URI)
2. Resolve author identities via Slingshot's `resolveMiniDoc` to get handles and PDS URLs (avatars/display names live in the profile record — fetch it via `getRecordByUri`)
3. Open a Spacedust WebSocket filtered to the post URIs + wanted sources to increment/decrement counts live

## writes and listRecords

Go through the user's PDS directly — Slingshot is read-only and doesn't support `listRecords`. Get the PDS URL from `resolveMiniDoc`, then call `com.atproto.repo.listRecords` on that PDS. For writes, use **pdsx** or hit the PDS XRPC endpoints directly with auth.

## using the Bluesky public API

`public.api.bsky.app` is useful alongside Microcosm — especially for feeds, profiles, and content that Bluesky's AppView has already assembled.

**Works without auth:** `app.bsky.actor.getProfile`, `app.bsky.feed.getFeed`, `app.bsky.feed.getPostThread`, `app.bsky.feed.getPosts`, `app.bsky.unspecced.getPopularFeedGenerators`

**Requires auth or is heavily rate-limited:** `app.bsky.feed.searchPosts`, `app.bsky.feed.getTimeline`, `app.bsky.notification.*`

## API reference

For endpoint tables, parameter details, response shapes, and source format values across all Microcosm services, see [references/microcosm-api.md](references/microcosm-api.md).

## notes

- all Microcosm services are unauthenticated and support CORS — safe to call directly from client-side apps
- `public.api.bsky.app` also supports CORS
- for lexicons beyond `app.bsky.*`, use UFOs to discover what exists
- check each service's live docs for the latest API details
