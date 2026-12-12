# PPC E-Visit Engine

A lightweight, multi-specialty asynchronous intake engine for Health Works, Legal Works, and Finance Works.

## Core Architecture
- **Dual-Payload Model**: Routes non-sensitive ticket metadata to Supabase and confidential intake details directly to the provider's private Google Workspace Vault.
- **Progressive Encounter Framework**: Industry-agnostic notes that scale across clinical, legal, and financial reviews.

## Deployment Status

This repository is a source and integration candidate, not a verified source mapping for any existing Cloudflare Worker.

- No Wrangler configuration file is currently present.
- No live Worker name is assigned by this repository.
- It is not currently established that `ppc-evisit-engine` is the source for `prescriber-engine`, `prescriberdesk`, `prescriber-works-desk`, or `ppc-hub`.
- Do not infer or change live bindings from this repository without separate deployment evidence.

Deployment configuration and operational setup are documented in [DEPLOYMENT.md](DEPLOYMENT.md).
