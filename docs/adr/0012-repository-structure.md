# ADR-0012 — Repository structure

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
The owner wants separate repos, so that websites and the business application can be updated independently. All repos are on GitHub with GitHub Actions. A `websites` repo already exists.

## Options considered
1. **Monorepo.** One place, but every change runs every pipeline, and it can't be split by owner or access.
2. **One repo per component** (a dozen or more). Clean boundaries, but too much overhead for one maintainer.
3. **A few repos, split by lifecycle and audience.**

## Decision
Option 3:

| Repo | Contents | Deploys to |
|---|---|---|
| `infrastructure` (this repo: the hub; formerly `local-ai`) | Plan, architecture, ADRs, inventory, security, runbooks. Infrastructure as code (Proxmox, VMs, network config, DNS zones, monitoring, backups, Studio host config). | DC, home network, Studios (OS level) |
| `ai-platform` | LLM gateway config, model serving config, agent runtime, memory and home-context services, MCP tools, assistant definitions (family, work, business, ops), evaluation harness | VLAN 1020 VMs, Studios (serving layer) |
| `business-app` | Custom application replacing Odoo: quote-to-order, accounting exports, logistics | Business VLAN (1010) |
| `websites` (existing) | All static sites, one folder per site, a shared theme, one deploy job per site | DMZ |

Conventions shared across repos:
- `CLAUDE.md` with that repo's rules
- `docs/adr/`, for repo-local decisions; cross-cutting ones stay in the hub
- CI on pull requests, with protected `main`
- Secrets via SOPS (ADR-0013)

## Justification
- Each repo has its own release rhythm. Websites and the business app change often; infrastructure changes rarely; the AI platform changes in between.
- Four repos is little overhead for one maintainer.
- The business repos can later move to a GitHub organization owned by the companies, if desired.

## Consequences
- Cross-repo changes (for example a new DMZ route for a website) need two pull requests. The hub documents the interface.
- Work-assistant configuration in `ai-platform` must contain only non-confidential settings, never corporate data (hub rule 1).
