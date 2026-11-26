# ADR-0004 — Work and home share inference compute and keep data separate

- **Status:** Accepted (employer confirmation still needed for phase 2 placement)
- **Date:** 2026-11-26

## Context
The employer allows local models to process corporate data (M365 mail, calendar and so on), and allows the work assistant's memory to be stored on the Mac Studios. Corporate data must never reach non-corporate cloud AI. The family's data must not flow into the work side.

## Options considered
1. **Dedicated hardware per domain.** Strong isolation, but it wastes capacity (see ADR-0003).
2. **Shared stateless inference with separate data.** Model servers hold no state once prompt logging is off. Isolation is enforced on storage, credentials and network paths.

## Decision
Option 2.
- Prompt and response logging is off on the model servers.
- Work memory and indexes live only in the work zone: the laptop, plus later a separate encrypted volume on Studio A that only work-bridge sources can reach.
- Work traffic never passes through a component that can route to non-corporate cloud (ADR-0007, point 4).

## Justification
A model server that keeps no state holds nothing to isolate. The risk is in data at rest and in routing, and those are separated explicitly.

## Consequences
- Logging settings on the model servers become security-relevant and need to be checked.
- **Before phase 2:** confirm with the employer that work memory on a Studio located in the business's colo (rather than at home) is acceptable.
