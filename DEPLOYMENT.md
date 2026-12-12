# Deployment and Configuration

## Current Status

- **[Verified]** `ppc-evisit-engine`, in `privatepracticecenter/ppc-evisit-engine`, is connected as the Git build source for the live Worker `prescriber-engine`, branch `main`, with auto-build and previews enabled.
- **[Verified]** `prescriber-engine` serves six production custom domains across six zones.
- **[Unverified]** Whether the deployed code matches this repository. The latest deployment is reported as coming from Quick Editor, not Git; the deployment timestamp differs between available configuration records and needs reconciliation.
- **[Verified]** The repository currently contains no Wrangler configuration file.
- **[Verified]** The configured deploy command is `npx wrangler deploy`.
- **[Verified]** The pipeline therefore has no repository-provided Wrangler `name` or target configuration and is presumed non-functional until resolved.
- **[Verified]** Five Workers are reported as Git-connected, but none has a recorded Git-sourced deployment; current maintenance is reported through API, dashboard, or Quick Editor.

Keep existing Workers and bindings unchanged until this pipeline question is resolved.

## Status Tags

- **[Verified]** — confirmed in repository or live configuration.
- **[Candidate]** — plausible but not yet confirmed.
- **[Unverified]** — not established by repository or deployment evidence.
- **[TBD]** — intentionally undecided.

## Worker Relationship Map

| Worker | Relationship |
| --- | --- |
| `prescriber-engine` | **[Verified]** Git build connection points to this repository. **[Verified]** Serves six production custom domains and has zero Worker routes in its deployed configuration. No D1, KV, R2, Queue, or service bindings were discovered. |
| `prescriberdesk` | **[Verified]** Separate live Worker; Git build connection points to `ppc-hub`. Holds a `desk-conversations` D1 binding. **[Verified]** Created via API on 2026-12-10; that binding was in the API deploy payload, not inherited from a repository config. |
| `prescriber-works-desk` | **[Verified]** Separate live Worker; Git build connection points to `ppc-hub`. No discovered D1 binding; it calls `api.gatewayhook.com` over HTTP. |
| `ppc-hub` | **[Verified]** Separate live Worker with D1, R2, Queue, and service bindings. Deployed from the API; no Git connection is configured on this Worker. Its six custom domains and card routes are listed below. |
| `ppc-evisit-engine` | **[Verified]** Configured Git connection for `prescriber-engine`. **[Unverified]** Deployed code equivalence. |

### `ppc-hub` Production Entry Points

The deployed Worker currently has six custom domains:

- `card.privatepracticecenter.com`
- `desk.centroprivado.com`
- `desk.privatepracticecenter.com`
- `directory.centroprivado.com`
- `directory.privatepracticecenter.com`
- `secure.privatepracticecenter.com`

These six domains are different from `prescriber-engine`'s six domains. The Worker has six routes across the `centroprivado.com` and `privatepracticecenter.com` zones:

| Route pattern | Worker |
| --- | --- |
| `card.centroprivado.com/*` | `ppc-hub` |
| `card.centroprivado.com/api/onboarding` | `ppc-hub` |
| `desk.privatepracticecenter.com/*` | `ppc-hub` |
| `directory.privatepracticecenter.com/*` | `ppc-hub` |
| `card.privatepracticecenter.com/*` | `ppc-hub` |
| `card.privatepracticecenter.com/api/onboarding` | `ppc-hub` |

Both `card.*` hostnames are attached to `ppc-hub` as custom domains and also have route entries. Each also has a broader `/api/*` route to `ppc-api`. Cloudflare evaluates the more-specific `/api/onboarding` pattern first, so that route is a load-bearing carve-out to `ppc-hub`, not a redundant duplicate. The `/*` route to `ppc-hub` is also present on both card hosts.

The other six route entries in the same two zones are:

| Route pattern | Worker |
| --- | --- |
| `*.centroprivado.com/*` | `card-templates` |
| `card.centroprivado.com/api/*` | `ppc-api` |
| `card.privatepracticecenter.com/api/*` | `ppc-api` |
| `directory.privatepracticecenter.com/api/*` | `ppc-api` |
| `request.privatepracticecenter.com/*` | `request-engine` |
| `connect.privatepracticecenter.com/*` | `connect-engine` |

The `*.centroprivado.com/*` route matches `desk.centroprivado.com` and `directory.centroprivado.com`, despite both being attached to `ppc-hub` as custom domains. The `card-templates` Worker code downloaded from Cloudflare calls `fetch(request)` for the request; it then may decorate HTML GET/HEAD responses using `HTMLRewriter`. Cloudflare treats a Worker on a Custom Domain as an origin and allows a matching route Worker to fetch that origin. Therefore these requests are forwarded through `card-templates` to the `ppc-hub` custom-domain origin, rather than bypassing `card-templates`. The pass-through path is verified in deployed code; whether every origin request succeeds is not established.

