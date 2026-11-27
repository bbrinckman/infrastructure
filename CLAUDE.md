# Instructions for AI agents working in this repo

Read `README.md` first, then `docs/context.md`, then the relevant file in `docs/architecture/` and the ADRs it references.

## Hard rules
1. **Never add employer or corporate data.** This includes M365 content, work email, work code and names of internal work systems. The repo is personal and non-confidential. Work product code lives in the work GitHub and is written with Codex only.
2. **Never commit secrets.** That covers API keys, passwords, TSIG keys, VPN keys and certificates, tokens and certificates' private keys. Use `.env` files (git-ignored) or the secrets store chosen in step 3. If you find a secret in the tree, stop and tell the user.
3. **No personal or customer data.** No family members' messages, memory contents, customer records or email archives, not even as test fixtures. Use synthetic data.
4. **Work data never gets a route to non-corporate cloud AI.** When you touch the gateway, agent or network config, keep work traffic away from any path to Claude, OpenRouter, Nous Portal or other non-corporate clouds (ADR-0004, ADR-0007).
5. **Network changes follow `docs/architecture/01-placement-and-network.md`.** Default deny. Any new flow gets added to its allowed-flows table in the same change.

## Decisions
- Every technology or design choice gets an ADR in `docs/adr/`, using `docs/adr/template.md`. Number them in order and never renumber.
- An ADR states the context, the options considered, the decision and its justification, and the consequences. The owner wants a justification for each choice.
- To change a decision, write a new ADR that supersedes the old one, and mark the old one `Superseded by ADR-NNNN`.

## Conventions
- English throughout. Markdown docs, with tables for addressing and flows.
- Hostnames, not IPs, in application config. IPs appear only in network docs and network config.
- Keep the ops load low. The operations budget is about 5 h/month, so prefer fewer moving parts and boring, well-maintained components.

## Environment summary
- Home: UDM Pro (UniFi). VLANs 1 home, 2 guest, 3 work (untouched), 4 work bridge, 1021 AI inference (temporary, phase 1).
- Data center: EdgeRouter Infinity, Proxmox and Ceph on 5× DL380 Gen9. VLANs 991 public, 101–103 infra, 1010 business services, 1020 AI platform, 1030 DMZ, 1021 inference (phase 2).
- Inference: 2× Mac Studio M5 Max 128 GB, Studio A interactive and Studio B background (ADR-0003).
- Self-hosted authoritative DNS. Certificates via DNS-01 (ADR-0009).
