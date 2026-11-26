# Master plan

_v1.0, 2026-11-26. This plan supersedes the six-step architecture list in the README. Each step is executed one at a time: decisions specific to a step are asked when that step starts, while the cross-cutting questions (section 4) are answered before step 0.1._

## 1. Principles
1. **Fix security debt first.** Every UCS server runs 5.0, which [went end-of-life on 2026-02-05](https://www.univention.com/blog-en/2026/03/ucs-5-0-maintenance-ends/). Proxmox Mail Gateway 8.2 security support ended in August 2026. These systems face the internet.
2. **No change without a verified backup and a rollback plan.** Test restores come before the first upgrade.
3. **Test before production.** Use the monitoring/test node and clones before touching the production cluster.
4. **Everything as code, every decision as an ADR.** Each step ends with its docs updated, monitoring in place and backups included.
5. **Two tracks run in parallel.** Track A modernizes the infrastructure. Track B (the AI layer) is loosely coupled and starts early with the Studios at home. Track C (the business application) starts once the platform exists.
6. **Ops budget.** About 5 h/month after the build, so prefer fewer, boring, well-maintained components.

## 2. Gap analysis
Items not on the original to-do list, or only implicitly:

| # | Gap | Why it matters | Covered in |
|---|---|---|---|
| G1 | **Inventory and baseline** of every VM, version, interface and resource, plus cluster capacity | Can't plan upgrades or capacity blind | 0.2 |
| G2 | **Verified backups and restore tests**, plus an **off-site copy** | Today's backups are on-site only and untested. Every later step depends on rollback. | 0.3 |
| G3 | **Proxmox VE / Ceph versions and DL380 Gen9 firmware/iLO 4** | The hypervisor and out-of-band management are also internet-adjacent attack surface | 1.2 |
| G4 | **Exposure review**: what is reachable from the internet today | Every VM sits on VLAN 991 + 1010. Admin UIs may be public. | 1.3 |
| G5 | **Execution model**: how Claude works on your systems, and from which admin workstation | Decides how every step is carried out | 0.1 |
| G6 | **Engineering foundation**: IaC/config management, CI/CD, test strategy, secrets store | Listed as "dev framework", but infrastructure work needs it first, not last | 0.4 |
| G7 | **Security baseline**: threat model, MFA, admin access only via VPN, patch policy, central logging, agent guardrails | "Security" was a single line. It needs concrete controls and a gate per step. | 0.5 + gate per step |
| G8 | **Identity strategy across four UCS domains**: consolidate or keep separate, and how the AI platform authenticates users | Affects Keycloak, groupware, the assistants and SSO for the web app | 5.1 |
| G9 | **Calendar and contacts source of truth** (groupware versus Nextcloud) and mobile sync | Avoids duplicate calendars after Kopano is replaced | 5.3 |
| G10 | **Mail data migration and retention/archiving** | Legal retention for business records. Kopano data must move. | 5.3 |
| G11 | **Monitoring from outside the DC** and an alert channel | A monitoring node inside the same DC can't report a DC outage | 3.1 |
| G12 | **DNS resilience**: both secondaries on one cluster means a cluster outage takes DNS (and inbound mail) down | See the answer in section 5 | 4.1 |
| G13 | **WhatsApp Business account and number, plus the voice stack** (speech-to-text and text-to-speech) | Required for the assistant interfaces | 8, 9 |
| G14 | **Data protection**: Natalia's mailbox used as training material, customer data sent to Claude, and API terms versus consumer plan | GDPR. Business data should go through the API (commercial terms). | Q7 |
| G15 | **Change management for Natalia's role**: documenting processes, shadow mode, success metrics, handover | The agent replaces a person. That needs a staged, measured transition. | 9.3 |
| G16 | **Odoo and file data migration** into the custom app | The history must come along | 10 |
| G17 | **Endpoint devices**: business Windows PCs, the family Macs, phones (updates, backups, MFA apps) | Endpoints are where credentials leak | 0.5 (baseline), later as needed |
| G18 | **Software subscriptions and licensing** (Proxmox enterprise repo, UCS, groupware) | Budget, and access to stable update repositories | Q12 |
| G19 | **Runbooks and disaster recovery**: what if the DC is unreachable, or a Gen9 node dies (aging, out-of-support hardware) | A one-person operation needs written procedures | Every step, plus 3.1 |
| G20 | **Studios move (phase 2)** and colo remote hands | Already designed (ADR-0007), but needs its own step | 11 |

Assumption: "plex server" means **Plesk** (websites, DNS master and certificates).

## 3. Phases and steps
Each step has a goal, an exit criterion, and the decisions taken in that step.

### Phase 0 — Foundation
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **0.1 Execution model and access** | Agree how work is executed. Set up an admin workstation, WireGuard admin access and SSH keys. | You can reach every system from the admin workstation over VPN | Admin machine, jump host |
| **0.2 Inventory** | Document every system: OS/app versions, interfaces, resources, exposure, cluster and Ceph versions, capacity, firmware | `docs/inventory/` complete | — |
| **0.3 Backup safety net** | Bareos and OmniOS verified. Test restore of one UCS, one mail store and one Nextcloud. Off-site copy to the home NAS. | Restores proven, off-site copy running | Proxmox Backup Server alongside Bareos? |
| **0.4 Engineering foundation** | Repo layout, IaC/config tooling, CI pipeline, secrets store, test approach | Tooling ADRs accepted. First pipeline green. | Tool choices (ADRs) |
| **0.5 Security baseline** | Threat model, MFA policy, admin-only-via-VPN, patch policy, logging approach, agent guardrail principles, and a per-step security gate checklist | `docs/security/` accepted | — |

### Phase 1 — Urgent security fixes
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **1.1 Mail gateways** | Upgrade 3× Proxmox Mail Gateway to 9.1 | All gateways on a supported version | Upgrade in place or rebuild |
| **1.2 Hypervisor** | Proxmox VE/Ceph to the current release (rolling, node by node). Gen9 firmware and iLO 4 updated where possible. | Cluster on a supported version | Upgrade order, maintenance window |
| **1.3 Exposure reduction** | Scan VLAN 991 from outside. Close what isn't needed. Admin UIs (UCS, Proxmox, iLO, PMG) only via VPN. | Only intended services reachable | — |

Until phase 5 is done, the UCS 5.0 systems remain end-of-life. Step 1.3 limits their exposure in the meantime.

### Phase 2 — Network segmentation (ADR-0007, ADR-0008)
| Step | Goal | Exit criterion |
|---|---|---|
| **2.1 DC network** | VLANs 1020 and 1030 on the Nexus switch and both EdgeRouters. Default deny between zones. Route-based IPsec. BGP/redundancy preserved. | Firewall rules match the architecture doc |
| **2.2 Home network** | VLANs 4 and 1021 and WireGuard (admin and work) on the UDM Pro | Work laptop reaches only the allowed endpoints |

### Phase 3 — Monitoring node and observability
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **3.1 Monitoring node** | Rebuild as standalone Proxmox (current release). Local resolver. Monitoring stack. External check from outside the DC. Alert channel. | All systems monitored. Alerts arrive. | Zabbix 7 LTS or an alternative (ADR) |
| **3.2 Relocations** | Move the infra mail gateway and the test UCS to the monitoring node | Running there, removed from the cluster | — |
| **3.3 Logging** | Lightweight central logs, plus an audit log for future agent actions | Logs searchable, retention set | Stack (ADR) |

### Phase 4 — DNS, certificates, edge
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **4.1 DNS** | Hidden primary (PowerDNS proposed) with zones as code. New secondaries: one on the cluster, one on the monitoring node (optional third off-site). Cut over from Plesk. | Plesk no longer serves DNS. Zones in the repo. | Primary software, DNSSEC |
| **4.2 Certificates** | Per-name ACME DNS-01 certificates. Retire the wildcard and the copy scripts. | No manual certificate handling left | Issuer layout (rewrite of ADR-0009) |
| **4.3 DMZ edge** | Reverse proxy in VLAN 1030 (SSO added after 5.2) | First service published through the DMZ | Proxy software (ADR) |

### Phase 5 — Identity and collaboration (UCS)
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **5.1 Directory strategy** | Keep four UCS domains, or consolidate. How the AI platform authenticates users. | ADR accepted | Domain structure |
| **5.2 Keycloak** | Migrate SSO from the OpenID Connect Provider (Kopano Konnect) to Keycloak. Required before UCS 5.2. Test domain first. MFA on. | `univention-keycloak-migration-status` reports complete in every domain | — |
| **5.3 Groupware** | Replace Kopano (grommunio is the leading candidate, with a native Kopano import), including mobile sync, replacing z-push. Settle the source of truth for calendars and contacts. Mail data migration. | All mailboxes migrated, Kopano removed | Groupware product (ADR) |
| **5.4 UCS 5.2** | Upgrade order: test, then family, then companies | All domains on 5.2 | Maintenance windows |
| **5.5 Collaboration** | Nextcloud and OnlyOffice upgraded. Meetings (Jitsi versus Nextcloud Talk) and messaging (Mattermost replacement) decided and rolled out. | One messaging tool in production | Meetings and messaging (ADRs) |
| **5.6 DMZ pattern** | Move internet-facing services behind the DMZ. Remove the VLAN 991 interfaces. | Only DMZ VMs on 991 | Mail inbound (SMTP) handling |

### Phase 6 — Websites
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **6.1 Static sites** | WordPress → static site generator, built in CI, served behind the DMZ. Retire Plesk. | Plesk shut down | Generator, forms, editing workflow |

### Phase 7 — AI layer (Track B, can start after 0.1)
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **7.1 Commission Studios** | macOS setup, FileVault with SSH unlock, auto-restart, RDMA enabled, burn-in, VLAN 1021 | Both Studios remotely manageable | — |
| **7.2 Serving and models** | Model server, model selection for Studio A and B, standby models, evaluation harness | Models serve over HTTPS on the agreed names | Serving stack, models (ADRs) |
| **7.3 LLM gateway** | Gateway in VLAN 1020 with routing, fallbacks, per-tenant keys, no logging | Platform agents use only the gateway | Gateway (ADR) |
| **7.4 Legal-drafting comparison** | Blind comparison on 5–10 documents (ADR-0001) | ADR-0001 accepted or revised | — |

### Phase 8 — Shared AI platform (VLAN 1020)
| Step | Goal | Exit criterion | Decisions in step |
|---|---|---|---|
| **8.1 Platform services** | Agent runtime and orchestration, memory and vector store, approval workflow, audit log, home-context API, Keycloak integration, backups | One end-to-end agent runs with approval and audit | Stack (ADRs) |
| **8.2 Interfaces** | Web/PWA chat, voice (speech-to-text and text-to-speech), WhatsApp Business integration | Each interface works for one test user | WhatsApp route, voice stack |

### Phase 9 — Assistants and agents
| Step | Goal | Exit criterion |
|---|---|---|
| **9.1 Work assistant** | Hermes on the work laptop (ADR-0005). Can start right after 7.2 and 2.2. | Daily mail and calendar triage working |
| **9.2 Family assistants** | Bart, wife, son (study mode: explains and practises, doesn't do the work). Private memory plus shared family context. | Each person uses it weekly |
| **9.3 Business agent** | Document Natalia's processes with her. Shadow mode (drafts only), then approve-each, then graduated autonomy. Metrics. | Agreed share of quote-to-order handled by the agent |
| **9.4 Ops agent** | Monitoring triage, patching proposals, DNS/infra changes as pull requests that need approval | Routine operations within 5 h/month |

### Phase 10 — Business application (Track C, replaces Odoo; ADR-0002)
| Step | Goal | Exit criterion |
|---|---|---|
| **10.1 Domain model and quote-to-order** | Entities (BE/AT/KZ), currencies, products and configured equipment, quotes, orders | Natalia's quote flow runs in the app |
| **10.2 Accounting integration** | Billit (BE), accountant packs (AT/KZ) on Nextcloud | Month-end export runs without manual work |
| **10.3 Logistics** | Shipments, suppliers, tracking | Logistics flow in the app |
| **10.4 Migration** | Odoo and file data imported. Odoo shut down. | Odoo decommissioned |

### Phase 11 — Studios move to the DC (ADR-0003, ADR-0007)
Follow the move checklist in `docs/architecture/01-placement-and-network.md`.

### Cross-cutting, in every step
- Security gate checklist (from 0.5) passed
- Monitoring and backups cover anything new
- ADRs written, docs and inventory updated
- Rollback plan written before any production change

## 4. Cross-cutting questions — to answer before step 0.1
See the conversation of 2026-11-26. The answers are recorded in `docs/context.md`.

## 5. Answered along the way
**Does the monitoring node need its own DNS server?**
- **Recursive DNS: yes.** It needs a local resolver (for example unbound) so monitoring keeps working when the cluster, and its DNS, are down.
- **Authoritative DNS: recommended.** Place one of the two new secondaries on it. Today both secondaries run on the cluster, so a cluster outage takes your public DNS down too, and inbound mail starts bouncing for senders whose retries expire.
- **Optional third secondary off-site**, for example at home on the fixed IP. That would survive a full DC outage.
