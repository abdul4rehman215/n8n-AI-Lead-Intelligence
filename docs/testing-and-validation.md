# Testing and validation

## Validation strategy

The system is tested at four layers:

1. **Workflow graph:** valid JSON, unique node names, valid connection targets.
2. **Embedded logic:** every JavaScript Code node parses.
3. **Behavioral fixtures:** parsers, ranking, scoring, and gates run against mocked node inputs.
4. **Workbook contract:** sheet order, exact headers, clean output rows, formula scan, and visual rendering.

## Production-hardening regression suite

The private v2 build passed 234 checks. Coverage included:

| Area | Representative checks |
|---|---|
| Graph integrity | 82 nodes across three workflows, valid connections |
| JavaScript | Every embedded Code node parses |
| Provider resilience | Retries enabled, 5-second retry delay, error routing |
| Workbook schema | 34 Control, 64 Research Queue, 44 Qualified Leads, 15 Run Log fields |
| Homepage parsing | Final HTTPS preservation, reversed meta attributes |
| Phone parsing | Complete US number, international number, partial-fragment rejection |
| Discovery quality | OpenAI/Places merge, better-fit candidate ranked before cap |
| Prompt contract | Discovery web search, extraction without web search, strict schemas |
| Qualification | Industry equivalence, strong-opportunity gate, source-conflict routing |
| Workbook quality | Five-tab order, expected fields, no visible formula errors |

The public package receives a second validation pass after identifiers and data are sanitized.

## Controlled test snapshot

One five-candidate calibration run produced:

| Metric | Result |
|---|---:|
| Raw candidates discovered | 22 |
| Duplicates merged | 6 |
| Highest-ranked candidates researched | 5 |
| Technical errors | 0 |
| Automatically qualified | 0 |
| Routed to human review | 5 |

Interpretation: the full pipeline completed and withheld automatic qualification when decision-maker or company-size evidence was incomplete. This is a precision-oriented result, not a performance benchmark.

## Engineering defects converted into tests

### HTTPS redirect handling

An early test used an `http://` discovery URL that redirected to a successful HTTPS page. The original parser relied on the initial URL or a missing redirect header and incorrectly saved `SSL Status = Missing`.

The fix records the successful final/requested URL and derives SSL status from that URL.

Regression:

```text
Input discovery URL: http://example
Successful fetch URL: https://example
Expected SSL Status: Present
```

### Partial phone extraction

An early parser stopped at whitespace and extracted only an area-code fragment.

The fix:

- reads complete `tel:` links;
- reads JSON-LD telephone values;
- validates visible number candidates;
- rejects partial fragments;
- applies 7–15 digit international bounds and North American rules.

### Source-order candidate cap

The earlier design applied `Maximum Candidates` before comparing Google Places and OpenAI results.

The fix oversamples, merges, scores, ranks, and only then applies the cap.

### Weak opportunity inflation

Missing JSON-LD previously contributed to a score without distinguishing business significance.

The fix classifies weak, moderate, and strong evidence and adds a strong-opportunity hard gate.

## Acceptance tests

### Import

- [ ] All three workflows import without unknown-node warnings.
- [ ] All credentials are intentionally unresolved.
- [ ] Every Master Google Sheets node binds to the correct document and tab.
- [ ] Both Execute Sub-workflow nodes bind to the imported workflows.

### Campaign validation

- [ ] Zero active campaigns stops with a clear error.
- [ ] Two active campaigns stop with a clear error.
- [ ] Missing required fields stop before API calls.
- [ ] Review threshold above qualification threshold stops.
- [ ] Invalid strictness or LinkedIn mode stops.

### Discovery

- [ ] Google Places can run without OpenAI Search.
- [ ] OpenAI Search can run without Google Places.
- [ ] Same Place ID/domain/phone appears once.
- [ ] Better-fit candidate ranks above source-order candidate.
- [ ] Candidate cap is applied after ranking.
- [ ] No-candidate run still writes a Run Log row.

### Research

- [ ] Final HTTPS URL is saved after redirect.
- [ ] A complete international phone is retained.
- [ ] A partial phone is rejected.
- [ ] Failed optional PageSpeed/Hunter data appears in Provider Diagnostics.
- [ ] Official-site and third-party contact disagreement becomes Source Conflicts.
- [ ] Model claim with an unknown URL is discarded.

### Qualification

- [ ] Missing JSON-LD alone fails the strong-opportunity gate.
- [ ] One strong measured issue can pass the opportunity gate.
- [ ] Two independent moderate issues can pass the opportunity gate.
- [ ] Real Estate Agent and Real Estate Agency match.
- [ ] Company-size `Unknown` routes to review when a size target exists.
- [ ] Any source conflict prevents auto-qualification.
- [ ] Discovery-only never publishes.
- [ ] Strict mode requires decision-maker, Valid email, and sourced phone.

### Persistence

- [ ] Re-running a Duplicate Key updates rather than duplicates.
- [ ] First Seen At remains stable.
- [ ] Last Verified At updates.
- [ ] Manual outreach/status fields are preserved.
- [ ] Qualified cap defers excess passing candidates safely.
- [ ] Run Log totals match observed outcomes.

## Manual source audit

For each researched candidate, verify:

| Field | Audit question |
|---|---|
| Business identity | Does Business Source URL identify the same business? |
| Website | Does it resolve to the official current site? |
| Decision-maker | Do name and role belong to the business? |
| Email | Is it displayed by the cited public source? |
| Phone | Is the full number present on the cited source? |
| Issue | Does the evidence URL directly support the observation? |
| Company size | Is the target/not-target assessment supported? |
| Service | Is the recommendation in the configured service list? |
| Status | Would a reviewer make the same route decision? |

## Rollout rule

```text
1 candidate → audit all fields
5 candidates → calibrate precision and conflicts
10 candidates → validate throughput and rate limits
larger batches → only after repeated manual audits
```

Do not use “at least one lead qualified” as a success criterion. The success criterion is that the routing decision agrees with the evidence.

