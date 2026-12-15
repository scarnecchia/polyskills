---
name: writing-atproto-lexicons
description: Author, validate, and publish AT Protocol lexicon schemas — NSID grammar rules, lexicon.garden discovery (garden.lexicon.browse, resolveLexicon), the goat lex authoring loop (new/lint/validate/diff/breaking/publish), and DNS TXT authority proof. Use when defining custom record types, NSIDs, or app vocabularies.
polytoken:
  tags: [atproto, ops]
---

# writing-atproto-lexicons — schema authoring and publishing

## NSID grammar

`<reversed-DNS-authority>.<name>` — at least 3 segments, 317 chars max total. Authority labels follow hostname rules; the final name segment is 1–63 chars, alphanumerics only, no leading digit, no hyphens, case-sensitive. https://atproto.com/specs/nsid

A lexicon is a JSON schema document: an NSID `id` plus `defs` with types and constraints. Records carry `$type`. Constraints are **stable** — a breaking change requires a new NSID, never an in-place mutation.

## discovery: lexicon.garden

- web routes: `/nsid/{namespace}` and `/lexicon/{DID}/{namespace}`; the homepage lists trending and recently-indexed schemas
- XRPC API: `garden.lexicon.browse` (NSID-prefix browsing with pagination and type filter) and `com.atproto.lexicon.resolveLexicon` (exact NSID fetch, with ETag support); `com.atproto.lexicon.validate` validates records against schemas
- an MCP integration exists

Wire-parameter details are unpublished — link to https://lexicon.garden/help/tools instead of inventing request shapes.

## authoring loop (goat)

```bash
goat lex new record <authority>.<name>   # scaffold from template; --list-templates shows schema types
# edit the JSON schema file...
goat lex lint                            # syntax, best practices, style
goat lex validate <path-or-at-uri>       # validate a schema file or a live record
goat lex diff                            # changes vs the live network
goat lex breaking                        # lexicon-evolution rule check
goat lex pull                            # fetch/update dependency schemas locally
```

Tip: to model an unfamiliar collection, fetch a real record (`goat record get`, or `slingshot`) and read its shape first.

## publishing

Schemas are ordinary records in the publisher's own repo: collection `com.atproto.lexicon.schema`, rkey = the NSID. Prove domain authority with a DNS TXT record at `_lexicon.<reversed-domain>` containing `did=did:plc:<your-did>` (one TXT record per namespace depth — see https://lexicon.garden/help/adding-lexicons).

```bash
goat lex publish                     # publishes; checks DNS authority by default
goat lex publish --update            # overwrite existing schema records
goat lex publish --skip-dns-check    # bypass the DNS proof — can clobber; deliberate use only
goat lex check-dns                   # find schemas missing DNS resolution
```

Published schemas then get indexed by lexicon.garden automatically.
