---
name: understanding-atproto
description: AT Protocol fundamentals — identity chain (handle → DID → PDS), AT-URI grammar, XRPC query/procedure split, records and lexicon stability, CAR/MST repos, and app-password vs OAuth auth. Use when working with atproto, Bluesky, DIDs, AT-URIs, or PDS APIs and you need the protocol model right.
polytoken:
  tags: [atproto, ops]
---

# understanding-atproto — the protocol model

## identity chain

A handle resolves to a DID, and the DID doc names the PDS. Verify **both directions**:

1. **handle → DID**: DNS TXT record at `_atproto.<handle>` containing `did=did:plc:...`, or HTTPS well-known at `https://<handle>/.well-known/atproto-did` (plain-text body).
2. **DID → DID doc**: `https://plc.directory/<did>` for `did:plc:` identities. The doc's `service` array holds the PDS entry with id `#atproto_pds`.
3. **verify backwards**: the DID doc's `alsoKnownAs` must contain `at://<handle>`. If either direction fails, the identity is misconfigured.

Prefer DIDs in stored references — handles are mutable, DIDs are not. Resolve handles fresh at use time. Specs: https://atproto.com/specs/handle · https://atproto.com/specs/did

## AT-URIs

`at://<authority>/<collection>/<rkey>` — authority is a DID (preferred) or handle. rkeys are case-sensitive. No trailing slashes, no duplicate slashes, 8 KiB max URI length. https://atproto.com/specs/at-uri-scheme

## XRPC

Plain HTTP with lexicon-typed routes at `/xrpc/<nsid>`. `GET` is a **query** (safe, cacheable); `POST` is a **procedure** (state-changing). Errors are JSON `{"error": "<code>", "message": "..."}`. A 429 means back off — see `respecting-atproto-rate-limits`. https://atproto.com/specs/xrpc

## records and repos

A repo is an MST (Merkle Search Tree) of records; the serializable export format is a CAR file. Each record is JSON with a `$type` field naming its NSID. Lexicon constraints are **stable**: a breaking change requires a new NSID, never an in-place mutation of existing constraints. Overview: https://atproto.com/guides/understanding-atproto

For whole-account data, export the repo once instead of paging record APIs — see `using-goat`.

## auth

- **App passwords**: revocable, per-device passwords generated in the app. The right choice for scripts, CLIs, and agents — what `goat` uses.
- **OAuth**: for end-user applications. DPoP-bound tokens mandatory, nonces, `atproto` scope; short-lived access tokens plus refresh. https://atproto.com/specs/oauth
- **Legacy sessions**: `com.atproto.server.createSession` / `refreshSession` with refresh-token rotation. Acceptable for personal automation, but persist the session — never re-login per command (rate limits bite).
- **Service auth**: JWTs signed by the account or service key, bound to an audience (`aud`) and lexicon method (`lxm`); when a PDS should forward a call to another service, send `atproto-proxy: <did>#<service-id>`.

Auth guide: https://atproto.com/guides/auth

## tooling map

Record CRUD: pdsx MCP tools. Bulk export and CLI work: `using-goat`. Limits discipline: `respecting-atproto-rate-limits`. Live streams: `tapping-the-firehose`. Schema authoring: `writing-atproto-lexicons`. PDS ops: `administering-a-pds`.
