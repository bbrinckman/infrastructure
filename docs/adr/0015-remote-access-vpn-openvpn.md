# ADR-0015 — Remote-access VPN: OpenVPN at both sites

- **Status:** Accepted
- **Date:** 2026-11-27
- **Amends:** the VPN technology named in ADR-0005, ADR-0007 and ADR-0011 (WireGuard → OpenVPN). Their other decisions stand.

## Context
- Admin access while travelling is needed from three devices: the Mac mini, a Windows laptop and the work MacBook (runbook 0.1).
- The work laptop also needs a travel profile for Hermes (the work bridge).
- The DC EdgeRouters already run OpenVPN, used with OpenVPN Connect, which doesn't support WireGuard.
- The UDM Pro supports both OpenVPN and WireGuard servers.

## Options considered
1. **WireGuard at home, OpenVPN at the DC.** Two client apps on every device.
2. **WireGuard at both sites.** EdgeOS has no native WireGuard, only an unofficial package, on a legacy router line due for replacement.
3. **A multi-protocol client.** Adds a less common, often commercial, client on every device, including the managed work laptop.
4. **OpenVPN at both sites,** with one client and one profile per site.

## Decision
Option 4.
- **Home:** OpenVPN server on the UDM Pro, with an admin profile (192.168.15.0/24) and a work-laptop profile (192.168.14.0/24).
- **DC:** the existing OpenVPN on the EdgeRouters stays as the second entry.
- Split tunnels only, never a default route.

## Justification
- It matches what's already deployed, works on the current EdgeRouters, and needs one client on macOS and Windows.
- WireGuard's performance advantage is irrelevant for admin traffic.
- Two independent entry points give resilience: either site down still leaves a way in.

## Consequences
- The DC OpenVPN client pool (a 10.x range) is checked for overlaps and added to the site-to-site routes (0.2).
- EdgeOS's older OpenVPN gets its TLS and cipher settings reviewed (0.2).
- Revisit WireGuard when the EdgeRouters are replaced during DC modernization.
