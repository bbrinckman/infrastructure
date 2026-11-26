# ADR-0010 — Keep separate UCS directory domains per organization

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
There are four UCS 5.0 domains:
- **netrik.net:** monitoring and test
- **netrik.com:** BOLT, the Belgian entity
- **toplabz.com:** Toplabz, the Austrian and Kazakh entities, with external users
- **brinckman.me:** personal

All four need Keycloak and an upgrade to UCS 5.2. Consolidating would reduce the number of systems.

## Options considered
1. **One directory for everything.** Fewer servers and one Keycloak. But it mixes legal entities, external users and the family, and one compromise exposes all of them.
2. **One company directory (BOLT + Toplabz), plus personal.** Saves one domain, but mixes legal entities with different accountants and external users.
3. **Keep the current separation.**

## Decision
Option 3. BOLT, Toplabz and personal stay separate domains. netrik.net remains the test and monitoring domain and moves to the monitoring node.

## Justification
- The separation matches the legal and data boundaries.
- External users in Toplabz shouldn't share a directory with BOLT or the family.
- It's what runs today, so no migration risk is added.

## Consequences
- Each domain gets its own Keycloak realm.
- The AI platform has to trust several identity providers, or federate them. This is designed in step 8.1.
- Four UCS upgrades instead of fewer. The test domain is used to rehearse each step.
