# Architecture 01 — Compute placement & network zones

_Draft v0.4, 2026-11-26. Decisions: ADR-0003 to ADR-0009._

## Summary
- **Studios.** Studio A handles interactive work, Studio B background work (ADR-0003). They start in the home rack (phase 1) and move to the data center later (phase 2), keeping the same subnet and names (ADR-0007).
- **AI platform.** Agents, memory, gateway and embeddings run as VMs in the data center on VLAN 1020 (ADR-0006, ADR-0008).
- **DMZ.** VLAN 1030 is the only internet-facing zone (ADR-0008).
- **Work laptop.** It reaches Studio A through the work bridge (VLAN 4) or the OpenVPN work profile, with the same configuration in both phases (ADR-0005, ADR-0007).

## Addressing
### Home (UDM Pro)
| VLAN | Subnet | Zone | Phase 1 | Phase 2 |
|---|---|---|---|---|
| 1 | 192.168.1.0/24 | Home clients + NAS | unchanged | unchanged |
| 2 | 192.168.2.0/24 | Guest | unchanged | unchanged |
| 3 | 192.168.3.0/24 | Work Wi-Fi | untouched | untouched |
| **4** | **192.168.4.0/24** | **Work bridge (new)** | One access port. DHCP **without a default gateway**, with routes `10.21.0.0/24` and `10.20.0.0/24` via 192.168.4.1 (option 121 if the UDM Pro supports it, otherwise set on the laptop). | unchanged |
| **1021** | **10.21.0.0/24** | **AI inference (new, temporary)** | Gateway `.1`, Studio A `.11`, Studio B `.12`. 1 GbE ports. | Removed at home |
| — | 192.168.14.0/24 | OpenVPN (UDM Pro): work laptop | Split tunnel, allowed IPs `10.21.0.0/24` and `10.20.0.0/24` | unchanged |
| — | 192.168.15.0/24 | OpenVPN (UDM Pro): admin | Management on both sites | unchanged |

Laptop route fallback, if the UDM Pro can't push option 121 (needs admin rights):
`networksetup -setadditionalroutes "<wired adapter>" 10.21.0.0 255.255.255.0 192.168.4.1 10.20.0.0 255.255.255.0 192.168.4.1`

### Data center (EdgeRouter Infinity)
| VLAN | Subnet | Zone | Phase 1 | Phase 2 |
|---|---|---|---|---|
| 991 | public /24 | Public | Only DMZ VMs (target state) | unchanged |
| 101–103 | 10.1.1–3.0/24 | Infrastructure / iLO | unchanged | unchanged |
| 1010 | 10.10.0.0/16 | Business services | unchanged. Internet-facing VMs lose their 991 interface during step 5. | |
| **1020** | **10.20.0.0/24** | **AI platform (new)** | Create now | unchanged |
| **1030** | **10.30.0.0/24** | **DMZ internal (new)** | Create now | unchanged |
| **1021** | **10.21.0.0/24** | **AI inference** | Reserved | Created. Studios move in with the same IPs. |

## Names (public authoritative DNS, private IPs — ADR-0007)
| Name | Target | Phase 1 | Phase 2 |
|---|---|---|---|
| `studio-a.<ai-subdomain>` | 10.21.0.11 | home | DC |
| `studio-b.<ai-subdomain>` | 10.21.0.12 | home | DC |
| `llm.<ai-subdomain>` | gateway VIP on 10.20.0.0/24 | DC | DC |

