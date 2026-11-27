# ADR-0013 — Password manager and secrets handling

- **Status:** Accepted
- **Date:** 2026-11-26

## Context
- No password manager is in use.
- People need one: the owner, his wife, his son, and the business team, with shared collections for the business and the family.
- Machines need secrets too: TSIG keys, API keys, VPN keys and certificates, database passwords, the SSH CA key backup.
- Preferences: self-hosted, no extra subscriptions, low operations load.
- Keycloak will provide SSO (step 5.2).

## Options considered
**For people:**
1. **Bitwarden cloud.** Least operations, but a subscription and not self-hosted.
2. **Vaultwarden (self-hosted, Bitwarden-compatible).** Uses the official Bitwarden apps on every platform. Lightweight, free. Supports SSO through OpenID Connect since 1.35.0.
3. **Passbolt.** Team-oriented and GPG-based, with a weaker family experience.
4. **1Password.** Excellent, but a subscription and not self-hosted.

**For machines:**
1. **HashiCorp Vault / OpenBao.** Powerful, but another critical service to run and unseal.
2. **SOPS with age:** secrets stored encrypted in Git, decrypted at deploy time by CI or the admin workstation. No server.
3. **Vaultwarden plus Bitwarden CLI.** Couples machine deploys to a human tool.

## Decision
- **People: Vaultwarden.**
  - Organizations: Family, BOLT and Toplabz, with collections per team.
  - Login through Keycloak SSO once phase 5 is done. Until then, master password plus 2FA.
- **Machines: SOPS with age.**
  - Recipients: the admin workstation key, plus one key per CI runner.
  - The age private keys and the SSH CA key are also stored in Vaultwarden, with a printed or offline recovery copy.

## Justification
- Vaultwarden meets the self-hosted and no-subscription preferences with mature clients.
- SOPS adds no running service, so it adds no operations load, and secrets are versioned with the code that uses them.

## Consequences
- **The password vault becomes critical infrastructure.** Bitwarden clients keep an offline copy of the vault, encrypted exports go into backups, and the Vaultwarden VM runs on the cluster with Ceph.
- **The bootstrap order matters.** Vaultwarden is deployed early (step 0.4) so that the existing passwords and the new CA keys have a home.
- It's placed on VLAN 1020 or 1010 and published through the DMZ only after step 4.3. Until then it's reachable over VPN only.
