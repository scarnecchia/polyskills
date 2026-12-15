---
name: administering-a-pds
description: Inspect and administer AT Protocol PDS instances — describeServer, account enumeration via sync.listRepos, per-account hosting status, service auth token minting, handle updates, account creation, and admin/migration pointers. Use for PDS operations, hosting checks, or account lifecycle work.
polytoken:
  tags: [atproto, ops]
---

# administering-a-pds — inspection and account operations

@skill:respecting-atproto-rate-limits

## inspect any PDS (no auth needed)

```bash
goat pds describe <host>            # public describeServer: version, invite mode, availableUserDomains...
goat pds account ls                 # enumerate accounts (walks sync.listRepos, page size 500)
goat pds account ls --json          # JSON lines
goat pds account ls --handles       # also resolve handles
goat pds account status <did>       # one account's status on that host
```

From anywhere, for any account: `goat account status <identifier>` — DID, active flag, hosting status, rev.

## own-account operations (authenticated)

```bash
set -a; source ~/.config/atproto/.env; set +a
goat account login -u "$ATP_DID" -p "$ATP_APP_PASSWORD"
goat account check-auth             # session validity + account status
goat account missing-blobs          # blob audit
goat account activate               # / deactivate
goat account update-handle <handle>   # rate-limited: 10/5 min and 50/day
```

## service auth

Mint a token for another service, bound to audience and optionally a lexicon method:

```bash
goat account service-auth --aud <service-did> --lxm <nsid> --duration-sec 60   # default 60s
ATPROTO_SIGNING_KEY=<did:key> goat account service-auth-offline --aud <service-did>   # offline variant
```

## deliberate operations

- identity surgery: `goat plc -h` (see also `account plc`) — changes here ripple across the whole identity chain
- account creation: `goat account create --pds-host <url> --handle <h> --password <p> --email <e>` (createAccount is limited to 100/5 min per IP)
- admin surface: `goat pds admin -h`; migration: `goat account migrate -h` (requires full account auth, not an app password)

Enumerate flags with `-h` rather than assuming subcommands — the admin surface is real and destructive. Every identity-touching operation is deliberate action: verify the target DID twice before running it.
