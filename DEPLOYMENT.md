# Deployment and Configuration

## Current Status

- **[Verified]** `ppc-evisit-engine`, in `privatepracticecenter/ppc-evisit-engine`, is the configured Git build source for the live Worker `prescriber-engine`, branch `main`, with auto-build and previews enabled.
- **[Verified]** `prescriber-engine` serves six production custom domains across six zones.
- **[Unverified]** Whether the deployed code matches this repository. The latest deployment recorded in the available configuration came from Quick Editor on 2026-11-26, not Git.
- **[Verified]** The repository currently contains no Wrangler configuration file.
- **[Verified]** The configured deploy command is `npx wrangler deploy`.
- **[Verified]** The pipeline therefore has no repository-provided Wrangler `name` or target configuration and is presumed non-functional until resolved.

Keep existing Workers and bindings unchanged until this pipeline question is resolved.

## Status Tags

- **[Verified]** — confirmed in repository or live configuration.
- **[Candidate]** — plausible but not yet confirmed.
- **[Unverified]** — not established by repository or deployment evidence.
- **[TBD]** — intentionally undecided.

## Worker Relationship Map

| Worker | Relationship |
| --- | --- |
| `prescriber-engine` | **[Verified]** Git build source is this repository. **[Verified]** Serves six production custom domains. No D1, KV, R2, Queue, or service bindings were discovered in its deployed configuration. |
| `prescriberdesk` | **[Verified]** Separate live Worker; Git build source is `ppc-hub`. Holds a `desk-conversations` D1 binding; repository code references to that binding are not confirmed. |
| `prescriber-works-desk` | **[Verified]** Separate live Worker; Git build source is `ppc-hub`. No discovered D1 binding; it calls `api.gatewayhook.com` over HTTP. |
| `ppc-hub` | **[Verified]** Separate live Worker with D1, R2, Queue, and service bindings. Deployed from the API; no Git connection is configured. The repository named `ppc-hub` is not its verified source mapping. |
| `ppc-evisit-engine` | **[Verified]** Configured Git source for `prescriber-engine`. **[Unverified]** Deployed code equivalence. |

## Deployment Pipeline

The configured build settings are:

- Build command: empty
- Deploy command: `npx wrangler deploy`
- Preview deploy command: `npx wrangler preview`
- Root: `/`
- Path filters: none
- Build environment variables: none
- Build cache: off
- Trigger: push to `main`
- Build branches: all commits on `main`

This configuration has four important risks:

1. **Missing Worker configuration**

   `npx wrangler deploy` requires Wrangler configuration containing a Worker `name`. This repository has no `wrangler.jsonc` or `wrangler.toml`, so the next push cannot currently establish a valid target without a repository or pipeline change.

2. **Deprecated preview command**

   `npx wrangler preview` is not a valid preview command in current Wrangler versions. Use `npx wrangler versions upload` as the candidate preview mechanism until the intended Wrangler version and preview flow are confirmed.

3. **Production blast radius**

   `prescriber-engine` serves:

   - `ppc.prescriberworks.com`
   - `ppc.prescriberdirectory.com`
   - `ppc.perdiemprescribers.com`
   - `ppc.secure-prescriberlink.com`
   - `ppc.prescribersonthego.com`
   - `ppc.travelingprescribers.com`

   Once Git deployment works, every eligible push to `main` can deploy to all six domains. At present, documentation commits and runtime commits have no path separation.

4. **No Git deployment provenance**

   The Quick Editor deployment was recorded after the current Git connection was configured, but no Git-sourced deployment has been recorded. Do not infer that repository state equals the live Worker state.

## Configuration Boundaries

- **D1 / KV / R2 / Queue / service bindings** — **[TBD]** none are declared or referenced in this repository.
- **Google Apps Script Vault endpoint** — **[Unverified]** an external integration boundary; configure it per environment and never commit real URLs or credentials.
- **Supabase ledger** — **[TBD]** not verified as part of the deployed Worker; do not infer a database project or binding.
- **Secrets** — use Wrangler secrets or the dashboard secret store. Never commit credentials, `.dev.vars`, or build output containing secrets.

The repository is a static HTML, JavaScript, Markdown, CSS, and Apps Script collection. It has no package manifest or build script in its tracked files.

## Preparing a Deployment

Do not change live bindings or the pipeline until the target and source are confirmed.

1. Confirm that the repository state intended for `prescriber-engine` is deployable and corresponds to the live application.
2. Add `wrangler.jsonc` or `wrangler.toml` with `"name": "prescriber-engine"` if this repository is intended to deploy that exact Worker.
3. Decide whether a build command is needed. For static repository assets, an explicit empty build step and Wrangler asset configuration may be sufficient.
4. Replace the preview command with a valid preview flow supported by the selected Wrangler version.
5. Add path exclusions for documentation and non-runtime assets before enabling broad `main` deployments.
6. Deploy or preview on a non-`main` branch or isolated target first.
7. Declare only bindings and variables referenced by the actual deployed code.
8. Confirm that the six production custom domains remain unchanged and continue resolving after a successful Git deploy.

Candidate deployment commands remain **[TBD]** until the Wrangler entry point, asset layout, and version are confirmed. Do not assume `npx wrangler deploy` is valid merely because it is configured.

## Integration Contract

Before production deployment, reconcile the two payload contracts:

- `engine/route-intake.js` sends `client_name`, `client_email`, `client_dob`, `intake_answers`, and `attestations` at the top level.
- `workflows/apps-script-vault.gs` expects `payload.data` and `payload.vertical`.

Use one contract across the browser form, router, and Vault endpoint.

## Verification

- The repository contains a Wrangler configuration with `name: prescriber-engine`.
- A preview build from a non-`main` branch succeeds.
- The configured deploy command completes from Git rather than Quick Editor.
- The deployed code is reviewed before promotion.
- The six production domains still resolve to `prescriber-engine`.
- No live binding is changed without an explicit code reference and approval.
- No secrets appear in repository files or build output.

## Open Questions

- **[Unverified]** Does this repository contain deployment configuration elsewhere or in an uninspected build source?
- **[Unverified]** Does the live `prescriber-engine` code match this repository?
- **[TBD]** Should `prescriber-engine` continue to deploy from Git, Quick Editor, or neither?
- **[TBD]** Which build, lint, and test commands should the pipeline run?
- **[TBD]** Which bindings and environment variables does the production deployment require?
- **[TBD]** Which preview mechanism and Wrangler version are intended?
