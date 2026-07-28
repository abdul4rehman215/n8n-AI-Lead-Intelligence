# Architecture and execution flow

## System boundary

The system performs campaign configuration, business discovery, public-evidence research, contact verification, qualification, and Google Sheets persistence.

It does not send email, message prospects, create calendar events, or book meetings.

![System architecture](../assets/architecture-overview.png)

## Component topology

```mermaid
flowchart LR
    subgraph Ops["Operations layer"]
        C["Control"]
        Q["Research Queue"]
        L["Qualified Leads"]
        R["Run Log"]
    end

    subgraph N8N["n8n"]
        M["Master Orchestrator"]
        D["Candidate Discovery"]
        X["Research & Qualification"]
    end

    subgraph Providers["Public and API evidence"]
        P["Google Places"]
        O["OpenAI"]
        W["Business websites"]
        S["PageSpeed"]
        H["Hunter"]
        LI["Optional LinkedIn adapter"]
    end

    C --> M
    M --> D
    D --> P
    D --> O
    M --> X
    X --> W
    X --> S
    X --> H
    X --> LI
    X --> O
    X --> Q
    M --> L
    M --> R
```

## 1. Master Orchestrator

![Master workflow map](../assets/master-workflow.png)

The Master owns state and persistence. Its 29 nodes are grouped into six stages.

| Stage | Representative nodes | Contract |
|---|---|---|
| Campaign | `Manual Trigger`, `Read Active Campaign`, `Validate & Normalize Campaign` | Exactly one active and valid campaign |
| Discovery | `Execute Discovery Workflow`, `Normalize & Dedupe Candidates` | Bounded, unique candidate items |
| Registry | `Lookup Research Registry`, `Evaluate Recheck Eligibility` | New, retryable, or expired candidates proceed |
| Research | `Loop Candidates`, `Wait`, `Execute Research Workflow` | One controlled research execution per candidate |
| Route | `Upsert Research Queue`, `Qualified?`, `Apply Qualified Cap` | Every result is recorded; publishing is capped |
| Complete | `Prepare Qualified Lead`, `Upsert Qualified Lead`, `Upsert Run Log` | Manual fields are preserved and the run is summarized |

### Master state

The campaign validator creates global run state containing:

- run ID and start time;
- research, skip, qualified, review, rejection, and technical-error counts;
- published and cap-deferred counts;
- deduplication guards for outcomes and published leads.

`Candidate Pool Size` is derived as:

```text
min(100, max(Maximum Candidates, ceil(Maximum Candidates × Candidate Pool Multiplier)))
```

### Registry and idempotency

The Master uses `Duplicate Key` to look up existing research records. Candidates are skipped until `Recheck After Days` expires unless a retryable status requires another attempt.

Qualified records are also upserted by `Duplicate Key`. Existing operational fields such as `Email Status`, `Meeting Status`, `Last Contacted At`, `Meeting Date`, `Outreach Owner`, and `Suppression Status` are preserved.

## 2. Candidate Discovery

![Discovery workflow map](../assets/discovery-workflow.png)

Discovery has 13 nodes and returns one item containing ranked candidates plus provider diagnostics.

### Query generation

The workflow normalizes list fields, bounds page size and query counts, and builds an industry × geography query matrix.

### Provider branches

- **Google Places:** stable Place ID, business name, address, website, public phone, business status, and Maps source.
- **OpenAI web search:** complementary public-web discovery with strict structured output and source URLs.

Each branch has a no-provider placeholder, allowing the other source to succeed independently.

### Merge keys

Candidates are merged using the strongest available identity signals:

1. Google Place ID;
2. normalized domain;
3. normalized phone;
4. normalized business name plus location.

### Pre-research ranking

The ranking code evaluates:

- normalized industry fit;
- target geography fit;
- configured company-size hints;
- website and phone availability;
- official source quality;
- agreement between discovery sources;
- operating status and discovery reason.

The research cap is applied after merge and ranking. This prevents a low-fit first Google Places result from occupying the only candidate slot before OpenAI results are considered.

## 3. Research & Qualification

![Research workflow map](../assets/research-workflow.png)

The 40-node Research workflow has seven logical stages.

### Candidate normalization

The input is normalized into a single evidence envelope containing campaign rules, candidate identity, source URLs, and derived domain/fallback URLs.

### Website evidence

The workflow:

- fetches the official HTTPS URL;
- uses an HTTP fallback only when required;
- records the successful final/requested URL;
- parses title, meta description, H1, viewport, JSON-LD, links, emails, phones, and social URLs;
- fetches selected About, Team, Contact, or Services pages;
- checks robots.txt and sitemap.xml;
- samples internal-page errors.

Phone validation accepts 7–15 digits internationally. United States and Canada numbers must be 10 digits or 11 digits beginning with `1`.

### Measured performance

Google PageSpeed Insights supplies:

- mobile performance;
- Lighthouse SEO;
- accessibility;
- Largest Contentful Paint;
- Interaction to Next Paint;
- Cumulative Layout Shift.

The measurements are parsed deterministically. The model is instructed not to recreate PageSpeed claims.

### Contact research

Official-site contacts take priority. Hunter Domain Search and Email Verifier add public source and deliverability evidence. The optional LinkedIn adapter can provide permitted company/person evidence.

Disagreements are not silently resolved. They become `Source Conflicts` and prevent automatic qualification.

### OpenAI evidence extraction

The extraction model receives only the assembled evidence envelope. Web search is disabled in this branch. Its strict schema contains:

- business summary;
- operating status;
- company-size fit;
- decision-maker;
- public contacts;
- issues with strength, service mapping, confidence, and source URL;
- source conflicts;
- remarks.

The output is still treated as untrusted input. URLs, confidence, service mapping, contacts, and issue strength are revalidated in code.

### Deterministic qualification

The final Code node:

- creates objective website and performance issues;
- validates model issues against the known URL set;
- normalizes industries and phones;
- prioritizes evidence sources;
- detects decision-maker and contact conflicts;
- calculates the five score components;
- applies market, opportunity, company-size, contact, and conflict gates;
- returns a 64-field research record.

## Data movement

```mermaid
sequenceDiagram
    participant Operator
    participant Sheet as Google Sheets
    participant Master
    participant Discovery
    participant Research

    Operator->>Sheet: Complete row and set Active = TRUE
    Operator->>Master: Execute manually
    Master->>Sheet: Read active campaign
    Master->>Discovery: Send normalized campaign
    Discovery-->>Master: Ranked unique candidates
    loop Sequential candidates
        Master->>Sheet: Lookup Duplicate Key
        Master->>Research: Send eligible candidate
        Research-->>Master: Scored research outcome
        Master->>Sheet: Upsert Research Queue
        opt Qualified and within cap
            Master->>Sheet: Upsert Qualified Leads
        end
    end
    Master->>Sheet: Upsert Run Log
```

## Failure semantics

| Failure class | Behavior |
|---|---|
| One discovery provider fails | Successful provider results continue; error is saved in discovery diagnostics |
| Optional PageSpeed, Hunter, or LinkedIn failure | Candidate can continue; provider diagnostic is saved |
| OpenAI extraction or unreliable core website evidence | Candidate routes to review and increments retry/technical diagnostics |
| Market or strong-opportunity gate fails | Candidate is rejected |
| Required contact or company-size evidence is incomplete | Candidate routes to review |
| More than one active campaign | Master stops before discovery |

