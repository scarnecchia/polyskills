---
name: wisp
description: Deploy static sites to the AT Protocol via wisp.place. Use when building or deploying a static site, managing wisp.place domains, or the user mentions wisp.place hosting.
polytoken:
  tags: [atproto]
---

# wisp — static site hosting on AT Protocol

Stores static sites as blobs on the user's PDS with a `place.wisp.fs` manifest record. The `wispctl` CLI handles build-artifact upload, manifest creation, and domain management.

**Source:** https://tangled.org/nekomimi.pet/wisp.place-monorepo
**CLI binaries:** https://sites.wisp.place/nekomimi.pet/wisp-cli-binaries/

## deploy

```bash
wispctl deploy <handle> --path ./build --site my-site
```

Use `--spa` for single-page apps (serves `index.html` for unmatched routes). Redeployments only upload changed files. Sites go live at `https://sites.wisp.place/{did}/{site-name}/`.

## subpath serving

Wisp serves sites at `/{did}/{site-name}/`, not at root. At serve time the hosting service rewrites **root-relative** URLs (those starting with `/`) so they resolve under that base path.

- The rewriter only touches root-relative values in the tag attributes `src`, `href`, `action`, `data`, `poster`, `srcset`. Relative paths (`./foo`, `../foo`, bare names) and protocol-relative URLs (`//cdn...`) are left alone — browsers already resolve them against the document URL, which lives under the base path.
- `<script>` and `<style>` contents are **not** rewritten (the rewriter is a tag scanner that copies raw-text elements through unchanged), so inline JS is safe.
- **SvelteKit**: `paths.relative = true` in `svelte.config.js` is the cleanest setup — emit relative asset paths and let the browser resolve them. Prerender where you can; for SPA fallback use `--spa`.

## serving model — static files only, no per-request rendering

wisp's hosting-service serves **static files** from the PDS with a few routing features, and **nothing dynamic per request**. Know these before architecting:

- **SPA mode** (`--spa` at deploy): unmatched routes serve the SPA fallback file (`index.html`). So client-side routes like `/l/<id>` work — the SPA reads `location.pathname` and renders. Note: with SPA mode, **every** unmatched route returns the *same* HTML.
- **`_redirects` file** (Netlify-style): supports splat patterns (`/old/*`), `:named` path/query params, rewrites (200), redirects (301/302), and custom 404 targets.
- **custom 404**: via `_redirects` or the site `custom404` setting.
- **root-relative rewriter**: the only HTML transformation — rewrites `/`-rooted `src`/`href`/etc. under the base path (see subpath serving above). It does **not** read or inject `<meta>`, `<title>`, or any content.

**Hard limit: there is no templating and no per-request `<meta>`/OG injection.** Confirmed in `apps/hosting-service` source. Consequences:

- **Per-page link previews are impossible on wisp alone.** Crawlers (Bluesky's cardyb, Discord, etc.) don't run JS — they read OG tags from the raw HTML. Under SPA mode every URL returns identical `index.html`, so every share unfurls to the *same* card. You can bake one **generic** OG card into `index.html`, but a **per-item** preview image requires an external renderer (a small CF Worker that returns per-item HTML, or pre-generated per-item static files — which a browser-only app can't deploy).
- **Human-facing per-item display pages are fine** without any of that: SPA route + client fetch renders the item, logged-out, zero extra infra. Don't conflate "display page" (client-side, free) with "link preview" (needs server HTML).

## domains

```bash
wispctl domain claim-subdomain <handle> --subdomain alice     # alice.wisp.place
wispctl domain claim <handle> --domain example.com            # returns DNS instructions
wispctl domain add-site <handle> --domain example.com --site my-site
```

Always pass `--domain` (and `--json` for parseable output) — these subcommands prompt interactively for a domain otherwise, which hangs a non-interactive agent.

### custom domains are a 4-step, partly-async flow

1. **claim** — `wispctl domain claim <handle> --domain doodl.example.com --json` returns the records to create:
   - `txtName` / `txtValue` → a **TXT** record (the DID, proving ownership)
   - `cnameTarget` → a **CNAME** at the domain, pointed at `<challengeId>.dns.wisp.place`
2. **set DNS** — create both records. Keep the CNAME **DNS-only (unproxied)** so wisp's host terminates TLS for the custom domain.
3. **wait for verification** — wisp's verifier polls DNS on **its own cadence**; verification is **not** instant and is **not** triggered by you. `wispctl domain status <handle> --domain ... --json` reports `"verified": false` / `"pendingVerification"` until it flips. Re-running `claim` does **not** force a re-check (same `challengeId` comes back). Poll `status` until `verified: true`; don't block on it — tell the user it's pending on wisp's side.
4. **add-site** — only **after** `verified: true`. Running `add-site` early fails with `Custom domain not found or not verified`. Then `deploy` as usual; the site is reachable at the custom domain.

## auth — just run the command

**Default behavior: run the authed command directly. It opens a browser for AT Protocol OAuth, the user signs in, and the session is stored (per-directory sqlite at `~/.config/wispctl/state.sqlite`, overridable with `--db`). Subsequent commands reuse it silently.**

This applies to `deploy`, `domain claim`, `domain add-site`, `domain status`, `list`, etc. — any of them triggers the browser inline on first use. Do **not** treat auth as a separate prerequisite step:

- Do **not** ask the user to run `wispctl login` first — `login` exists only if someone wants to authenticate ahead of time; it is never required.
- Do **not** ask the user for a Bluesky app password, and do **not** offer the headless path, unless you are in a genuinely headless context (CI, cron, no browser available). Offering it interactively just adds a decision the user didn't need.

When you're about to deploy or claim a domain, the correct move is to run the command and let the browser pop. `wispctl logout` (or `--all`) clears the stored session.

**Headless / CI only:** pass `--password <app-password>` (a Bluesky **app password**, not the account password) to skip the browser. Example: `wispctl deploy "$WISP_HANDLE" --path ./dist --site "$NAME" --password "$WISP_APP_PASSWORD"`.

## other commands

- `wispctl list sites` / `wispctl list domains` — list what you've published
- `wispctl pull <handle> --site <name>` — download a deployed site locally
- `wispctl serve <handle> --site <name>` — serve a **deployed** site locally with live firehose updates (a cache/preview of what's published, not your local build dir; caches to `.wisp-serve`, default port 8080)
- `wispctl domain claim` / `claim-subdomain` / `add-site` / `status` — manage domains

Authed commands accept `--json` for raw JSON output.
