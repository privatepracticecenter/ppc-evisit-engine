# Deployment and Configuration

## Current Status

`ppc-evisit-engine` is a source candidate for the e-visit/intake experience. It does not currently contain a Cloudflare Wrangler configuration and is not verified as the deployed source of an existing prescriber Worker.

Keep existing Workers unchanged until a deployment target and source-to-Worker mapping are explicitly chosen.

## Configuration Boundaries

The repository contains two external integration endpoints:

| Setting | Purpose | Storage guidance |
| --- | --- | --- |
| `googleVaultUrl` | Google Apps Script Vault endpoint | Configure outside source control for each environment |
| `supabaseLedgerUrl` | Supabase operational ledger endpoint | Configure outside source control for each environment |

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

1. Identify the intended Worker name and custom domain.
2. Reconcile the router and Vault payload contract.
3. Add an environment-specific Wrangler configuration with an explicit `name`.
4. Declare only required bindings and route-specific variables.
5. Store secrets through the chosen deployment platform's secret mechanism.
6. Review CORS, authentication, and payload redaction requirements for the chosen endpoint.
7. Validate a non-production submission end to end.
8. Review the deployed configuration against the repository configuration before promotion.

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

- The deployed Worker name matches the Wrangler `name`.
- Only required domains and routes are active.
- Secrets are not present in repository files or build output.
- Confidential fields reach only the Vault integration.
- Operational metadata reaches only the ledger integration.
- The chosen environment accepts an end-to-end test submission.