By contrast, `desk.privatepracticecenter.com` and `directory.privatepracticecenter.com` have explicit `ppc-hub` routes and no matching wildcard route in that zone. This creates a real routing asymmetry between the two domain suffixes.

## Recent Traffic Check

Cloudflare account HTTP analytics were queried for 2026-11-12 18:57 UTC through 2026-12-12 18:57 UTC. Counts below are adaptive-sampling estimates, grouped by custom hostname and edge response status; they do not identify which route or custom-domain attachment handled a request.

| Hostname | Estimated requests | Estimated status counts (2xx / 3xx / 4xx / 5xx) |
| --- | ---: | --- |
| `card.centroprivado.com` | 194 | 87 / 3 / 53 / 51 |
| `card.privatepracticecenter.com` | 25,520 | 556 / 130 / 20,018 / 4,816 |

For `/api/onboarding`, the estimate showed 5 requests to `card.centroprivado.com` (1×201, 4×500) and 3 requests to `card.privatepracticecenter.com` (3×500). This shows different traffic volume and response profiles between the hostnames, but does **not** establish that route overlaps caused the difference. The wildcard-to-`card-templates` route is a plausible contributor to cross-zone behavior differences; hostname-level analytics cannot attribute requests to a matched route. The sample also includes many 404 and 502 responses whose causes are not determined by this query. The API denied access to the response-latency field, so this check compares counts and statuses only.

The Worker with the six custom domains is not Git-connected. The two separate Workers connected to the `ppc-hub` repository are `prescriberdesk` and `prescriber-works-desk`; a push to that repository does not deploy the `ppc-hub` Worker.

## Deployment Pipeline

The configured build settings for `prescriber-engine` and both Workers connected to `ppc-hub` are reported as:

- Build command: empty
- Deploy command: `npx wrangler deploy`
- Preview deploy command: `npx wrangler preview`
- Root: `/`
- Path filters: none
- Build environment variables: none
- Build cache: off
- Trigger: push to `main`
- Build branches: all commits on `main`

This configuration has five important risks:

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

   No Git-sourced deployment has been recorded for the five Git-connected Workers. Current Worker maintenance is reported through API, dashboard, or Quick Editor. Do not infer that repository state equals live Worker state.

5. **Two Workers share one repository and deploy command**

   `prescriberdesk` and `prescriber-works-desk` both connect to `privatepracticecenter/ppc-hub`, branch `main`, with the same `npx wrangler deploy` command. The repository contains only a README and no Wrangler configuration. Do not add a Wrangler config to `ppc-hub` until the intended source and target for each Worker are resolved: one shared `name` would direct both builds at the same Worker, potentially leaving the other Worker stale while reporting a successful build.

## Configuration Boundaries

- **D1 / KV / R2 / Queue / service bindings** — **[TBD]** none are declared or referenced in this repository.
- **Google Apps Script Vault endpoint** — **[Unverified]** an external integration boundary; configure it per environment and never commit real URLs or credentials.
- **Supabase ledger** — **[TBD]** not verified as part of the deployed Worker; do not infer a database project or binding.
- **Secrets** — use Wrangler secrets or the dashboard secret store. Never commit credentials, `.dev.vars`, or build output containing secrets.

The repository is a static HTML, JavaScript, Markdown, CSS, and Apps Script collection. It has no package manifest or build script in its tracked files.

## Preparing a Deployment

Do not change live bindings or the pipeline until the target and source are confirmed.

1. Confirm that the repository state intended for `prescriber-engine` is deployable and corresponds to the live application.
2. Resolve how `prescriberdesk` and `prescriber-works-desk` should map to source repositories and distinct Worker names.
3. Add Wrangler configuration only to a repository with an explicitly chosen Worker target; do not add one to `ppc-hub` while both connected pipelines share the same command.
4. Decide whether a build command is needed. For static repository assets, an explicit empty build step and Wrangler asset configuration may be sufficient.
5. Replace the preview command with a valid preview flow supported by the selected Wrangler version.
6. Add path exclusions for documentation and non-runtime assets before enabling broad `main` deployments.
7. Deploy or preview on a non-`main` branch or isolated target first.
8. Declare only bindings and variables referenced by the actual deployed code.
9. Confirm production domains remain unchanged after a successful Git deploy.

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
- **[TBD]** What are the intended separate source repositories and Wrangler `name` values for `prescriberdesk` and `prescriber-works-desk`?
- **[Unverified]** Why do available records report different timestamps for the last `prescriber-engine` deployment?
