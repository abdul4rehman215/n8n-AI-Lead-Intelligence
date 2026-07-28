# Setup guide

## Prerequisites

- An n8n instance that supports the exported node versions.
- A Google account that can create and edit Google Sheets.
- Google Places API access.
- Google PageSpeed Insights API access.
- Hunter API access.
- OpenAI API access to the configured models.
- Optional: an approved LinkedIn enrichment endpoint.

Official references:

- [Import and export n8n workflows](https://docs.n8n.io/workflows/export-import/)
- [Execute Sub-workflow node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow/)
- [Google Sheets node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/)
- [Create and edit n8n credentials](https://docs.n8n.io/credentials/add-edit-credentials/)
- [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [OpenAI web search](https://developers.openai.com/api/docs/guides/tools-web-search)

## 1. Create the operational Google Sheet

1. Upload `templates/AI_Lead_Intelligence_Template.xlsx` to Google Drive.
2. Open it with Google Sheets.
3. Save it as a native Google Sheet.
4. Keep the tab names and header spelling unchanged:
   - `Control`
   - `Qualified Leads`
   - `Research Queue`
   - `Run Log`
   - `Lists`
5. Keep the example row inactive while configuring the system.

Do not delete output columns because the Master’s Google Sheets schemas expect exact headers.

## 2. Import workflows

Import in this order:

1. `workflows/02-candidate-discovery.json`
2. `workflows/03-research-and-qualification.json`
3. `workflows/01-master-orchestrator.json`

All three templates import inactive.

## 3. Create credentials

Create credentials in n8n’s credential manager.

| Credential | Used by |
|---|---|
| Google Sheets OAuth2 | Every Google Sheets node in the Master |
| Google Places header auth | `Google Places Text Search` |
| Google PageSpeed query auth | `Run Mobile PageSpeed` |
| Hunter header auth | `Hunter Domain Search`, `Hunter Email Verifier` |
| OpenAI API | `OpenAI Web Discovery`, `OpenAI Evidence Extraction` |

The exact header/query names depend on how the credentials are configured in your n8n instance. Keep provider secrets out of workflow JSON.

## 4. Bind the Google Sheet

Open each Master Google Sheets node and select the same document.

| Node | Tab | Operation |
|---|---|---|
| `Read Active Campaign` | `Control` | Read rows |
| `Lookup Research Registry` | `Research Queue` | Lookup by `Duplicate Key` |
| `Upsert Research Queue` | `Research Queue` | Append or update |
| `Read Existing Qualified Lead` | `Qualified Leads` | Lookup by `Duplicate Key` |
| `Upsert Qualified Lead` | `Qualified Leads` | Append or update |
| `Upsert Run Log` | `Run Log` | Append or update by `Run ID` |

If n8n refreshes the column schema after document selection, verify that the matching columns remain:

- `Duplicate Key` for Research Queue and Qualified Leads;
- `Run ID` for Run Log.

## 5. Bind sub-workflows

In the Master:

1. Open `Execute Discovery Workflow`.
2. Select `AI Lead Intelligence - 02 Candidate Discovery`.
3. Keep `Wait for Sub-Workflow Completion` enabled.
4. Open `Execute Research Workflow`.
5. Select `AI Lead Intelligence - 03 Research & Qualification`.
6. Keep `Wait for Sub-Workflow Completion` enabled.

The public JSON intentionally leaves these identifiers unresolved.

## 6. Configure the optional LinkedIn adapter

Skip this section when `LinkedIn Mode = Off`.

Set `LINKEDIN_ENRICHMENT_URL` in the n8n runtime environment to an endpoint you are authorized to use. The workflow sends business identity, location, domain, lookup mode, and target-role hints.

The adapter should return public company/person evidence with source or profile URLs. It must not rely on embedded session cookies, login bypasses, or private data.

If your n8n deployment blocks `$env` in expressions, replace the expression with an instance variable or credential-backed value.

## 7. Configure the first campaign

Use one city and one industry.

Recommended first-run values:

| Field | Value |
|---|---|
| Active | `FALSE` while editing |
| Strictness Mode | `Balanced` |
| Minimum Opportunity Score | `70` |
| Review Threshold | `55` |
| Maximum Candidates | `1` |
| Maximum Qualified Leads | `1` |
| Candidate Pool Multiplier | `3` |
| Request Delay Seconds | `3` |
| Require Strong Opportunity | `TRUE` |
| LinkedIn Mode | `Off` unless configured |

Fill the required fields, verify the row, ensure all other campaigns are inactive, and set `Active = TRUE` last.

## 8. Execute

1. Open the Master.
2. Select **Execute Workflow**.
3. Confirm Discovery returns at least one ranked candidate or a clear diagnostic.
4. Inspect each Research execution.
5. Verify saved source URLs against the public pages.
6. Confirm the final Run Log row matches the execution.

Publishing the workflows is not sufficient to create automatic sheet-driven runs. The current Master starts through its Manual Trigger.

## 9. Roll out gradually

1. Pass a one-candidate source audit.
2. Increase to five candidates.
3. Audit every field and score.
4. Increase to ten candidates only after the five-candidate audit passes.
5. Do not lower the qualification threshold merely to force rows into `Qualified Leads`.

## Import checklist

- [ ] Workbook is a native Google Sheet.
- [ ] Five tab names are unchanged.
- [ ] All six Google Sheets nodes point to the same document and correct tabs.
- [ ] Discovery and Research sub-workflows are selected in the Master.
- [ ] Provider credentials are selected on every relevant HTTP Request node.
- [ ] Exactly one Control row is active.
- [ ] First run uses one candidate.
- [ ] No API key appears in Code or Sticky Note nodes.

