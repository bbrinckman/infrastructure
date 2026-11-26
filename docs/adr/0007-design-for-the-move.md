# ADR-0007 — Design the phase 1 home install for a seamless move to the data center

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
The Studios start at home and move to the data center later (ADR-0003). The move should change as little as possible, and should change nothing on the managed work laptop.

## Decision
1. **Stable subnet.** The Studios use VLAN 1021, `10.21.0.0/24`, from day one: Studio A `.11`, Studio B `.12`, gateway `.1`. The UDM Pro hosts the subnet in phase 1 and the EdgeRouter in phase 2. Addresses and firewall objects don't change.
2. **Names, not IPs.** Clients use DNS names (`studio-a`, `studio-b`, `llm`) under one AI subdomain. The names are published in the owner's **public** authoritative DNS, pointing to private IPs, so the corporate laptop resolves them whatever DNS it uses. Certificates come from Let's Encrypt (ADR-0009), which the corporate laptop trusts without installing a private CA.
3. **Gateway for platform agents.** Platform agents call an LLM gateway on VLAN 1020, never the Studios directly. The move only changes the gateway's backend settings. The gateway product is chosen in step 2.
4. **Work bypasses the gateway.** The laptop calls `studio-a` directly, and Hermes falls back to Codex itself. Work data never touches a component that has routes to non-corporate cloud.
5. **The laptop's configuration is identical in both phases:** the same routes (`10.21.0.0/24` and `10.20.0.0/24` via 192.168.4.1), names and WireGuard profile.
6. **Route-based IPsec (VTI)** between the UDM Pro and the EdgeRouter Infinity, which both support it. The move then means changing routes, not renegotiating policy selectors.

## Justification
Every item removes a reconfiguration step from the move, or removes something that would break on the managed laptop (a private CA, internal-only DNS).

## Consequences
- A public DNS zone exposes private IP addresses. That's harmless, since they aren't reachable from the internet.
- The gateway becomes a critical component and must be highly available on Proxmox.
