# AI Lead Intelligence System

Three n8n workflows that find businesses matching a campaign, check the public evidence about each one, and sort them into `Qualified`, `Needs Review` or `Rejected`. In a controlled test it researched five businesses and sent all five to a person, because the decision-maker or company-size evidence was incomplete.

[![n8n](https://img.shields.io/badge/automation-n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![JavaScript](https://img.shields.io/badge/logic-JavaScript-F7DF1E?logo=javascript&logoColor=111827)](https://developer.mozilla.org/docs/Web/JavaScript)
[![OpenAI](https://img.shields.io/badge/AI-OpenAI-412991?logo=openai&logoColor=white)](https://developers.openai.com/)
[![Google Sheets](https://img.shields.io/badge/operations-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)](https://www.google.com/sheets/about/)
[![Status](https://img.shields.io/badge/status-controlled%20production%20testing-F59E0B)](#project-status)
[![License: MIT](https://img.shields.io/badge/license-MIT-2563EB.svg)](LICENSE)

```mermaid
flowchart TD
    A["Google Sheets Control"] --> B["Master Orchestrator"]
    B --> C["Candidate Discovery"]
    C --> D["Oversampled candidate pool"]
    D --> E["Deduplicate and rank"]
    E --> F["Research & Qualification"]
    F --> G{"Deterministic decision"}
    G -->|Pass all gates| H["Qualified Leads"]
    G -->|Incomplete or conflicting| I["Needs Review"]
    G -->|Fails target or opportunity| J["Rejected"]
    B --> K["Run Log"]
    F --> L["Research Queue"]
```

**The system ends at research and qualification. It does not send outreach, message prospects, or book meetings.**

## Open these first

| Page | Why |
|---|---|
| [Sample results](examples/sample-results-anonymized.csv) | One qualified, one for review and one rejected, each with its reason (fictional businesses) |
| [Qualification and scoring](docs/qualification-and-scoring.md) | The exact rules, and why a score of 87 can still fail |
| [Testing and validation](docs/testing-and-validation.md) | The controlled run, and the defects I turned into regression tests |

## The problem it solves

Lead lists tend to fail when someone tries to use them. Sources disagree about who runs the business, a guessed email passes for a verified one, and an AI summary ends up making the decision.

For a business that sells services such as local SEO or website redesign, this would replace the first round of manual research. You describe the market, the services you offer and what counts as a fit in one spreadsheet row. You get back a ranked, de-duplicated set of businesses with contacts, website issues, source links and the reason for each decision. A person still checks every candidate before anyone is contacted.

## How it works

1. You fill in a campaign row in Google Sheets and run the Master workflow by hand.
2. Discovery searches Google Places and OpenAI web search, merges duplicates and ranks what it found.
3. Research checks the best candidates one at a time: website, PageSpeed, contact details and Hunter email verification.
4. OpenAI structures the collected evidence. It does not decide who qualifies.
5. JavaScript rules check the sources, calculate the score and apply the hard gates.
6. Every result goes to `Research Queue`, passing leads go to `Qualified Leads`, and the totals go to `Run Log`.

| Component | Responsibility | Size |
|---|---|---:|
| Master Orchestrator | Campaign validation, sub-workflow execution, sequential processing, caps, persistence, and run accounting | 29 nodes |
| Candidate Discovery | Google Places and OpenAI discovery, cross-source merge, target-fit ranking, and final candidate cap | 13 nodes |
| Research & Qualification | Website/contact research, evidence extraction, scoring, hard gates, and output shaping | 40 nodes |
| Google Sheets | Campaign control, evidence registry, qualified output, run log, and controlled lists | 5 tabs |

## How a lead qualifies

| Component | Maximum | What contributes |
|---|---:|---|
| Problem evidence | 30 | Weighted strong, moderate, and weak opportunity signals |
| Contact quality | 30 | Decision-maker, email quality, phone, and sourced contact combination |
| Service fit | 20 | A defensible issue mapped to an allowed campaign service |
| Market fit | 10 | Geography and normalized industry match |
| Evidence | 10 | Distinct source coverage minus conflict penalties |
| **Total** | **100** | Used together with hard gates |

A high score is necessary but not sufficient. Auto-qualification also requires:

- operating business evidence;
- target industry and geography;
- at least one defensible issue mapped to an offered service;
- a strong signal or two independent moderate signals when enabled;
- acceptable company-size evidence when a target is configured;
- required decision-maker, email, and/or phone evidence;
- no unresolved source conflict;
- the configured minimum score.

Missing JSON-LD, robots.txt, sitemap.xml, or one optional metadata field is weak evidence by itself and cannot satisfy the strong-opportunity gate.

## Project status

**Status: controlled production testing.**

| Controlled five-candidate test | Result |
|---|---:|
| Raw candidates discovered | 22 |
| Duplicates merged | 6 |
| Highest-ranked candidates researched | 5 |
| Technical errors | 0 |
| Automatically qualified | 0 |
| Routed to human review | 5 |

This is a validation snapshot, not a benchmark or guarantee of future lead quality.

The production-hardening regression suite passed **234 checks**, covering the workflow graph, parsing, ranking, scoring gates and the workbook. An earlier single-candidate test exposed two defects: an incorrect HTTPS status after redirects and a partial `(917)` phone match. Both were corrected and added to the regression tests.

## Quick start

1. Upload [AI_Lead_Intelligence_Template.xlsx](templates/AI_Lead_Intelligence_Template.xlsx) to Google Drive and open it as a native Google Sheet. Keep the tab names `Control`, `Qualified Leads`, `Research Queue`, `Run Log` and `Lists` unchanged.
2. Import the workflows in this order:
   1. `workflows/02-candidate-discovery.json`
   2. `workflows/03-research-and-qualification.json`
   3. `workflows/01-master-orchestrator.json`
3. Create credentials in n8n for Google Sheets OAuth2, Google Places, PageSpeed, Hunter and OpenAI. Do not paste API keys into Code, Set, or Sticky Note nodes.
4. Point every Master Google Sheets node to your workbook, then select the imported workflows in `Execute Discovery Workflow` and `Execute Research Workflow`.
5. Configure one city and one industry with `Maximum Candidates = 1`. Set `Active = TRUE` last, and on one row only.
6. Execute the Master manually, then audit every saved source, contact, and score.
7. Increase to 5, then 10 only after the prior stage passes.

`Active = TRUE` selects the campaign. It does not start a run. Full instructions are in the [setup guide](docs/setup-guide.md), and [sample-campaign.tsv](examples/sample-campaign.tsv) can be pasted straight into the sheet.

## Known limitations

- The current Master requires manual execution.
- Public sources can be stale, incomplete, blocked, or contradictory.
- Static HTTP parsing cannot fully inspect every JavaScript-rendered website.
- Company-size evidence is often unavailable.
- Hunter verification indicates deliverability status, not guaranteed current identity ownership.
- Provider pricing and rate limits bound throughput.
- Optional LinkedIn enrichment requires an approved external adapter.
- Human review remains necessary before outreach.
- The workflow has not been benchmarked as a universal lead-quality system.

## Responsible use

Use only public business information for a legitimate, documented purpose. Respect applicable privacy, marketing, anti-spam, platform, and data-retention requirements. Verify every candidate before contacting them and honor suppression or opt-out status.

## Documentation

| Guide | Purpose |
|---|---|
| [System overview](docs/system-overview.md) | Full feature list, 14-step flow, evidence tiers, and technology stack |
| [Architecture](docs/architecture.md) | System topology, workflow stages, and data movement |
| [Setup](docs/setup-guide.md) | Import order, credentials, resource binding, and first run |
| [Configuration reference](docs/configuration-reference.md) | Control fields, defaults, bounds, and strictness modes |
| [Qualification and scoring](docs/qualification-and-scoring.md) | Score components, evidence strength, and hard gates |
| [Spreadsheet data dictionary](docs/spreadsheet-data-dictionary.md) | All 176 workbook fields across five tabs |
| [API and model contracts](docs/api-and-model-contracts.md) | Provider roles, request contracts, and failure handling |
| [Testing and validation](docs/testing-and-validation.md) | Regression coverage and controlled rollout plan |
| [Troubleshooting](docs/troubleshooting.md) | Common import, API, parsing, and data-quality failures |
| [Security and privacy](docs/security-and-privacy.md) | Secret handling, publication safety, and responsible use |
| [Limitations and roadmap](docs/limitations-and-roadmap.md) | Boundaries, trade-offs, and next engineering phases |

## License

MIT, see [LICENSE](LICENSE).

I'm Abdul Rehman. You can reach me on [LinkedIn](https://linkedin.com/in/abdul4rehman215), and my other work is on [GitHub](https://github.com/abdul4rehman215).
