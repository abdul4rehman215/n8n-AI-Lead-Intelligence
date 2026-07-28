# Spreadsheet data dictionary

The workbook contains 176 columns across five tabs. Header spelling is part of the workflow contract.

## Control — 34 fields

Operator-maintained campaign configuration. Keep rows inactive while editing.

| Field | Type | Description |
|---|---|---|
| Campaign ID | Text | Stable campaign identifier carried into every result and run |
| Active | Boolean | Selects the single campaign read by the Master |
| Campaign Name | Text | Human-readable campaign label |
| Countries | List | Target country names |
| Country Codes (ISO-2) | List | Uppercase country codes used for search context |
| Regions / Cities | List | Target cities, states, or regions |
| Industries | List | Target business categories |
| Excluded Industries | List | Business categories that must not be selected |
| Company Size | Text | Target size description such as `Independent / SMB` |
| Services Offered | List | Only services the workflow may recommend |
| Strictness Mode | Enum | `Balanced`, `Strict`, or `Discovery-only` |
| Require Decision Maker | Boolean | Whether sourced decision-maker evidence is a qualification gate |
| Require Email | Boolean | Whether acceptable public email evidence is required |
| Require Phone | Boolean | Whether a valid sourced public phone is required |
| Allow Generic Email | Boolean | Whether addresses such as `info@` can pass |
| Include Businesses Without Websites | Boolean | Allows candidates whose opportunity is no official website |
| Minimum Opportunity Score | Number | Minimum 0–100 score for auto-qualification |
| Review Threshold | Number | Minimum score used for review-band routing |
| Maximum Candidates | Integer | Highest-ranked candidates researched in one run |
| Maximum Qualified Leads | Integer | Maximum passing candidates published in one run |
| Recheck After Days | Integer | Wait before re-researching a completed duplicate key |
| Search Sources | List | Enabled discovery/enrichment providers |
| Language | Text | Locale/language hint such as `en-IN` |
| Google Places Page Size | Integer | Requested results per Places search, maximum 20 |
| Max Search Queries | Integer | Bounds the query matrix |
| LinkedIn Mode | Enum | `Off`, `Approved API`, or `Approved Scraper API` |
| LinkedIn Lookup Type | Enum | Company and/or person lookup selection |
| Homepage Page Limit | Integer | Maximum selected official-site pages |
| Request Delay Seconds | Number | Delay between candidate research executions |
| Email Status Default | Enum | Initial operational email status for new qualified rows |
| Meeting Status Default | Enum | Initial operational meeting status for new qualified rows |
| Notes | Text | Operator context for the campaign |
| Candidate Pool Multiplier | Number | Oversampling factor from 2 to 5 |
| Require Strong Opportunity | Boolean | Requires one strong or two moderate signals |

## Research Queue — 64 fields

One auditable row per researched `Duplicate Key`.

### Identity and discovery

| Field | Type | Description |
|---|---|---|
| Candidate ID | Text | Candidate identifier scoped to its discovery run |
| Research Status | Enum | `Qualified`, `Needs Review`, `Rejected`, or another controlled state |
| Rejection / Review Reason | Text | Human-readable failed gates or review requirements |
| Business Name | Text | Normalized public business name |
| Domain | Text | Normalized website domain |
| Website | URL | Successful final site URL when available |
| Location | Text | Public address or location |
| Country | Text | Normalized country |
| Industry | Text | Provider/business category |
| Google Place ID | Text | Stable Google Places identity when available |
| Duplicate Key | Text | Upsert and registry key derived from strongest identity signal |
| Discovery Source | Text | Provider or merged source used to find the candidate |

### Website and performance evidence