## Firewall — home UDM Pro, phase 1 (default deny between zones)
| # | From | To | Port | Action | Phase 2 |
|---|---|---|---|---|---|
| 1 | Work (192.168.4.0/24, 192.168.14.0/24) | 10.21.0.11 | 443 | allow | Same, now via IPsec |
| 2 | Work | 10.20.0.x home-context API | 443 | allow | unchanged |
| 3 | Work | anything else | any | drop | unchanged |
| 4 | any | Work | any | drop new connections | unchanged |
| 5 | 10.20.0.0/24 (via IPsec) | 10.21.0.0/24 | 443 | allow | Moves to the EdgeRouter |
| 6 | Admin (Bart's Mac, 192.168.15.0/24) | 10.21.0.0/24 | 22, 5900 | allow | Via IPsec |
| 7 | 10.21.0.0/24 | Internet | 443, 123, 53 | allow | Via DC egress |
| 8 | 10.21.0.0/24 | private ranges | any | drop | Moves to the EdgeRouter |
| 9 | 192.168.1.0/24 | 10.21.0.0/24 | any | drop | unchanged |
| 10 | DC backup host | NAS | backup port | allow | unchanged |

## Firewall — DC EdgeRouter (default deny between VLANs)
| # | From | To | What |
|---|---|---|---|
| 1 | 1020 AI platform | specific 1010 service APIs (mail, Nextcloud, ERP) | Per-agent allow-list, defined in step 3/4 |
| 2 | 1020 | 10.21.0.0/24 | 443 (via IPsec in phase 1, local in phase 2) |
| 3 | 1030 DMZ | specific backends in 1020 / 1010 | Reverse-proxy allow-list |
| 4 | Internet (991) | DMZ proxy | 443, plus whatever step 5 decides for mail |
| 5 | Home VLAN 1 | 1030 / 1020 web app, 1010 business services | Existing access plus the assistant web app |
| 6 | Home work (192.168.4.0/24, 192.168.14.0/24) | 10.20.0.x home-context API (+ 10.21.0.11 in phase 2) | 443 |
| 7 | 192.168.15.0/24 admin | 103 iLO, Proxmox management, 1021 SSH and Screen Sharing | Admin |
| 8 | 1020 / 1030 | 1010 | Nothing beyond rules 1 and 3 |

## IPsec: route-based (VTI) between the UDM Pro and the EdgeRouter
Replace the policy-based tunnel with VTI and static routes. Both devices support it.
- **Home → DC routes:** `10.10.0.0/16`, `10.20.0.0/24`, `10.30.0.0/24`, `10.1.3.0/24`, plus `10.21.0.0/24` in phase 2.
- **DC → home routes:** `192.168.1.0/24`, `192.168.4.0/24`, `192.168.14.0/24`, `192.168.15.0/24`, plus `10.21.0.0/24` in phase 1.

Filtering happens in the firewall rules above, not in the tunnel selectors.

## Remote access
- **Family:** WhatsApp and the web app through the DMZ with SSO and MFA. No VPN.
- **Admin:** OpenVPN on the UDM Pro, and the existing OpenVPN on the EdgeRouters as a second entry (ADR-0015).
- **Work laptop travelling:** its own OpenVPN profile and subnet with work-bridge rules.
- **Resilience:** optional 4G/5G backup WAN on the UDM Pro.

## Move checklist (phase 2)
1. **EdgeRouter:** create VLAN 1021 with gateway 10.21.0.1, apply firewall rules 2/7 for 1021 and egress, and set up the switch ports.
2. **Routes:** move `10.21.0.0/24` from the DC→home route set to the home→DC set. Remove VLAN 1021 from the UDM Pro.
3. **Studios:** shut down, transport, cable, then unlock FileVault over SSH.
4. **Nothing else changes:** DNS, certificates, gateway, laptop and Hermes stay as they are.

## Open items
- Does the UDM Pro support DHCP option 121 for VLAN 4?
- DNS server software. Is the AI subdomain outside Univention-managed zones? (ADR-0009)
- DC switch ports for the Studios (phase 2). Colo space and power, and a switched PDU.
- Employer OK with work memory on a Studio in the colo (ADR-0004, before phase 2)
- Result of the M365 Graph consent test (ADR-0005)
- EdgeRouter Infinity is a legacy product line. Consider replacing it during DC modernization.
