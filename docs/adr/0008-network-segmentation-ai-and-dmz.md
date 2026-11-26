# ADR-0008 — Dedicated VLANs for the AI platform and a DMZ

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
- In the data center, all VMs share VLAN 1010 (`10.10.0.0/16`).
- Internet-facing servers have interfaces in both VLAN 991 (public) and 1010, so a compromised public server sits directly on the internal network.
- The new agents process untrusted input (customer email, WhatsApp, web pages) and hold credentials for mail, files, ERP and Proxmox, which exposes them to prompt injection.
- WhatsApp delivery and phone access without a VPN need public endpoints.

## Options considered
1. **Everything in 1010, with Proxmox per-VM firewall rules.** No new VLANs. But the rules are spread across VMs, and the data-center operations agent (which has Proxmox API access) could change its own firewall.
2. **Dedicated VLANs with filtering on the EdgeRouter.** One boundary in one place, outside the agents' reach.

## Decision
Option 2:
- **VLAN 1020 / `10.20.0.0/24`:** AI platform. Agents reach only the specific business APIs they need, through the EdgeRouter.
- **VLAN 1030 / `10.30.0.0/24`:** DMZ internal side. A reverse proxy with SSO and MFA, and the WhatsApp webhook receiver. It is the only component with an interface in VLAN 991, and it forwards to an allow-list of backends.
- **Existing internet-facing servers** (mail, Nextcloud, Jitsi and others) move behind the DMZ pattern and drop their direct 991 + 1010 dual-homing. The owner agreed. Scheduled with step 5.

## Justification
Agents exposed to untrusted content and internet-facing services are the two most likely footholds for an attacker. A router-level boundary contains both, at the cost of one VLAN and a handful of rules each.

## Consequences
- The EdgeRouter's firewall rule set grows and must be documented in the network architecture's allowed-flows table.
- Services that need inbound internet traffic that isn't HTTP (for example SMTP on 25) need DMZ treatment. That's decided in step 5.
- The data-center operations agent must not have write access to the EdgeRouter, or only with approval for each change.
