# Global Sanctions & Export Control Screening — MCP & n8n Examples

Ready-to-use configurations and workflow templates for screening individuals, companies, vessels, and aircraft against **6 official public sanctions & export-control sources (17 lists, 60,000+ records)**:

- **US OFAC SDN** (Specially Designated Nationals & Blocked Persons)
- **UN Security Council Consolidated List**
- **EU Consolidated Financial Sanctions (FSF)**
- **UK Sanctions List (FCDO Unified)**
- **US Consolidated Screening List (CSL — 12 lists):** BIS Entity List (`EL`), Denied Persons (`DPL`), Unverified List (`UVL`), DDTC Debarred (`DTC`), SSI, CMIC, MEU, CAP, PLC, etc.
- **Republic of Korea FSC Designated Persons** (with Hangul & ROK/DPRK Romanized name expansion)

Powered by the Apify Store Actor: **[regops/global-sanctions-screening-mcp](https://apify.com/regops/global-sanctions-screening-mcp)** (`$0.005 / entity`, `$5.00 / 1,000 entities`, refreshed daily with SHA-256 snapshot provenance).

---

## 1. AI Agents — Claude Desktop / Cursor / Claude Code (Hosted MCP)

Add the Apify Hosted MCP endpoint pinned directly to this Actor (also saved in [`mcp-config.json`](./mcp-config.json)):

```json
{
  "mcpServers": {
    "global-sanctions-screener": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=regops/global-sanctions-screening-mcp"
    }
  }
}
```

Example prompt once connected:
> *"Screen Megvii Technology (CN) and Lee Pyong Chol (KP) against OFAC, UN, EU, UK, and US CSL lists and report any potential matches with snapshot provenance."*

---

## 2. n8n Automated KYB / KYC Onboarding Workflow

Import [`n8n-sanctions-onboarding-check.json`](./n8n-sanctions-onboarding-check.json) directly into n8n:

1. Open n8n → **Workflows** → **Import from File** → select `n8n-sanctions-onboarding-check.json`.
2. Set `APIFY_API_TOKEN` in your n8n environment variables (or replace the `token` query parameter with your Apify credential).
3. Activate the workflow and POST a new vendor/customer JSON payload to the Webhook endpoint:

```bash
curl -X POST "https://your-n8n-instance/webhook/screen-counterparty" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "vendor-001",
    "name": "Megvii Technology",
    "entityType": "entity",
    "country": "CN"
  }'
```

**Workflow logic:**
`Webhook (New Counterparty)` → `Screen via Global Sanctions Actor` → `IF status === "POTENTIAL_MATCH"` →
- **True:** `Flag for Compliance Review` (connect Slack / Email / Jira / Zendesk)
- **False:** `Log Screening Audit Record` (records `snapshotVersion`, `snapshotSha256`, and `screenedAtUtc`)

---

## 3. Direct REST API (`curl`)

See [`examples/sample-request.json`](./examples/sample-request.json) for a multi-entity batch payload:

```bash
curl -X POST "https://api.apify.com/v2/acts/regops~global-sanctions-screening-mcp/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/sample-request.json
```

---

## Key Screening Semantics

- **Exhaustive fuzzy matching:** Scores every indexed name and alias (~30ms/entity) with IDF-weighted tokens so common words (`Electronics`, `Financial`, `Shipping`) do not cause false positives while 1-letter typos in identifying names still match.
- **Compliance-safe status labels:** Returns `POTENTIAL_MATCH` or `NO_MATCH_ABOVE_THRESHOLD` (never claims an automated `"CLEAR"`).
- **Audit provenance:** Every response includes `snapshotVersion`, `snapshotSha256`, per-source `sourceVersion`, `sourceAgeDays`, and `dataIsStale` warnings.

---

## Disclaimer

These examples and the underlying Apify Actor provide informational screening assistance against official public datasets only and do not constitute legal, regulatory, or compliance advice. A `NO_MATCH_ABOVE_THRESHOLD` result does not guarantee compliance clearance, and official government/UN publications always prevail.
