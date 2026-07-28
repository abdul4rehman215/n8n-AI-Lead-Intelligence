# Troubleshooting

## The workflow does not start when Active becomes TRUE

Expected in the current version. `Active` selects the campaign; the Master uses a Manual Trigger.

Open the Master and select **Execute Workflow**.

Do not replace the trigger with a repeating schedule that processes every active row without a claim/lock mechanism; that can rerun the same campaign repeatedly.

## No active campaign found

Check:

- `Active` is exactly `TRUE`, `Yes`, or `1`;
- the value is not a formula producing unexpected text;
- the Master reads the correct `Control` tab;
- there is exactly one active row.

## More than one active campaign found

Set every other Control row to `FALSE`. The Master stops intentionally to prevent ambiguous runs.

## Campaign configuration error

Verify:

- Campaign ID and Name;
- Countries or Regions / Cities;
- Industries;
- Services Offered;
- Strictness Mode;
- LinkedIn Mode;
- Review Threshold is not greater than Minimum Opportunity Score.

## Execute Sub-workflow node is unresolved

Public workflow IDs were removed.

Import Discovery and Research first, then select them manually in the two Master Execute Sub-workflow nodes.

## Google Sheets node cannot find a column

The node schema may be stale or the workbook headers may have changed.

1. Confirm the exact five tab names.
2. Confirm the header text matches the template.
3. Reselect the document and tab in the node.
4. Refresh the schema.
5. Confirm the matching column is `Duplicate Key` or `Run ID`.

Do not rename headers casually; 157 operational/output columns are mapped by name.

## Google Sheets writes duplicate rows

Check:

- normalized `Duplicate Key` is present;
- append-or-update is configured;
- matching column is `Duplicate Key`;
- existing rows have not had the key cleared manually;
- business domains are being normalized consistently.

## OpenAI returns a model/request error

Verify:

- the API project has access to the configured model;
- the discovery node uses `gpt-5-search-api`;
- the extraction node uses `gpt-4o-mini`;
- no unsupported `temperature` field was reintroduced;
- the endpoint remains compatible with the request body;
- billing and rate limits are available.

If provider contracts change, update one branch at a time and rerun the structured-output fixtures.

## OpenAI rate limit

The external nodes already retry three times with a five-second retry delay. The Master also spaces candidates.

Reduce:

- Maximum Candidates;
- Max Search Queries;
- Google Places Page Size;
- Candidate Pool Multiplier;
- parallel executions elsewhere in the n8n instance.

Increase the batch only after observing actual token and request limits.

## PageSpeed columns are blank

Possible causes:

- no usable website;
- PageSpeed API credential not selected;
- quota/rate limit;
- site blocked the analysis;
- provider error.

Inspect `Provider Diagnostics`. Empty PageSpeed values do not automatically mean the workflow failed.

## SSL Status is Missing for an HTTPS site

Inspect the Research node output:

- `homepage.fetch_usable`;
- `homepage.final_url`;
- PageSpeed final URL;
- HTTP status.

The hardened parser derives SSL status from the successful URL. If the site is rendered behind a provider-specific redirect that n8n does not expose, capture the HTTP Request full response and add a fixture before changing the rule.

## Phone contains only an area code or fragment

The hardened parser should reject it.

Check whether the saved row came from an older workflow execution. Re-run after importing the current Research workflow. Valid phones require 7–15 digits, with stricter US/Canada rules.

## A valid-looking email routes to review

Possible reasons:

- email is not cited by a public source;
- Hunter result is not acceptable for the current strictness;
- official site displays a different address;
- generic email is disallowed;
- decision-maker identity is missing;
- source conflict exists.

Deliverability is not the same as identity ownership.

## Opportunity score is high but the lead is not qualified

Expected when a hard gate fails.

Review:

- `Strong Opportunity Gate`;
- `Company Size Fit`;
- `Source Conflicts`;
- required decision-maker/email/phone fields;
- industry and geography;
- `Verification Status`;
- `Rejection / Review Reason`.

## Many Research Queue fields are empty

Most are conditional:

- PageSpeed fields require a successful analysis.
- LinkedIn fields require an enabled adapter.
- decision-maker fields require public identity evidence.
- contact-source URLs appear only when a contact is accepted.
- provider diagnostics appear only on provider failure.

Conditional emptiness is preferable to guessed data.

## No candidates qualify

Do not immediately lower the threshold.

Audit whether:

- the target market genuinely contains the desired company size;
- candidate ranking favors the intended businesses;
- service opportunities are strong enough;
- decision-maker and email requirements are realistic for the market;
- public sources are sufficient;
- the campaign service list matches the observed problems.

Use `Discovery-only` or review routing for calibration.

## LinkedIn branch never runs

Confirm:

- LinkedIn Mode is not `Off`;
- `LINKEDIN_ENRICHMENT_URL` is available to n8n;
- the HTTP Request node can reach it;
- the response contains permitted source/profile URLs;
- credentials required by the adapter are configured.

## One provider failure stops the full workflow

Check whether retry and error-routing settings were changed. The hardened provider nodes should retry and continue through their regular output after final failure.

Core Master validation errors should still stop intentionally.

