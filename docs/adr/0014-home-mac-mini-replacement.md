# ADR-0014 — Replace the Intel Mac mini with a Mac mini M5 Pro, 64 GB

- **Status:** Proposed (purchase decision by the owner)
- **Date:** 2026-11-26

## Context
- The owner's main machine, which is also the admin workstation (ADR-0011), is an Intel Mac mini from the 2018 generation.
- Mac mini 2018 can't run macOS 26 Tahoe. Its last OS, macOS 15 Sequoia, is expected to get its final security update in 2027.
- The admin workstation holds the SSH CA keys and has access to every system, so it must stay on a supported OS.
- After phase 11, both Studios are in the data center and there is no local inference at home.
- The owner would like a model at home, and possibly a personal Hermes agent on this machine. The *work* assistant stays on the work laptop (ADR-0005).
- Current options: the Mac mini with M5 Pro (shipping since September 2026) supports up to 64 GB with 307 GB/s memory bandwidth, and offers 10 GbE. The M6 model tops out at 32 GB.

## Options considered
1. **Keep the Intel Mac mini.** €0. Loses security updates within about a year, no useful local inference, slow.
2. **Mac mini M6 (≤ 32 GB).** Cheaper, and fine for admin work. Only small local models.
3. **Mac mini M5 Pro, 64 GB.** A supported, fast admin workstation that can also run a home model.
4. **A third Mac Studio.** Far more capability than home needs, and it eats the hardware budget.

## Decision
Option 3, proposed: Mac mini M5 Pro, 64 GB, 1 TB SSD (10 GbE optional; the home switch currently has only 1 GbE ports free). Roughly $2.7–3k list price in the US configurator. Check the EU price. It counts against the €15k hardware budget.

## Justification
- **Security first.** The machine that holds all admin keys must be on a supported OS for the life of this project.
- **A home inference node.** 64 GB comfortably runs a ~27–35B model at 8-bit, or larger MoE models at 4-bit. That's enough for:
  - drafting and summarizing
  - desk voice (speech-to-text and text-to-speech)
  - a personal agent
  - keeping assistants partly usable when the DC or the home line is down (after phase 11)
- **A test bench.** Serving and model experiments without touching the production Studios.
- **Limits.** Its memory bandwidth (307 GB/s) is well below the Studios', so it complements them and doesn't replace them. Legal drafting still goes to Claude (ADR-0001).

## Consequences
- A daily-driver machine doubling as admin workstation and model host has a larger attack surface. Mitigations:
  - a separate macOS admin account for infrastructure work
  - the CA keys encrypted at rest
  - FileVault on
- Whether *work* traffic may use this machine for inference (instead of Studio A) is a separate decision. It would need the employer's agreement, because ADR-0004 covers the Studios.
- Migration from the Intel mini: copy the encrypted `~/.ssh-ca`, reinstall the tools, re-clone the repos.
