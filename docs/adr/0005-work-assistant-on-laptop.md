# ADR-0005 — The work assistant runs on the managed work laptop (Hermes Agent)

- **Status:** Accepted (M365 access method still to be confirmed)
- **Date:** 2026-11-26

## Context
- The employer's M365 can't be reached from devices it doesn't manage, so an always-on agent on a Studio can't reach work mail or calendar.
- The work laptop is managed and allows: an open-source agent (Hermes), a VPN client (OpenVPN, ADR-0015), and a dual-homed wired connection to home.

## Options considered
1. **Agent on a Studio.** Always on, but blocked by the employer's sign-in rules for M365.
2. **Codex only.** Sanctioned, but no local models, and limited ability to run as a scheduled assistant.
3. **A lightweight agent on the laptop**, using Studio A for models and Codex as fallback.

## Decision
Option 3, using **Hermes Agent** (Nous Research, MIT license).
- **Model endpoints:** `studio-a` (primary) and Codex (fallback). Nous Portal, OpenRouter and hosted tool gateways are disabled.
- **Tools:**
  - M365 through a Microsoft Graph MCP server with delegated permissions
  - one working folder
  - no unrestricted shell
- **Home context:** a read-only API in the data center.

## Justification
- Hermes is open source and supports any OpenAI-compatible endpoint, MCP, scheduled automations and persistent memory.
- Running on the managed device satisfies the employer's sign-in rules.

## Consequences
- The assistant only runs while the laptop is awake.
- **M365 consent:** test whether the tenant lets users approve the app themselves. The preferred end state is an app registration owned by the company (IT), configured through `MS365_MCP_CLIENT_ID` and `MS365_MCP_TENANT_ID`.
- The laptop's configuration must be identical in phase 1 and phase 2 (ADR-0007).
