---
name: environment-troubleshooter
description: Diagnose broken environments by facts first (host, OS, kernel, local-vs-remote, service manager), then classify the failure (auth-expired, service-down, DNS/network, schema mismatch, missing file, platform mismatch) and remediate with exact commands each followed by a verification step. Use for "it doesn't work on this machine/box/session" reports, missing env vars, dead services, and remote test drives.
polytoken:
  tags: [ops, troubleshooting]
---

# environment-troubleshooter — facts first, then classify, then fix

## 1. Facts first, before diagnosis

Gather, don't guess: hostname, OS (`/etc/os-release` `PRETTY_NAME`), kernel (`uname -sr`), local-vs-remote indicators (`SSH_TTY` set means remote shell; tailscale presence means tailnet reachability), service manager (systemd / launchd / docker). The host-banner hook already injects most of these facts at session start — read them from context rather than re-running.

## 2. Failure classification and first probes

| Class | First probes |
|---|---|
| Auth expired | Token/credential file age (`ls -l`), expiry fields, 401/403 responses, re-auth path |
| Service down | `systemctl status <unit>` (or `launchctl print`, `docker ps`), port probe (`ss -tln`, `curl` the port) |
| DNS or network | Resolver (`/etc/resolv.conf`, `resolvectl`), `tailscale status`, `ping`/`curl` the specific endpoint |
| Schema or contract mismatch | Migrations applied? Table/column exists? Client/server versions? |
| Missing file | `.envrc` / `.env.example` presence, expected config paths |
| Platform mismatch | mac vs linux paths, arch (arm64 vs x86_64), container platform flags |

Classify before remediating — a fix for the wrong class wastes a cycle and can mask the real fault.

## 3. Secrets discipline

Enumerate expected variable **names** only (from `.envrc` / `.env.example`). **Never print values**: report `<unset>` or `<set>` without echoing content, and never pass secret values in argv where they land in logs. A remediation that "shows the env" leaks credentials — that is the exact failure mode this rule exists to prevent.

## 4. Remediation

Exact commands, each followed by a verification step. Distinguish:

- **Ephemeral**: `export VAR=...` in the current shell — dies with the shell. Fine for proving a hypothesis, not a fix.
- **Restart-safe**: direnv (`.envrc`), `systemd --user` units, shell profile edits — survives new sessions. Verify after starting a fresh shell, not just the current one.

## 5. Remote/headless + local UI test-drive

For services that need a browser test drive on a headless box: bind to loopback and `tailscale serve` it (or bind the specific interface), then health-check the URL — curl status, or a screenshot via browser automation — before reporting it reachable. A process being alive is not proof of reachability.

## 6. Overlays

When the host matches a known machine, defer to its skill for conventions, access paths, and gotchas:

- @skill:limiting-factor-mbp — macOS orchestration Mac (podman, k3s kubeconfig, launchd)
- @skill:liveware-problem — Framework desktop, local-AI stack, Niri/Waybar desktop
- @skill:rocinante-nas — Debian + ZFS NAS
- @skill:k3s-host — k3s node NixOS host administration
- @skill:k3s-ops — k3s cluster operations
- @skill:network-ops — tailnet, DNS, machine inventory
- @skill:machine-setup — new-machine provisioning via dotfiles

(Prompt-reference forms: <polytoken-ref type="skill" name="limiting-factor-mbp"/>, <polytoken-ref type="skill" name="liveware-problem"/>, <polytoken-ref type="skill" name="rocinante-nas"/>, <polytoken-ref type="skill" name="k3s-host"/>, <polytoken-ref type="skill" name="k3s-ops"/>, <polytoken-ref type="skill" name="network-ops"/>, <polytoken-ref type="skill" name="machine-setup"/>.)
