# Qualification and scoring

## Design principle

The qualification decision combines a score with independent hard gates.

```text
Qualification = threshold pass
              + market pass
              + defensible opportunity
              + service mapping
              + configured contact pass
              + company-size pass
              + no unresolved conflict
```

This prevents a strong contact record from compensating for no real service opportunity, or a weak SEO observation from compensating for missing decision-maker evidence.

## Evidence strength

### Strong

Examples include:

- no official website when website creation is offered;
- official site returns HTTP 404 or 410;
- successfully fetched final site remains HTTP rather than HTTPS;
- mobile PageSpeed performance below 50;
- Lighthouse SEO below 65;
- missing viewport metadata;
- another clearly material, source-linked issue.

### Moderate

Examples include:

- PageSpeed performance from 50 to 69;
- Lighthouse SEO from 65 to 79;
- missing title or H1;
- confirmed sampled broken page;
- sufficiently supported model issue with appropriate confidence.

### Weak

Examples include:

- missing meta description;
- missing JSON-LD;
- robots.txt or sitemap.xml returns 404;
- high-confidence inference that cannot replace a measured fact.

When `Require Strong Opportunity = TRUE`, the gate passes with at least one strong issue or two independent moderate issues.

## Score components

### 1. Problem evidence — 30 points

Objective and validated model issues have weights:

| Strength | Typical base weight |
|---|---:|
| Strong | 9 |
| Moderate | 5 |
| Weak | 2 |

Specific deterministic rules can use higher or lower weights. The component is capped at 30.

### 2. Contact quality — 30 points

| Evidence | Points |
|---|---:|
| Sourced decision-maker | 10 |
| Valid email | 12 |
| Other balanced-acceptable email | 8 |
| Present but weak/unacceptable email | 2 |
| Valid sourced phone | 5 |
| Decision-maker and email both have source URLs | 3 |

The component is capped at 30.

### 3. Service fit — 20 points

| Best opportunity strength | Points |
|---|---:|
| Strong | 20 |
| Moderate | 16 |
| Weak | 8 |
| No issue mapped to an offered service | 0 |

The recommended service must match or meaningfully overlap a configured `Services Offered` value.

### 4. Market fit — 10 points

- 5 points for location fit.
- 5 points for normalized industry fit.

Industry families cover common equivalents such as real estate, dental, legal, accounting, insurance, marketing agency, and web-design terminology.

### 5. Evidence — 10 points

The evidence score starts from a base and increases with distinct known source URLs. Source conflicts reduce the score. The component is bounded between 0 and 10.

## Hard gates

### Rejection gates

A candidate is rejected when any of these are true:

- business appears inactive;
- industry does not match;
- location does not match;
- no defensible opportunity exists;
- no issue maps to an offered service;
- required strong-opportunity gate fails;
- configured company-size evidence shows `Not Target`.

### Review gates

A candidate routes to review when:

- operating status is uncertain;
- company size is configured but unverified;
- required decision-maker evidence is missing;
- required acceptable email evidence is missing;
- required phone evidence is missing;
- Strict-mode requirements are incomplete;
- a source conflict exists;
- critical website or OpenAI evidence could not be collected.

### Qualification

A candidate is `Qualified` only when:

- no rejection gate fails;
- no review gate fails;
- total score meets `Minimum Opportunity Score`;
- strictness mode is not `Discovery-only`.

### Review-band routing

When no rejection gate fails and the opportunity is not weak/none, a candidate can route to `Needs Review` if:

- score meets `Review Threshold`; or
- review evidence is missing; or
- a source conflict exists.

## Contact rules

### Phone

- International: 7–15 digits.
- United States/Canada: 10 digits or 11 digits beginning with `1`.
- Partial fragments are rejected.
- A source URL is required for the phone gate.

### Email

- Must match basic email syntax.
- Must have a public source URL.
- `Invalid` and `Disposable` fail.
- Generic inboxes fail when `Allow Generic Email = FALSE`.
- Strict mode requires Hunter `Valid`.
- Hunter deliverability does not prove that the address is the current preferred identity address; official-site conflicts require review.

### Decision-maker

Accepted roles favor owners, founders, CEOs, managing directors, principals, partners, principal brokers, and marketing leaders. Name, role, and exact source/profile URL are required.

## Source validation

The final code builds a normalized set of known URLs from:

- discovered business sources;
- official website and selected support pages;
- PageSpeed final URL;
- Google Maps;
- Hunter source URLs;
- approved LinkedIn source/profile URLs.

Model claims using a URL outside this set are discarded. Tracking parameters and fragments are removed during normalization.

## Worked example

```text
Problem evidence       24 / 30
Contact quality        25 / 30
Service fit            20 / 20
Market fit             10 / 10
Evidence                8 / 10
Total                  87 / 100
```

A score of 87 still does not qualify if company-size evidence is unknown when a target is configured, a required decision-maker is missing, or a source conflict exists.

