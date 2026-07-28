# Campaign configuration reference

## Required configuration

The Master stops before discovery unless all of the following are present:

- `Campaign ID`
- `Campaign Name`
- at least one of `Countries` or `Regions / Cities`
- `Industries`
- `Services Offered`
- accepted `Strictness Mode`
- accepted `LinkedIn Mode`
- `Review Threshold <= Minimum Opportunity Score`

Exactly one Control row must be active.

## Control fields

| Field | Default / bound | Guidance |
|---|---|---|
| Campaign ID | Required | Stable identifier; do not reuse for unrelated campaign definitions |
| Active | `FALSE` | Set to `TRUE` last; exactly one active row |
| Campaign Name | Required | Human-readable campaign label |
| Countries | Required if no region | Semicolon, comma, or newline-separated |
| Country Codes (ISO-2) | Optional | Uppercase ISO-2 codes improve location context |
| Regions / Cities | Required if no country | Semicolon, comma, or newline-separated |
| Industries | Required | Multiple target industries are allowed |
| Excluded Industries | Empty | Explicit negative filters |
| Company Size | Empty | If configured but unverified, the candidate routes to review |
| Services Offered | Required | Only these services may be recommended |
| Strictness Mode | `Balanced` | `Balanced`, `Strict`, or `Discovery-only` |
| Require Decision Maker | `TRUE` | Missing evidence routes to review |
| Require Email | `TRUE` | Acceptability depends on strictness and verification |
| Require Phone | `FALSE` | Valid public phone and source URL required when enabled |
| Allow Generic Email | `TRUE` | When false, generic inboxes fail the email-type gate |
| Include Businesses Without Websites | `TRUE` | Enables no-website candidates when other identity evidence exists |
| Minimum Opportunity Score | `70`, 0–100 | Auto-qualification threshold |
| Review Threshold | `55`, 0–100 | Must not exceed the minimum score |
| Maximum Candidates | `10`, 1–100 | Number researched after ranking |
| Maximum Qualified Leads | `5`, 1–100 | Per-run publishing cap |
| Recheck After Days | `30`, 0–3650 | Delay before re-researching completed records |
| Search Sources | Empty | Recommended: `Google Places; OpenAI Search; Hunter` |
| Language | `en-US` | Locale hint |
| Google Places Page Size | `20`, 1–20 | Results requested per Places query |
| Max Search Queries | `8`, 1–100 | Bounds industry × geography expansion |
| LinkedIn Mode | `Off` | `Off`, `Approved API`, or `Approved Scraper API` |
| LinkedIn Lookup Type | `Company + People` | `Company + People`, `People Only`, or `Company Only` |
| Homepage Page Limit | `4`, 1–12 | Maximum selected website pages |
| Request Delay Seconds | `3`, 0–30 | Spacing between candidate research executions |
| Email Status Default | `Not Started` | Operational value copied to new qualified leads |
| Meeting Status Default | `No Meeting` | Operational value copied to new qualified leads |
| Notes | Empty | Campaign context; not a substitute for structured fields |
| Candidate Pool Multiplier | `3`, 2–5 | Oversampling factor before candidate cap |
| Require Strong Opportunity | `TRUE` | Requires one strong or two moderate signals |

## Strictness modes

### Balanced

- Applies the configured contact toggles.
- Accepts a `Valid` or `Accept All` email.
- Can accept an `Unknown` email only when the address is from the official website and has a source URL.
- Does not require phone unless configured.
- Still requires every non-contact hard gate.

### Strict

Strict mode additionally requires:

- decision-maker evidence;
- a Hunter `Valid` email;
- a public sourced phone.

Setting a toggle to `FALSE` does not weaken these additional Strict-mode requirements.

### Discovery-only

- Never auto-publishes to `Qualified Leads`.
- Routes research output to `Needs Review`.
- Useful for calibration and source-quality studies.

## Candidate pool behavior

Examples:

| Maximum Candidates | Multiplier | Candidate pool |
|---:|---:|---:|
| 1 | 3 | 3 |
| 5 | 3 | 15 |
| 10 | 3 | 30 |
| 25 | 5 | 100, capped |

The pool controls how many candidates can be compared before research. It does not guarantee that every provider returns the requested number.

## Multi-value syntax

These fields accept semicolon, comma, or newline separators:

- Countries
- Country Codes
- Regions / Cities
- Industries
- Excluded Industries
- Services Offered
- Search Sources

Use semicolons when a value itself may contain commas.

