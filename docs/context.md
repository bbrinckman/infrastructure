# Context & requirements

_Last updated: 2026-11-26. Decisions live in `docs/adr/`; this file holds the requirements and constraints they rest on._

## 1. Goals
- A personal assistant for each family member, with memory, that learns what help each person needs and takes tasks off their hands.
- A work assistant for Bart that helps across work and home without leaking work data.
- Help managing and modernizing the business's data center.
- Software that automates the business's processes, including an agent that takes over most of the full-time contractor's role.
- Study support for the son: planning, explanations, exercises. It must not do his work.

## 2. People & roles
| Person | Context | Needs |
|---|---|---|
| Bart | Works from home for an employer (work VLAN). Runs the IT for his wife's business. | Assistant across work and home (calendar, email, messaging, admin). Data-center operations and modernization. Software development. |
| Wife | Runs a small company that sells laboratory equipment and builds automated labs for material science. Works from home. | Personal assistant. A business agent. Process automation. Drafting legal documents and contracts. |
| Son | Last year of secondary school (demanding school), science/maths track, in English and Dutch. Heading for maths, physics or electrical engineering. | Planning, explanations, exercises. Carries on into university. |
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
- MacBook Air M3, 8 GB (wife). Mac mini 2019, Intel (Bart). iMac 2021 (son). Work MacBook Pro M3 Pro, 18 GB (managed).
- Rack with a NAS. The switch only has 1 GbE ports free.
- A refresh of the client machines is possible within the hardware budget.

### Data center (colocation, owned by the business, mostly written off)
- 5× HP DL380 Gen9, each 2× E5-2690 v3 with 196 GB RAM, no GPU. Proxmox with Ceph: 10 TB HDD, 13 TB SSD. 2× 40 GbE.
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
- Univention, Kopano groupware, Nextcloud, Jitsi, messaging, Odoo Community (barely used).
- Not maintained for a while. Modernization focuses on software and automation.
- Kopano and Nextcloud may be replaced, staying self-hosted and open source.

## 7. Business automation priorities
1. Quote-to-order for spare parts and equipment
2. Accounting processes
3. Logistics

There's a rich email and file history to learn from.
