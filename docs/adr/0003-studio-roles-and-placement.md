# ADR-0003 — Mac Studio roles and placement

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
There are two new Mac Studios (M5 Max, 128 GB each) and four kinds of workload:
- interactive chat and voice for four users, including work
- a business agent with a long backlog
- coding agents
- data-center operations agents

Options raised by the owner: (1) pool the two Studios, (2) one for home and one for work, (3) both for one side with cloud for the other. The data center is a 1.5–2 h drive away and visited about once a year.

## Options considered
1. **Pooled (256 GB).** The largest single model. No failover, only one model at a time, and the Studios must sit next to each other.
2. **Split by domain (home / work).** Strong separation, but poor use of capacity: work is one light user, while home has three users plus the business agent. No failover.
3. **Both for one domain, cloud for the other.** Workable, with Codex (corporate) as the work cloud.
4. **Split by kind of work.** Studio A interactive, Studio B background, each with a standby model for the other's role.

## Decision
Option 4.
- **Studio A:** interactive chat and voice for all assistants, including work.
- **Studio B:** the business agent, indexing, coding, operations, model comparisons.
- Each keeps a smaller standby model for the other's role.
- No pooling by default. The Studios are cabled with Thunderbolt 5 so pooling can be enabled per job.
- Cloud is the top tier: Claude for business and family (optional fallback, ADR-0001), Codex for work.

**Placement:**
- **Phase 1: home rack**, because the owner doesn't want to travel now.
- **Phase 2: data center**, the target.

## Justification
- Background agents can keep a machine busy for hours. Sharing one model server with chat would make every reply slow.
- Splitting by kind of work gives failover and uses both machines fully.
- The data center is the right long-term place because the agents run there (ADR-0006). With the Studios at home, every agent call depends on the home internet line, which makes it a single point of failure.
- Remote upkeep of headless Macs is now practical: FileVault can be unlocked over SSH on macOS 26 with Apple silicon, the Studios restart on their own after power loss, and a switched PDU allows remote power-cycling.

## Consequences
- All one-time physical steps happen during phase 1: setup, RDMA enablement in recovery mode, FileVault, Remote Login, auto-restart, burn-in.
- Phase 1 accepts a temporary dependency on the home internet line.
- The move is designed to need no configuration changes outside the network (ADR-0007).