| Field | Type | Description |
|---|---|---|
| HTTP Status | Integer/Text | Homepage response status |
| SSL Status | Enum | `Present`, `Missing`, or `Unknown` from the successful URL |
| Robots Status | Enum | robots.txt presence result |
| Sitemap Status | Enum | sitemap.xml presence result |
| Title Status | Enum | Homepage title detection |
| Meta Description Status | Enum | Homepage meta-description detection |
| H1 Status | Enum | Homepage H1 detection |
| Schema Status | Enum | Homepage JSON-LD detection |
| Mobile Performance Score | Number | Mobile PageSpeed performance score |
| SEO Audit Score | Number | Lighthouse SEO score |
| Accessibility Score | Number | Lighthouse accessibility score |
| LCP (ms) | Number | Largest Contentful Paint in milliseconds |
| INP (ms) | Number | Interaction to Next Paint in milliseconds |
| CLS | Number | Cumulative Layout Shift |
| Broken-Link Sample Count | Integer | Confirmed sampled internal-page errors |

### People and contacts

| Field | Type | Description |
|---|---|---|
| Decision Maker Name | Text | Selected sourced decision-maker |
| Decision Maker Role | Text | Public role/title |
| Email | Text | Selected public email |
| Email Type | Enum | `Direct`, `Generic`, or `Unknown` |
| Email Verification | Enum | Hunter/verification result |
| Phone | Text | Valid normalized public phone |
| Social Profile | URL | First accepted public social profile |
| LinkedIn URL | URL | Accepted person or company LinkedIn URL |

### Opportunity and scoring

| Field | Type | Description |
|---|---|---|
| Primary Service | Text | Highest-priority offered service mapped to evidence |
| Secondary Services | List | Additional offered services mapped to evidence |
| Opportunity Score | Number | Total score from 0 to 100 |
| Problem Evidence Score | Number | Problem-evidence component, maximum 30 |
| Contact Quality Score | Number | Contact-quality component, maximum 30 |
| Service Fit Score | Number | Service-fit component, maximum 20 |
| Market Fit Score | Number | Industry/geography component, maximum 10 |
| Evidence Score | Number | Source-coverage/conflict component, maximum 10 |
| Verification Status | Enum | `Verified`, `Partially Verified`, `Conflict`, or `Unverified` |
| Evidence Confidence | Number | Composite confidence percentage |

### Sources and provenance

| Field | Type | Description |
|---|---|---|
| Business Source URL | URL | Source supporting business identity |
| Decision-Maker Source URL | URL | Source supporting name and role |
| Email Source URL | URL | Public page supporting the selected email |
| Phone Source URL | URL | Public page supporting the selected phone |
| Issue Evidence URLs | List of URLs | Sources supporting accepted opportunity issues |
| Run ID | Text | Execution identifier |
| Campaign ID | Text | Originating campaign identifier |
| First Seen At | Date-time | Initial research-registry timestamp |
| Last Verified At | Date-time | Most recent research timestamp |
| Retry Count | Integer | Critical research retry count |
| Error Message | Text | Critical evidence failures affecting safe qualification |
| Raw Evidence Summary | Text | Concise accepted issue summary with strength labels |

### Ranking and quality diagnostics

| Field | Type | Description |
|---|---|---|
| Pre-Research Score | Number | Discovery-stage target-fit score |
| Candidate Rank | Integer | Rank after cross-source merge |
| Opportunity Strength | Enum | `Strong`, `Moderate`, `Weak`, or `None` |
| Strong Opportunity Gate | Enum | `Pass`, `Fail`, or `Not Required` |
| Company Size Fit | Enum | `Target`, `Not Target`, `Unknown`, or `Not Configured` |
| Source Conflicts | Text | Explicit disagreements requiring review |
| Provider Diagnostics | Text | Optional/recoverable provider errors |

## Qualified Leads — 44 fields

High-confidence records plus downstream operational state. The system writes rows only after all qualification gates pass and the per-run cap allows publication.

