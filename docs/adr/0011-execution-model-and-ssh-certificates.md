# ADR-0011 — Execution model: Claude Code on an admin workstation, SSH certificates, human approval

- **Status:** Accepted (tool details finalized in step 0.1)
- **Date:** 2026-11-26

## Context
- SSH access today uses usernames and passwords.
- The owner wants Claude to work on the systems directly, but to review every command before it executes.
- Planning sessions in claude.ai run in Anthropic's cloud and cannot reach the owner's network.

## Options considered
1. **Claude writes runbooks; the owner copies and pastes commands.** Safe, but slow and error-prone.
2. **Claude Code on an admin workstation with SSH access, requiring approval for every command.** Direct and reviewable.
3. **An autonomous operations agent with its own credentials.** Planned later (step 9.4), with approval gates. Too early now.

## Decision
Option 2.
- **Admin workstation:** a personal machine, never the work laptop. It runs Claude Code with this repo cloned. Command execution always prompts for approval; there is no auto-approve for shell commands that touch infrastructure.
- **Access path:** over the admin VPN (192.168.15.0/24, OpenVPN per ADR-0015) only.
- **SSH certificates:** an OpenSSH user CA, created with `ssh-keygen`.
  - Servers trust it through `TrustedUserCAKeys`.
  - User certificates are short-lived (days) and carry principals (for example `admin`).
  - Host certificates remove trust-on-first-use prompts.
  - Password authentication is disabled once certificates are proven on each host.
- **The CA private key** is encrypted and stored outside the repo, with an offline backup.
- **Network devices** that can't do certificates (EdgeOS, Nexus, iLO) use per-device SSH keys or local accounts with strong passwords stored in the password manager (ADR-0013).
- **Later:** move to short-lived certificates issued through Keycloak (for example step-ca) once phase 5 is done. The operations agent (9.4) gets its own principal with restricted rights.

## Justification
- Certificates remove passwords and per-host key distribution, and they expire on their own.
- Human approval of each command keeps the owner in control while Claude does the work.

## Consequences
- Every host gets touched once to install the CA public key and host certificate. That's automated in step 0.4.
- Planning stays in claude.ai or this repo; execution happens in Claude Code sessions on the admin workstation.
