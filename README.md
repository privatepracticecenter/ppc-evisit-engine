# PPC E-Visit Engine

A lightweight, multi-specialty asynchronous intake engine for Health Works, Legal Works, and Finance Works.

## Core Architecture
- **Dual-Payload Model**: Routes non-sensitive ticket metadata to Supabase and confidential intake details directly to the provider's private Google Workspace Vault.
- **Progressive Encounter Framework**: Industry-agnostic notes that scale across clinical, legal, and financial reviews.

## Deployment Status

**[Verified]** `ppc-evisit-engine` is connected as the Git build source for the live `prescriber-engine` Worker. **[Unverified]** Whether the live Worker matches this repository; no Git-sourced deployment has been recorded.

- No Wrangler configuration file is currently tracked in this repository.
- The configured deploy command is `npx wrangler deploy`.
- The configured preview command is `npx wrangler preview`, which is not compatible with current Wrangler versions.
- `prescriber-engine` serves six production custom domains.
- The pipeline is presumed non-functional until a valid Wrangler configuration and preview/deploy flow are confirmed.
- Two other live Workers, `prescriberdesk` and `prescriber-works-desk`, share the `ppc-hub` Git repository and deploy command; do not add a Wrangler config there until their distinct targets are resolved.
- Do not infer or change live bindings from this repository without separate deployment evidence.

Deployment configuration and operational setup are documented in [DEPLOYMENT.md](DEPLOYMENT.md).
