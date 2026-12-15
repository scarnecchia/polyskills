---
name: tapping-the-firehose
description: Consume the AT Protocol firehose — com.atproto.sync.subscribeRepos over websocket from a relay, #commit/#sync/#identity/#account events, cursor-based resume, and goat firehose streaming with collection filters, decoded record ops, and signature/MST verification. Use for network-wide or collection-wide live event streams.
polytoken:
  tags: [atproto, ops]
---

# tapping-the-firehose — streaming repo events

Relays serve `com.atproto.sync.subscribeRepos` over websocket; the default public relay is `wss://bsky.network`.

## events

`#commit` (repo updates: blocks + operations), `#sync` (full repo contents), `#identity` (handle / DID-doc updates), `#account` (account lifecycle: takedown, activate, deactivate...).

Firehose frame limits (not repo-export limits): ≤5 MB per frame, ≤2 MB of blocks per commit, ≤1 MB per record block, ≤200 ops per commit.

## cursors

Each event carries a monotonically increasing `seq`. Pass `--cursor <seq>` to resume from a known position — an old seq replays history (backfill), omitting the cursor tails live. Persist your last-seen seq so restarts resume instead of re-consuming.

## goat

```bash
goat firehose --ops -c app.bsky.feed.post | jq .record.text   # decoded record ops for one NSID
goat firehose --ops -c app.bsky.feed.like --cursor 12345      # resume/backfill from a seq
goat firehose --account-events                                # identity + account lifecycle only
goat firehose --ops --verify-sig --verify-mst                 # cryptographic + structural trust
goat firehose --blocks                                        # include raw CAR blocks (base64)
```

`--ops`/`--records` prints individual record operations with the decoded `record` JSON instead of whole frames. `-c/--collection` filters client-side and is repeatable. Trust options: `--verify-basic` (syntax/structure), `--verify-sig` (commit signatures), `--verify-mst` (re-derive the MST from ops). `--quiet` runs with errors only.

## when NOT to firehose

- one account's history → `goat repo export` CAR file (`using-goat`)
- live interaction updates for your own app → `spacedust` skill
- engagement counts / who-interacted queries → `constellation` skill