| Field | Type | Description |
|---|---|---|
| Date | Date-time | Original fixed date added to the qualified record |
| Business Name | Text | Qualified business |
| Boss Name | Text | Selected decision-maker name |
| Decision Maker Role | Text | Selected public role |
| Email | Text | Selected public email |
| Phone | Text | Selected public phone |
| Website | URL | Official website |
| Location | Text | Business location |
| Core Issue | Text | Primary evidence-backed problem |
| Service Pitched | Text | Service matched to the primary problem |
| Email Status | Enum | Manual/downstream email state |
| Meeting Status | Enum | Manual/downstream meeting state |
| Remarks | Text | Research or operator notes |
| Country | Text | Business country |
| Industry | Text | Business industry |
| Email Type | Enum | Direct, generic, or unknown |
| Email Verification | Enum | Verification result |
| Social Profile | URL | Accepted social profile |
| LinkedIn URL | URL | Accepted person/company LinkedIn URL |
| Primary Recommended Service | Text | Primary allowed service |
| Secondary Services | List | Additional evidence-backed services |
| Opportunity Score | Number | Total score |
| Problem Evidence Score | Number | Problem-evidence component |
| Contact Quality Score | Number | Contact-quality component |
| Service Fit Score | Number | Service-fit component |
| Market Fit Score | Number | Market-fit component |
| Evidence Score | Number | Evidence component |
| Verification Status | Enum | Overall evidence verification state |
| Review Status | Enum | Manual review workflow state |
| Evidence Confidence | Number | Composite confidence percentage |
| Business Source URL | URL | Business identity evidence |
| Decision-Maker Source URL | URL | Name/role evidence |
| Email Source URL | URL | Email evidence |
| Phone Source URL | URL | Phone evidence |
| Issue Evidence URLs | List of URLs | Opportunity evidence |
| Discovery Source | Text | Discovery provider(s) |
| Run ID | Text | Publishing run |
| Campaign ID | Text | Originating campaign |
| Duplicate Key | Text | Upsert key |
| Last Verified At | Date-time | Most recent research time |
| Last Contacted At | Date-time | Manual/downstream outreach timestamp |
| Meeting Date | Date-time | Manual/downstream meeting date |
| Outreach Owner | Text | Responsible operator |
| Suppression Status | Enum | Allowed/suppressed downstream state |

## Run Log — 15 fields

One aggregate row per Master execution.

| Field | Type | Description |
|---|---|---|
| Run ID | Text | Unique execution identifier |
| Campaign ID | Text | Campaign executed |
| Campaign Name | Text | Human-readable campaign |
| Started At | Date-time | Master start timestamp |
| Completed At | Date-time | Completion timestamp |
| Candidates Found | Integer | Unique candidates returned to the Master |
| Duplicates Removed | Integer | Cross-source duplicates consolidated |
| Candidates Skipped | Integer | Registry/cap-skipped candidates |
| Candidates Researched | Integer | Research sub-workflows executed |
| Qualified | Integer | Passing outcomes/published count according to run logic |
| Needs Review | Integer | Review outcomes |
| Rejected | Integer | Rejected outcomes |
| Technical Errors | Integer | Critical/provider error count recorded by the Master |
| Execution Status | Enum | Completed, completed with errors, or failed |
| Notes | Text | Aggregate run message |

## Lists — 19 controlled-value columns

The `Lists` tab supports data validation and controlled terminology.

| Column | Purpose |
|---|---|
| Boolean | TRUE/FALSE values |
| Strictness | Accepted strictness modes |
| LinkedIn Mode | Accepted enrichment modes |
| LinkedIn Lookup | Accepted company/person lookup types |
| Email Status | Downstream email states |
| Meeting Status | Downstream meeting states |
| Email Type | Direct/generic/unknown |
| Email Verification | Verifier outcomes |
| Verification Status | Overall evidence states |
| Review Status | Manual review states |
| Research Status | Qualification/research routes |
| Presence Status | Present/missing/unknown |
| Discovery Source | Google Places, OpenAI Search, and other source labels |
| Suppression Status | Allowed/suppressed |
| Execution Status | Run completion states |
| Search Source Set | Supported provider combinations |
| Opportunity Strength | Strong/moderate/weak/none |
| Strong Opportunity Gate | Pass/fail/not required |
| Company Size Fit | Target/not target/unknown/not configured |

## Empty-field interpretation

An empty field is not automatically an error. Examples:

- PageSpeed fields remain empty when no usable website measurement exists.
- LinkedIn fields remain empty when the adapter is off.
- decision-maker fields remain empty when no defensible public identity exists.
- source-conflict and provider-diagnostic fields remain empty when no issue occurred.
- Qualified Leads remains empty when no candidate passes every hard gate.

The workflow prefers explicit emptiness over guessed values.

