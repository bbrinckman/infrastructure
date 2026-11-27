# Context & requirements

_Last updated: 2026-11-26. Decisions live in `docs/adr/`; this file holds the requirements and constraints they rest on._

## 1. Goals
- A personal assistant for each family member, with memory, that learns what help each person needs and takes tasks off their hands.
- A work assistant for Bart that helps across work and home without leaking work data.
- Help managing and modernizing the business's data center.
- Software that automates the business's processes, including an agent that takes over most of the full-time contractor's role.
- Study support for the son: planning, explanations, exercises. It must not do his work.

## 2a. Planned assistants and agents
Friendly names are chosen by their users later. The technical IDs below are what the repos use.

| ID | Serves | Role |
|---|---|---|
| `assistant-bart` | Bart | Personal assistant. Its work side runs as Hermes on the work laptop (ADR-0005). |
| `assistant-elena` | Elena (Bart's wife) | Personal assistant |
| `assistant-tim` | Tim (son) | Study assistant: plans, explains, practises; never does his work |
| `agent-business` | The business | Takes over most of the contractor's tasks: quotes, orders, admin, logistics |
| `agent-expert` | The business, used mainly by Elena | Technical expert, built from the subject matter experts' mail and documents. Many experts, all expected to consent; a large legacy archive. |
| `agent-ops` | Bart | Infrastructure operations (monitoring, patching, changes via pull request) |

Naming guidance: agents shouldn't carry a real person's name, such as the contractor's. Anything the agents send to customers or suppliers must be identifiable as AI-assisted.

**Answer requirement for `agent-business` and `agent-expert`** (owner, 2026-11-27): every piece of advice comes with
- a **confidence level** (high / medium / low) and the reason for it, and
- **caveats**: assumptions made, missing information, old or conflicting sources, and anything that needs a human check.

Confidence is derived from evidence: how many sources there are, how recent they are and whether they agree, and whether the answer comes from documents or from the model's general knowledge. It is not just the model's own feeling, and it is calibrated against the evaluation sets. Low confidence means the question is handed to a human expert.

## 2. People & roles
| Person | Context | Needs |
|---|---|---|
| Bart | Works from home for an employer (work VLAN). Runs the IT for his wife's business. | Assistant across work and home (calendar, email, messaging, admin). Data-center operations and modernization. Software development. |
| Elena (wife) | Runs a small company that sells laboratory equipment and builds automated labs for material science. Works from home. | Personal assistant. A business agent. Process automation. Drafting legal documents and contracts. |
| Tim (son) | Last year of secondary school (demanding school), science/maths track, in English and Dutch. Heading for maths, physics or electrical engineering. | Planning, explanations, exercises. Carries on into university. |
| Contractor (full-time) | Handles quotes, orders and sales, administration, and logistics. Will move to an as-needed role. Can help document her processes. | Her work is the scope of the business agent. |
| Subject matter experts | Paid hourly as needed | — |
| Accountants | One per entity (BE, AT, KZ) | BE through Billit. AT and KZ through a Nextcloud share. |

## 3. Constraints
### Work boundary
- The work laptop is a managed M3 Pro with 18 GB. It can be dual-homed: Wi-Fi on the work VLAN, wired on home. Corporate services are zero-trust. Product source code needs the corp VLAN.
- Product code is written with Codex only (corporate account), in the work GitHub.
- Local models **may** process corporate data. Work memory **may** be stored on the Mac Studios. Corporate data must **never** reach non-corporate cloud AI.
- M365 can't be reached from devices the employer doesn't manage. IT allows Hermes Agent and a VPN client on the laptop.
- No family data flows into the work side.
- Bart has checked the IP clause in his contract and is fine putting non-confidential tools in his personal private GitHub (this repo).

### Business
- Three legal entities: Belgium, Austria, Kazakhstan.
- No sensitive data beyond ordinary customer data. Business data **may** go to Claude.
- Correspondence is mostly in English, with some German and Russian.
- Business systems stay self-hosted and open source. Billit is the existing external SaaS.

### Assistants
- Language: English (the son also needs Dutch).
- Autonomy: act after approval. Users can upgrade a task type to permanent approval after a few successful runs.
- Each person's memory is private, plus some shared family context.
- Interfaces: web chat, voice (mostly at the desk), WhatsApp, internal messaging. Devices: iOS, Android, macOS, Windows. Reachable while travelling.
- Infrastructure agents may make changes. Some kinds of change need approval.
- Cloud fallback for family and business: possible, optional. Work never falls back to non-corporate cloud.

### Budget & time
- Hardware: up to €15,000 only if it makes a real difference. Prefer existing hardware.
- Cloud: local models preferred. Claude Pro, upgrading to Max when needed. Cursor Pro+ until 2027-06-27, not renewing. No planned budget for pay-per-use cloud AI (see ADR-0001).
- Build time: up to 10 h/week, mostly directing AI coding agents. Operations after the build: about 5 h/month.
- Each technology choice needs a written justification (ADR).

## 4. Hardware
### Home
- 2× Mac Studio M5 Max, 128 GB. New, dedicated to this project.
- MacBook Air M4, 16 GB (wife). Mac mini M5 Pro, 64 GB (Bart; ordered, replaces the Intel Mac mini, ADR-0014). MacBook Pro M5 Pro (15-core CPU, 16-core GPU), 48 GB (son; ordered, replaces the 2021 iMac). Work MacBook Pro M3 Pro, 18 GB (managed).
- Rack with a NAS. The switch only has 1 GbE ports free.
- A refresh of the client machines is possible within the hardware budget.

### Data center (colocation, owned by the business, mostly written off)
- 5× HP DL380 Gen9, each 2× E5-2690 v3 with 196 GB RAM, no GPU. Proxmox with Ceph: 10 TB HDD, 13 TB SSD. 2× 40 GbE.
- 1× 1U standalone Proxmox node for testing and for external monitoring of the cluster (the "monitoring node", netrik.net).
- An OmniOS ZFS storage array for local backups.
- Network:
  - 2× EdgeRouter Infinity running BGP to announce VLAN 991, also acting as firewalls
  - a Nexus switch with 40 GbE interfaces
  - an EdgeSwitch for 1 GbE backup connectivity and iLO
- No hardware changes in the DC (other than the Studios in phase 11).
- A 1.5–2 h drive away. Visited about once a year.
- Backups: on-site only today.

## 5. Network (as is)
- **Home:** UDM Pro, UniFi switching, 10 GbE backbone. 1 Gbit down / 50 Mbit up, fixed public IP.
- **Data center:** EdgeRouter Infinity (EdgeOS, legacy product line). Redundant symmetrical 1 Gbit.
- **Site-to-site IPsec** (policy-based today). Limited by the home uplink.
- **DNS:** the owner runs his own authoritative DNS servers.
- **Internet-facing servers** have interfaces in both VLAN 991 (public) and 1010 (VMs). To be changed (ADR-0008).

| Site | VLAN | Subnet | Use |
|---|---|---|---|
| Home | 1 | 192.168.1.0/24 | Home network |
| Home | 2 | 192.168.2.0/24 | Guest |
| Home | 3 | 192.168.3.0/24 | Work |
| DC | 991 | public /24 | Public |
| DC | 101 | 10.1.1.0/24 | 40 GbE infra |
| DC | 102 | 10.1.2.0/24 | 1 GbE infra |
| DC | 103 | 10.1.3.0/24 | iLO |
| DC | 1010 | 10.10.0.0/16 | VM network |

## 6. Data-center workloads (as is)
Unless noted, each VM has interfaces in both VLAN 991 and 1010.

| VM | Role | Intent |
|---|---|---|
| Plesk | A few WordPress sites, DNS master, Let's Encrypt (wildcard, copied by scripts) | Sites → static. Move the DNS master and certificates off. Retire. |
| 2× BIND | DNS secondaries | Rebuild on new VMs and migrate |
| Mail gateway (infra) | Proxmox Mail Gateway for infrastructure alerts | Upgrade. Move to the monitoring node. |
| 2× mail gateway (prod) | Proxmox Mail Gateway production relays | Upgrade |
| UCS 5.0 — netrik.com | BOLT, the Belgian entity. Also serves bolt-consult.com, boltlabz.com. | Upgrade to 5.2 |
| UCS 5.0 — toplabz.com | Toplabz, the Austrian and Kazakh entities. Also serves topla.bz, toplabz.kz. External experts, accountants and consultants may have mailboxes or Nextcloud access. | Upgrade to 5.2 |
| UCS 5.0 — netrik.net (test/monitoring) | Testing and monitoring | Upgrade to 5.2. Move to the monitoring node. |
| UCS 5.0 — brinckman.me | Family. Half set up. | Upgrade to 5.2 |
| Mattermost | Company messaging (experiment) | Decide on a solution and roll it out |
| Odoo (dev + prod) | ERP | Replace with a custom app (ADR-0002) |
| Bareos (VLAN 1010 only) | Backup server | Keep. Verify. |
| Monitoring (VLANs 101/102/103/1010) | Zabbix, currently not installed | Rebuild on the monitoring node |

UCS apps in use:
- OpenID Connect Provider (Kopano Konnect). Deprecated; Keycloak is required for UCS 5.2.
- Kopano groupware. End of life on UCS.
- z-push (ActiveSync)
- Nextcloud
- OnlyOffice
- Directory services
- Jitsi Meet

Support status (checked 2026-11-26):
- UCS 5.0 went end-of-life on 2026-02-05.
- Proxmox Mail Gateway 8.2 security support ended in August 2026. 9.1 is current.
- Proxmox VE 9.2 is current.

## 7. Cross-cutting answers (2026-11-26)
| # | Topic | Answer |
|---|---|---|
| 1 | Execution | SSH moves from passwords to certificates. Claude executes through Claude Code on an admin workstation. **The owner reviews every command before it runs.** (ADR-0011) |
| 2 | Priorities | No hard dates. Do things in the right order, but show the benefit of assistants early. Knowledge capture for the business agent starts as early as possible. |
| 3 | Downtime | Acceptable when planned |
| 4 | UCS domains | netrik.net = monitoring/test. netrik.com = BOLT (BE). toplabz.com = Toplabz (AT + KZ). brinckman.me = personal. |
| 5 | Size | About 5.4 TB of mail + Nextcloud data. 5–25 users per domain. Toplabz has external users (experts, accountants, consultants). |
| 6 | Directory structure | Keep BOLT, Toplabz and personal as separate domains (ADR-0010) |
| 7 | Data protection | The contractor agrees to her mailbox history being used. Business data goes to Claude through the **API** (commercial terms). The owner will switch to Claude Max, which includes $100/month of API credits. |
| 8 | Retention | At least 10 years. In practice, nothing is deleted unless it has to be. |
| 9 | Repos | Separate repos (ADR-0012) |
| 10 | CI/CD | GitHub, GitHub Actions |
| 11 | Secrets | No password manager yet. Wants one (ADR-0013). |
| 12 | Subscriptions | Paid today: Proxmox VE servers and Proxmox Mail Gateway. Everything else should run without subscriptions unless clearly needed. |
| 13 | Alerts | To the owner, by email and WhatsApp |
| 14 | Data loss / downtime | "No data loss, ever." Planned downtime up to a day at the weekend. Accepted targets in `docs/plan.md` §6. |
| 15 | Colo | Remote hands available. Spare parts on hand. |

## 8. Business automation priorities
1. Quote-to-order for spare parts and equipment
2. Accounting processes
3. Logistics

There's a rich email and file history to learn from.
