# infrastructure

A hybrid AI setup for a household and a small business. It combines local models on two Mac Studios with cloud AI (Claude for home and business, Codex for work), and a self-hosted platform on a Proxmox/Ceph cluster.

## What it delivers
- Personal assistants with memory for each family member
- A work assistant that runs on the managed work laptop and keeps work data separate
- A business agent that takes over most of the quote-to-order, admin and logistics work
- Agents that help operate and modernize the data center
- A study assistant that explains and practises, without doing the work for the student
- Custom software for the business's processes

## Repository layout
| Path | Contents |
|---|---|
| `docs/context.md` | Requirements, constraints, people, hardware: the "why" |
| `docs/architecture/` | Architecture by layer, one document per step |
| `docs/adr/` | Architecture Decision Records. Every technology choice has one, with its justification. |
| `CLAUDE.md` | Instructions for AI coding agents working in this repo |

Folders for infrastructure-as-code, the platform, agents and apps are added when the matching architecture step is decided. Each one gets an ADR justifying its stack.

## Plan
The full plan, with its gap analysis and phases, is in [docs/plan.md](docs/plan.md).

| Phase | Scope |
|---|---|
| 0 | Foundation: execution model, inventory, backups, engineering tooling, security baseline |
| 1 | Urgent security fixes: mail gateways, Proxmox, exposure reduction |
| 2 | Network segmentation ([architecture 01](docs/architecture/01-placement-and-network.md)) |
| 3 | Monitoring node and observability |
| 4 | DNS, certificates, DMZ edge |
| 5 | Identity and collaboration: Keycloak, groupware, UCS 5.2, messaging |
| 6 | Websites: WordPress → static |
| 7 | AI layer on the Studios (parallel track) |
| 8 | Shared AI platform services |
| 9 | Assistants and agents |
| 10 | Business application (replaces Odoo) |
| 11 | Studios move to the data center |

## Ground rules
- **No corporate (employer) data in this repo, ever.** The repo is reachable from the work laptop, and only non-confidential material goes in it.
- **No secrets, personal data or customer data.** Configuration references secrets; it never contains them.
- **Decisions are written down.** If it isn't in an ADR, it isn't decided.
