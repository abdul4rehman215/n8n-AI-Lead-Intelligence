# Limitations and roadmap

## Current limitations

### Manual launch

The Master uses a Manual Trigger. `Active = TRUE` selects a campaign but does not start it.

A safe sheet-only launcher needs:

- `Run Request`;
- atomic campaign claim;
- `Run Status`;
- unique run ID;
- lock expiry;
- duplicate-run protection;
- completion/failure reset.

### Public-source uncertainty

Business websites, maps, directories, and public profiles can be stale or contradictory. The system exposes conflicts but cannot guarantee source freshness.

### Static website parsing

HTTP parsing may miss content rendered only after JavaScript execution, protected by anti-bot services, or loaded through client-side APIs.

### Company-size evidence

Company-size target fit is frequently unavailable from official public pages. The current high-precision choice is to route unknown size evidence to review when a size target is configured.

### Identity versus deliverability

Email verification can indicate deliverability without proving that the address is the current preferred address for the identified person.

### Provider limits and cost

Google Places, PageSpeed, Hunter, and OpenAI impose quota, rate, and cost constraints. Sequential execution favors reliability over maximum throughput.

### Industry normalization coverage

The current deterministic family map covers common service-business categories. New markets may require additional aliases or a maintained taxonomy.

### No universal lead-quality guarantee

Lead quality depends on campaign design, public evidence, service-market fit, and review discipline. The workflow should not be marketed as producing “only perfect leads.”

### No outreach

Email sending, messaging, CRM campaigns, and calendar booking are intentionally outside the system.

## Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Sequential research | Fewer provider collisions, easier auditing | Lower throughput |
| Strong opportunity gate | Higher precision | More candidates routed to review/rejection |
| Company-size unknown → review | Avoids large-company false positives | Fewer automatic qualifications |
| Official-source priority | Better identity accuracy | Some valid third-party evidence is not auto-accepted |
| Strict known-URL validation | Limits invented citations | Requires comprehensive evidence assembly |
| Manual trigger | Simple and safe MVP | Google Sheet is not yet the only launch interface |
| Google Sheets operations layer | Accessible and transparent | Not a transactional database |

## Roadmap

### Phase 1 — Safe sheet-only operations

- Add `Run Request`, `Run Status`, `Last Run ID`, and `Last Run At`.
- Poll on a schedule.
- Atomically claim one request.
- Add lock expiry and stale-run recovery.
- Reset the request after completion.

### Phase 2 — Resilience and scale

- Resumable candidate batches.
- Per-provider concurrency and token budgets.
- Adaptive backoff from response headers.
- Circuit breakers for repeated provider failure.
- Execution checkpoints and restart safety.

### Phase 3 — Evidence coverage

- JavaScript-rendered website inspection.
- Stronger company-size sources.
- Maintained industry taxonomy.
- Evidence freshness timestamps.
- Historical issue and score comparison.

### Phase 4 — Review experience

- Human approval queue.
- Side-by-side claim/source review.
- Conflict resolution notes.
- Accepted/rejected reviewer feedback for calibration.
- Precision reporting by campaign and market.

### Phase 5 — Integrations

- CRM export adapters.
- Webhook/API entrypoint.
- Separate approved outreach workflow.
- Suppression synchronization.
- Audit/event log outside the operational sheet.

### Phase 6 — Engineering quality

- Repository fixtures for parsers and qualification.
- Automated CI validation of workflow JSON.
- Workbook-schema contract test.
- Secret scanning.
- Synthetic provider-response regression suite.
- Versioned score policy and change log.

## Suggested success metrics

Do not optimize only for lead count.

Track:

- field-level source accuracy;
- decision-maker precision;
- verified-email precision;
- false-qualified rate;
- reviewer agreement;
- duplicate rate;
- provider failure rate;
- research cost per reviewed candidate;
- time per candidate;
- percentage of candidates with complete company-size evidence.

The primary production metric should be audited qualification precision, with volume and cost as secondary metrics.

