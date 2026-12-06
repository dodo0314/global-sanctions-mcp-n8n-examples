# Global Sanctions & Export Control Screening: MCP & n8n Examples

Ready-to-use configurations and workflow templates for screening individuals, companies, vessels, and aircraft against **6 official public sanctions & export-control sources (17 lists, 60,000+ records)**:

- **US OFAC SDN** (Specially Designated Nationals & Blocked Persons)
- **UN Security Council Consolidated List**
- **EU Consolidated Financial Sanctions (FSF)**
- **UK Sanctions List (FCDO Unified)**
- **US Consolidated Screening List (CSL, 12 lists):** BIS Entity List (`EL`), Denied Persons (`DPL`), Unverified List (`UVL`), DDTC Debarred (`DTC`), SSI, CMIC, MEU, CAP, PLC, etc.
- **Republic of Korea FSC Designated Persons** (with Hangul & ROK/DPRK Romanized name expansion)

Powered by the Apify Store Actor **[regops/global-sanctions-screening-mcp](https://apify.com/regops/global-sanctions-screening-mcp)** (`$0.005 / entity`, `$5.00 / 1,000 entities`).

- Data freshness: the OFAC, UN, EU, UK and US CSL lists are re-checked daily. The Korea FSC notice is re-checked at least weekly.
- Every result carries SHA-256 snapshot provenance and a `dataIsStale` flag.

---

## 1. AI Agents (Apify Hosted MCP)

Endpoint pinned to this Actor:

```
https://mcp.apify.com/?tools=regops/global-sanctions-screening-mcp
```

On first use, your client signs in to Apify with OAuth. You can also send an `Authorization: Bearer <APIFY_TOKEN>` header.

- **Claude Code:** run
  `claude mcp add --transport http global-sanctions-screener "https://mcp.apify.com/?tools=regops/global-sanctions-screening-mcp"`
  or copy [`mcp-config.json`](./mcp-config.json) into your project's `.mcp.json`.
- **Claude Desktop:** go to **Settings → Connectors → Add custom connector** and paste the endpoint URL. `claude_desktop_config.json` does not take remote URLs directly.
- **Cursor:** add the endpoint as a remote server (`"url": "https://mcp.apify.com/?tools=regops/global-sanctions-screening-mcp"`) in `.cursor/mcp.json`.

Example prompt once connected:
> *"Screen Megvii Technology (CN) and Lee Pyong Chol (KP) against OFAC, UN, EU, UK, and US CSL lists and report any potential matches with snapshot provenance."*

---

## 2. n8n Automated KYB / KYC Onboarding Workflow

Import [`n8n-sanctions-onboarding-check.json`](./n8n-sanctions-onboarding-check.json) into n8n (**Workflows → Import from File**). Then create two **Header Auth** credentials and select them on the nodes:

| Credential | Header name | Header value | Used by |
|---|---|---|---|
| `Webhook Shared Secret` | `X-Webhook-Secret` | a long random string you generate | Webhook trigger |
| `Apify API Token (Bearer)` | `Authorization` | `Bearer <your Apify API token>` | HTTP Request to Apify |

> **Why the webhook secret matters:** each screened entity is billed to your Apify account. An unauthenticated webhook would let anyone who learns its URL run screenings at your expense and write junk into your compliance log.

Activate the workflow and POST a new vendor/customer record to it:

```bash
curl -X POST "https://your-n8n-instance/webhook/screen-counterparty" \
  -H "X-Webhook-Secret: $WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "vendor-001",
    "name": "Megvii Technology",
    "entityType": "entity",
    "country": "CN"
  }'
```

Accepted fields: `id`, `name`, `entityType` (`individual` / `entity` / `vessel` / `aircraft` / `any`), `country` (ISO-2), `dob`, `documentNumber`.

**Workflow logic:**

```
Webhook (New Counterparty, header auth)
  → Has Name or Document Number?
      ├─ no  → Reject: Missing Name            (nothing screened, explicit REJECTED_MISSING_NAME)
      └─ yes → Screen via Global Sanctions Actor
                → Potential Match or Stale Data?
                    ├─ yes → Flag for Compliance Review   (connect Slack / Email / Jira / Zendesk)
                    └─ no  → Log Screening Audit Record   (snapshotVersion, snapshotSha256, screenedAtUtc)
```

Records with stale source data (`dataIsStale: true`) are routed to review as well. They never pass silently as "no match".

---

## 3. Direct REST API (`curl`)

See [`examples/sample-request.json`](./examples/sample-request.json) for a multi-entity batch payload. Send the token in the `Authorization` header, not in the URL, so it stays out of proxy logs and shell history:

```bash
curl -X POST "https://api.apify.com/v2/acts/regops~global-sanctions-screening-mcp/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/sample-request.json
```

---

## Key Screening Semantics

- **Exhaustive fuzzy matching:** every indexed name and alias is scored (~30 ms per entity). Tokens are IDF-weighted, so common words (`Electronics`, `Financial`, `Shipping`) do not cause false positives, while a one-letter typo in an identifying name still matches.
- **Compliance-safe status labels:** results are `POTENTIAL_MATCH` or `NO_MATCH_ABOVE_THRESHOLD`. The Actor never claims an automated `"CLEAR"`.
- **Audit provenance:** every response includes `snapshotVersion`, `snapshotSha256`, per-source `sourceVersion`, `sourceAgeDays` and a `dataIsStale` flag.

---

## License

The example files in this repository are released under the [MIT License](./LICENSE). The sanctions data returned by the Actor keeps each official source's own terms and attribution requirements; see the Actor's README.

## Disclaimer

These examples and the underlying Apify Actor provide informational screening assistance against official public datasets only. They do not constitute legal, regulatory, or compliance advice. A `NO_MATCH_ABOVE_THRESHOLD` result does not guarantee compliance clearance, and official government and UN publications always prevail.
