---
name: using-goat
description: goat — the official Bluesky atproto CLI for repo CAR export/unpack, record reads and writes, lexicon authoring, firehose streaming, PDS inspection, and account admin. Use for any atproto command-line work, especially bulk whole-account export via `goat repo export`.
polytoken:
  tags: [atproto, ops]
---

# using-goat — the atproto workhorse CLI

@skill:respecting-atproto-rate-limits

## install and auth

Homebrew `goat` · `go install github.com/bluesky-social/goat@latest` · release binaries and .deb on GitHub Releases. `goat --help` is the truth — upstream moves fast and has no docs dir.

Credentials come from the `.env` scaffold — never inline a password on the command line:

```bash
set -a; source ~/.config/atproto/.env; set +a
goat account login -u "$ATP_DID" -p "$ATP_APP_PASSWORD"   # -u accepts handle or DID
goat account check-auth    # verify the session
goat account logout        # wipe it
```

The session persists at `$XDG_STATE_HOME/goat/auth-session.json` (mode 0600, **cleartext** — upstream's own warning). Log in once; later commands reuse the cached session automatically.

## the bulk pattern (default for whole-account reads)

```bash
goat repo export <handle-or-did> -o acct.car   # ONE unauthenticated com.atproto.sync.getRepo call
goat repo unpack acct.car -o out/              # records as JSON files + _commit.json
find out/ -name '*.json' ! -name _commit.json -print0 | xargs -0 -n1 jq -c .   # filter locally
```

Filter and join locally with `jq`/`grep`/`sqlite`. Never page `com.atproto.repo.listRecords` for whole-account reads — the rate-limit skill explains why. CAR helpers: `goat repo ls <car>` (TSV rkey/CID), `goat repo inspect <car>` (commit metadata), `goat repo mst <car>` (tree structure).

**`goat repo import` uploads a CAR into the logged-in account — dangerous; deliberate use only.**

## targeted reads and writes

- one record from the network: `goat record get <at-uri>`
- one collection (pages of 100, TSV output): `goat record ls --collection <nsid> <handle-or-did>`
- which collections an account has: `goat record ls -c <handle-or-did>` (here `-c` is the boolean "list collections" flag, not the filter)
- posting: `goat bsky post <text>`
- raw endpoints: `goat xrpc` (query or procedure, with auth)

## other command groups

`plc` (identity surgery), `key`, `syntax`, `blob`, `relay` — explore with `-h`; do not assume subcommands. Deeper flows: `writing-atproto-lexicons` (lex group), `tapping-the-firehose` (firehose group), `administering-a-pds` (pds/account admin).
