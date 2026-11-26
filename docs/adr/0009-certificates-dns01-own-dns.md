# ADR-0009 — TLS certificates via ACME DNS-01 on the owner's authoritative DNS

- **Status:** Proposed (depends on which DNS server software is used)
- **Date:** 2026-11-26

## Context
- Endpoints like `studio-a` have private IPs, so Let's Encrypt can't validate them over HTTP. A DNS-01 challenge is required.
- The managed work laptop won't trust a private CA.
- The owner runs his own authoritative DNS servers.

## Options considered
1. **Private CA.** Simple to run, but the corporate laptop and family devices would need the CA installed. Rejected.
2. **A self-hosted acme-dns service plus CNAME delegation.** Only useful if the DNS provider has no API.
3. **DNS-01 through RFC 2136 dynamic updates** to the owner's own authoritative servers, authenticated with a TSIG key limited to `_acme-challenge` records in the AI subdomain.

## Decision
Option 3, if the DNS software supports RFC 2136. BIND, PowerDNS and Knot all do. Otherwise, option 2.

## Justification
No extra service, no third party. Standard ACME clients support RFC 2136 directly.

## Consequences
- The TSIG key is a secret. It goes in the secrets store, never in this repo.
- Scope the key with an update policy, so it can only touch `_acme-challenge.*` records in the AI subdomain.
- **Open:** which DNS server software is used, and is it Univention-managed? Univention manages its own BIND zones through LDAP, so dynamic updates should target a zone outside Univention's control.
