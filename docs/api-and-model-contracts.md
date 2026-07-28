# API and model contracts

## Provider map

| Provider | Endpoint / node | Purpose |
|---|---|---|
| Google Places | `POST https://places.googleapis.com/v1/places:searchText` | Candidate identity, location, website, phone, status |
| OpenAI | `POST https://api.openai.com/v1/chat/completions` | Web discovery and supplied-evidence extraction |
| PageSpeed Insights | `GET https://www.googleapis.com/pagespeedonline/v5/runPagespeed` | Mobile Lighthouse and web-vital measurements |
| Hunter | `GET https://api.hunter.io/v2/domain-search` | Public email and source discovery |
| Hunter | `GET https://api.hunter.io/v2/email-verifier` | Email deliverability status |
| Approved LinkedIn adapter | Deployment-specific | Optional company/person public evidence |

## OpenAI separation of responsibility

### Discovery

- Model: `gpt-5-search-api`
- Web search: enabled
- Search context: low
- Approximate country/city context when configured
- Strict JSON Schema
- Maximum completion tokens: 1,200

The discovery schema requires candidate name, website, phone, location, country, industry, identity source URL, and discovery reason. Empty strings are allowed when a field cannot be verified.

### Evidence extraction

- Model: `gpt-4o-mini`
- Web search: disabled
- Input: supplied evidence only
- Strict JSON Schema
- Maximum completion tokens: 1,400

The extraction branch cannot independently browse for facts. This reduces source drift between deterministic website parsing and model claims.

OpenAI documentation:

- [Web search](https://developers.openai.com/api/docs/guides/tools-web-search)
- [Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [GPT-4o mini model](https://developers.openai.com/api/docs/models/gpt-4o-mini)

Model availability and request contracts can change. Verify the configured models in your API project before deployment.

## Retry behavior

The hardened external nodes use:

```text
Retry on failure: TRUE
Maximum tries: 3
Delay between tries: 5,000 ms
Continue through regular output after final failure
```

This is configured for:

- Google Places;
- OpenAI discovery;
- PageSpeed;
- Hunter Domain Search;
- Hunter Email Verifier;
- OpenAI evidence extraction.

The Master also spaces candidate research using `Request Delay Seconds`.

See [n8n rate-limit handling](https://docs.n8n.io/integrations/builtin/rate-limits/) and [OpenAI rate limits](https://developers.openai.com/api/docs/guides/rate-limits).

## Google Places contract

Discovery sends bounded text-search queries. Returned candidates are normalized to:

```json
{
  "business_name": "Example",
  "website": "https://example.com",
  "phone": "+1...",
  "location": "City, Country",
  "country": "Country",
  "industry": "Provider wording",
  "google_place_id": "stable-place-id",
  "google_maps_url": "public-source-url",
  "business_source_url": "public-source-url",
  "discovery_source": "Google Places"
}
```

## Website-fetch contract

HTTP Request nodes return full responses. Parsers accept body/status/url values exposed through n8n’s response envelope and record:

- usable HTML;
- status;
- successful final/requested URL;
- explicit fetch state;
- error diagnostics.

The HTTPS determination uses the successful URL, not the original discovery URL.

## Hunter contract

The workflow uses Domain Search and Email Verifier. It deliberately does not treat an inferred email pattern as equivalent to a public source.

Official-site contacts are preferred. Hunter conflicts are visible and route to review.

## Optional LinkedIn adapter

The workflow sends a deployment-specific request containing:

```json
{
  "mode": "Approved API",
  "lookup_type": "Company + People",
  "business_name": "Example",
  "website": "https://example.com",
  "domain": "example.com",
  "location": "City, Country",
  "target_roles": ["owner", "founder", "chief executive officer", "managing director", "principal", "partner"]
}
```

The adapter should return:

- company URL;
- people with name and role;
- source/profile URL;
- optional public email and phone with their own source URLs.

No adapter is required when LinkedIn Mode is `Off`.

## Failure contract

Provider errors are separated into:

- `Provider Diagnostics`: optional or recoverable provider failures;
- `Error Message`: critical evidence failures affecting safe qualification.

This distinction allows a candidate to retain successful website evidence even when PageSpeed or Hunter is unavailable.

