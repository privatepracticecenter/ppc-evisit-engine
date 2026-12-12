# Deployment and Configuration

## Current Status

`ppc-evisit-engine` is a source candidate for the e-visit/intake experience. It does not currently contain a Cloudflare Wrangler configuration and is not verified as the deployed source of an existing prescriber Worker.

Keep existing Workers unchanged until a deployment target and source-to-Worker mapping are explicitly chosen.

Use these status tags throughout this document:

- **[Verified]** — confirmed in repository or live configuration.
- **[Candidate]** — plausible but not yet confirmed.
- **[Unverified]** — not established by repository or deployment evidence.
- **[TBD]** — intentionally undecided.

| Worker | Repository relationship |
| --- | --- |
| `ppc-hub` | Separate live hub Worker with D1, R2, Queue, and service bindings; **[Unverified]** relationship to this repository |
| `prescriberdesk` | Separate live Worker bound to `desk-conversations`; **[Unverified]** relationship to this repository |
| `prescriber-works-desk` | Separate live Worker; no discovered bindings in the deployed configuration; **[Unverified]** relationship to this repository |
| `prescriber-engine` | Separate live Worker serving prescriber custom domains; **[Unverified]** relationship to this repository |
| `ppc-evisit-engine` | Source candidate for an intake implementation; no Wrangler config or confirmed live Worker mapping |

## [Candidate] Runtime and Local Setup

The repository is currently a static HTML, JavaScript, Markdown, CSS, and Apps Script collection. No package manifest, build script, or test runner is present.

- Browser runtime: **[Candidate]** modern browser with JavaScript enabled.
- Local server: **[Candidate]** Python's built-in HTTP server or another static file server.
- Package manager: **[TBD]** no package manager is required to inspect the current HTML files.
- Node.js: **[TBD]** no Node.js build is currently defined.
- Cloudflare Workers runtime: **[TBD]** the repository is not proven to target Workers.

For read-only local inspection, from the repository root:

```sh
python3 -m http.server 8080
```

Open `http://localhost:8080/forms/health-intake.html`, `.../legal-intake.html`, or `.../finance-intake.html` as applicable. Do not enter real patient or client data during local testing.

This server only serves the repository files. It does not configure Supabase, Google Vault, Cloudflare bindings, or a deployment target.

## Configuration Boundaries

The repository contains two external integration endpoints:

| Setting | Status | Purpose | Storage guidance |
| --- | --- | --- | --- |
| `googleVaultUrl` | **[Unverified]** | Google Apps Script Vault endpoint | Configure outside source control for each environment |
| `supabaseLedgerUrl` | **[Unverified]** | Supabase operational ledger endpoint | Configure outside source control for each environment |
| D1 bindings | **[TBD]** | No binding is currently declared or referenced | Do not assume a binding name or database |
| KV bindings | **[TBD]** | No binding is currently declared or referenced | Do not assume a namespace |
| R2 bindings | **[TBD]** | No binding is currently declared or referenced | Do not assume a bucket |
| Queue bindings | **[TBD]** | No binding is currently declared or referenced | Do not assume a queue |
| Service bindings | **[TBD]** | No binding is currently declared or referenced | Do not assume an existing Worker |

The form placeholders currently use:

- `https://script.google.com/macros/d/YOUR_DEPLOYMENT_ID/usercontent`
- `https://YOUR_SUPABASE_URL/rest/v1/requests`

Replace placeholders only in environment-specific configuration. Do not commit real deployment IDs, Supabase URLs, API keys, access tokens, or credentials.

If this repository is deployed through Cloudflare Workers, the target Worker should have an explicit `name` and only the bindings it actually uses. No D1, KV, R2, Queue, or service bindings are currently declared here.

## Integration Contract Caveat

Before promoting this implementation, reconcile the current payload contracts:

- `engine/route-intake.js` sends `client_name`, `client_email`, `client_dob`, `intake_answers`, and `attestations` at the top level.
- `workflows/apps-script-vault.gs` currently expects `payload.data` and `payload.vertical`.

Use one contract across the browser form, router, and Vault endpoint. This is a code-alignment issue, not a Cloudflare binding decision.

## Preparing a New Deployment

This is a future path only. It is not evidence that this repository should replace or modify an existing Worker.

1. Identify the intended Worker name and custom domain.
2. Reconcile the router and Vault payload contract.
3. Confirm provenance before adding or changing a Worker.
4. Add an environment-specific Wrangler configuration with an explicit `name`.
5. Declare only required bindings and route-specific variables.
6. Store secrets through the chosen deployment platform's secret mechanism.
7. Review CORS, authentication, and payload redaction requirements for the chosen endpoint.
8. Validate a non-production submission end to end.
9. Review the deployed configuration against the repository configuration before promotion.

Candidate deployment commands must remain **[TBD]** until a build and Wrangler entry point are present. Do not assume `npx wrangler deploy` is valid for the current repository merely because Cloudflare Workers are used elsewhere in the account.

## Supabase and Google Vault Checklist

Do not enable or change live Supabase, Google Vault, D1, R2, Queue, or service bindings solely to satisfy repository documentation.

Before using confidential intake data:

- Confirm the intended data controller and retention period.
- Restrict Google Vault and Supabase access to authorized identities.
- Confirm encryption, audit logging, and deletion procedures.
- Minimize ledger metadata sent to Supabase.
- Do not place names, DOBs, clinical answers, legal context, or financial context in public logs or Supabase request metadata.

## Verification

For a prospective deployment, confirm:

- Repository provenance is documented and the target Worker name is intentional.
- The deployed Worker name matches the Wrangler `name`.
- Only required domains and routes are active.
- No live binding is changed unless it is intentional and explicitly approved.
- Secrets are not present in repository files or build output.
- Confidential fields reach only the Vault integration.
- Operational metadata reaches only the ledger integration.
- The chosen environment accepts an end-to-end test submission.

## Open Questions

- **[Unverified]** Is `ppc-evisit-engine` the source of any existing live Worker?
- **[Unverified]** Should it become a standalone Worker, remain an integration source for another application, or serve as a template?
- **[TBD]** Which build, lint, test, and deployment commands should it use?
- **[TBD]** Which environment variables or bindings does a production deployment require?
- **[TBD]** Which Supabase project and Google Workspace Vault deployment are intended for each environment?
- **[TBD]** Which route and authentication model should protect confidential intake submissions?
