---
description: Household network reference — Tailscale tailnet and Tailscale SSH, machine inventory with LAN/tailnet IPs, DNS (Pi-hole + k3s replica), UniFi, the domain-to-service map, network scan findings, Syncthing pairing, and cloud/droplet migration state. Load first when the target machine is ambiguous or the question spans machines or domains.
polytoken:
  tags: [ops]
---

# Household network & tailnet

## Scope

The network layer: tailnet, DNS, domains, machine inventory, scans, reachability. Machine-specific operations live in the per-machine skills (`k3s-ops`, `k3s-host`, `rocinante-nas`, `liveware-problem`, `limiting-factor-mbp`) — load those for the actual work.

## Authoritative sources

- `~/system-admin/network-architecture.md` — the full architecture doc (**partially stale**, see Critical gotchas)
- `~/system-admin/network-scan-2026-01-12.md` — most recent scan (9 hosts, 3 medium findings)
- `~/system-admin/network-scan-2025-12-31.md` — prior scan (older 192.168.0.0/24 addressing)
- Per-machine docs (each skill's source list) — **authoritative for current machine state**

## Access

- This Mac has the Tailscale CLI (`tailscale`), passwordless Tailscale SSH to every tailnet machine, and `mosh` where the target has it.
- Cluster state: `export KUBECONFIG=~/.kube/k3s-config` then `kubectl`.
- Scanning (per the repo reports): nmap — host discovery `-sn`, service detection `-sV -sC`, vulnerability scripts `--script=vuln`, TLS `--script=ssl-cert,ssl-enum-ciphers`.

## Core workflows

- **Reachability**: measure, don't assume — `tailscale status`, `tailscale ping <host>`, `ssh <host> true`, or an HTTP check of the specific endpoint. The inventory below dates fast.
- **"Which machine runs X"**: use the inventory and domain map below, then confirm against live state (`~/system-admin/k3s-node/llms.txt` for cluster services; the per-machine docs otherwise).

### Machine inventory (LAN / tailnet)

| Machine | LAN | Tailnet | Notes |
|---|---|---|---|
| UniFi gateway/controller | 192.168.1.1 | — | UniFi OS on :443 |
| Pi-hole | 192.168.1.2 | — | Primary DNS; known exposure items (see Critical gotchas) |
| rocinante (NAS) | 192.168.1.4 | 100.66.13.66 | → `rocinante-nas` skill |
| liveware-problem (Framework) | 192.168.1.6 | 100.98.188.32 | → `liveware-problem` skill |
| k3s-node (bare-metal NixOS) | 192.168.1.7 | 100.70.92.47 | → `k3s-ops` / `k3s-host` skills |
| Proxmox host | 192.168.1.100 | — | web UI :8006, LAN-only |
| OVH bare metal (`ns55119`) | — | 100.98.226.70 | AlmaLinux |
| this Mac (limiting-factor) | .57 range | — | → `limiting-factor-mbp` skill |

### DNS and domains

- **DNS**: Pi-hole primary (192.168.1.2) + k3s-node :53 replica (port opened in the NixOS firewall). Registrar for all domains: Gandi. DNS hosting: `numina.systems` is on **Cloudflare** (2026-09-08; proxied records hide the home IP; cluster `cloudflare-ddns` CronJob keeps it fresh; never enable bot challenges — breaks federation). Other zones (scarnecchia.net, skywatch.blue, sickos.club, labeler.community, adsb.at) remain on Gandi LiveDNS; the `gandi-ddns` CronJob updates their public IP every 5 min.
- **Domain map** (TLS via Caddy on the cluster): `numina.systems` (chat, who, sonde, shield subdomains), `scarnecchia.net` (personal site, path-routed), `adsb.at` (stream + map), `skywatch.blue` (relay; ozone still on DigitalOcean droplets), `labeler.community` (relay), `sickos.club` (nfl/wnba labelers).
- **Cloud**: OVH bare metal in production use; DO droplet migration plan open (ozone.skywatch.blue still on droplets).

## Critical gotchas

- **Staleness rule**: `~/system-admin/network-architecture.md` (2026-02-22) **predates the rocinante deployment** — it still shows a Windows-PC NAS plan (TrueNAS) and the old Proxmox `container-machine` VM layout that the flatten runbook superseded (the k3s node now runs bare-metal NixOS). For current machine truth, **the per-machine docs and live state win over the network doc**. Where unsure, check live (`kubectl`, `ssh`, `zpool status`, `tailscale status`) before acting.
- **Open security items** (scan 2026-01-12; unremediated as far as the repo records): Pi-hole Slowloris exposure (CVE-2007-6750) + excessive HTTP methods; EdgeRouter-X at 192.168.1.45 runs outdated OpenSSH 7.4 (firmware update recommended).
- **Syncthing**: folder `dev-sync` pairs `~/dev` between this Mac and liveware-problem — edits propagate; treat the other side as concurrently editable.

## Verification

For reachability answers, always include the measured evidence (ping/ssh/HTTP result), not just the documented state. After network changes (DNS records, firewall, tailnet ACLs), re-run the relevant check from the Access section.

## Secrets rules

No secrets in the network docs. `gandi-ddns` uses k8s Secret `gandi-pat` and `cloudflare-ddns` uses k8s Secret `cloudflare-api-token` (both → `k3s-ops` for secret handling).

## When to hand off

Any concrete machine work → the matching per-machine skill before acting.
