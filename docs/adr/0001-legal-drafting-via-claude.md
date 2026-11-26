# ADR-0001 — Legal and contract drafting goes to Claude, not to new hardware

- **Status:** Proposed (to be validated by a blind comparison)
- **Date:** 2026-11-26

## Context
The business needs legal documents and contracts drafted for three legal entities (BE, AT, KZ). Local models on 128 GB Mac Studios may not be good enough. The options raised were a Mac Studio M5 Ultra 256 GB (about $10–11k) or a Claude API budget. Business data may go to Claude. The hardware budget is at most €15k, and there is no planned budget for pay-per-use cloud AI.

## Options considered
1. **Mac Studio M5 Ultra 256 GB.** It runs a somewhat larger mid-tier open model. The best open-weight models (about 0.5–2.8T parameters) still don't fit, and a 512 GB Studio is about $22k, which is over budget. It takes a large share of the hardware budget.
2. **Pool the two existing Studios (256 GB) over Thunderbolt 5 with RDMA.** No cost. It loses failover while pooled, and the quality gain is the same modest one as option 1.
3. **Claude via the API for high-stakes drafting.** Frontier quality. Low volume means low cost: about $0.50–1 per drafting session on Opus 5.5 at $4/$20 per MTok. Needs a capped budget.

## Decision
Route legal and contract drafting, and other high-stakes business writing, to Claude via the API with a hard monthly cap set in the Console. Everything else stays local. Drafting is grounded in a clause library and past contracts. A lawyer reviews anything material, especially for KZ and AT.

## Justification
- Published contract-review benchmarks show proprietary models ahead of open-weight models.
- At this volume, the API costs tens of euros a month against roughly €10k of hardware.
- Business data is allowed in the cloud.

## Consequences
- A small recurring API cost with a hard cap.
- **Validation before accepting:** a blind comparison on 5–10 real past documents (one Studio, two pooled Studios, Claude).
- Revisit if open-weight quality on 128–256 GB closes the gap, or if volume grows a lot.
