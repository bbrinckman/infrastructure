# ADR-0006 — The AI platform runs in the data center

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
The agents and their supporting services need always-on compute and storage with backups:
- agent runtimes for family, business and data-center operations
- memory and vector stores
- orchestration, embeddings and the model gateway

The Proxmox/Ceph cluster (5× DL380 Gen9, 196 GB RAM each) has plenty of spare capacity, but no GPUs.

## Options considered
1. **On the Mac Studios.** Takes memory away from models. macOS is a weaker host for long-running Linux services.
2. **On new hardware at home.** Costs money, and home has a single internet link and no redundancy.
3. **VMs on the data center cluster.** Already paid for, highly available through Ceph, with existing backups. Close to the business data (mail, files, ERP).

## Decision
Option 3. Platform VMs sit on VLAN 1020 (ADR-0008).

## Justification
Existing capacity, redundancy and proximity to business data, at no extra cost. The Gen9 CPUs are suitable for everything except interactive LLM inference.

## Consequences
- During phase 1 (Studios at home), model calls cross IPsec. A home internet outage stops the agents, which then fall back to cloud or wait.
- The family's personal assistant data lives in the business's colo. This was accepted by the owner.
