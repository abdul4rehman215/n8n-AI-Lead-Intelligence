# Security and privacy

## Public repository sanitization

The public package removes:

| Removed | Reason |
|---|---|
| n8n credential IDs and names | Instance-specific metadata |
| Google Sheet document ID | Links to a private operational asset |
| Google Sheet tab GIDs | Instance-specific resource metadata |
| n8n workflow IDs | Private instance identifiers |
| n8n instance ID and workflow version IDs | Deployment metadata |
| Pinned execution data | May contain live records |
| Real researched businesses and contacts | Not needed for reproducibility |

Examples use fictional names, reserved `.example` domains, and fictional contacts.

## Secret management

- Store Google, OpenAI, Hunter, and other API keys in n8n credentials.
- Never paste secrets into Code nodes, Set/Edit Fields nodes, Sticky Notes, screenshots, or README files.
- Restrict Google API keys by API, project, and network/referrer where appropriate.
- Use separate development and production credentials.
- Rotate any secret that has appeared in a public export or screenshot.
- Do not commit `.env`; only `.env.example` belongs in the repository.

## Minimum access

- Give the Google Sheets credential access only to the operational document.
- Give operators the least n8n role needed to run or review workflows.
- Keep optional enrichment adapters behind authentication.
- Restrict the n8n editor and execution data to authorized users.
- Define execution-data retention according to business and legal requirements.

## Public-data policy

The workflow is designed for business-relevant public evidence. Deployment owners remain responsible for:

- lawful purpose and jurisdiction-specific privacy requirements;
- marketing and anti-spam rules;
- platform terms;
- honoring suppression, opt-out, and do-not-contact status;
- retention and re-verification windows;
- access control and incident response.

Public availability does not automatically make every use appropriate.

## Data minimization

Collect only fields necessary for the approved research purpose. Avoid:

- personal addresses;
- private phone numbers;
- sensitive personal data;
- login-protected content;
- unrelated employee information;
- bulk data retained without a business need.

The repository’s operating workbook includes `Suppression Status` so downstream systems can honor exclusions.

## LinkedIn adapter boundary

The optional adapter must be a permitted external service or API.

The workflow does not include:

- cookies;
- browser-session extraction;
- login bypass;
- CAPTCHA evasion;
- hard-coded scraping vendor credentials.

If the adapter cannot provide source/profile URLs, its person evidence should not pass qualification.

## AI safety boundary

Model output is treated as untrusted:

- strict JSON Schema constrains shape;
- final code validates URLs against the known source set;
- unsupported contacts and decision-makers are discarded;
- inferences cannot replace required facts;
- source conflicts prevent auto-qualification;
- deterministic code makes the final route decision.

## Outreach boundary

This project does not send outreach. Before connecting it to email, CRM, messaging, or calendar systems:

1. add explicit review and approval;
2. resolve recipients;
3. enforce suppression and jurisdiction rules;
4. define sending limits;
5. log consent or lawful basis where required;
6. keep outreach as a separate workflow and permission boundary.

## Publication checklist

- [ ] Secret-pattern scan passes.
- [ ] No credential object remains in workflow JSON.
- [ ] No private Sheet or workflow ID remains.
- [ ] Workbook has no real leads.
- [ ] Screenshots contain no private IDs or contacts.
- [ ] Examples use `.example`.
- [ ] Repository history does not contain an earlier private export.

If a secret was committed and later deleted, assume it remains in Git history and rotate it.

