# Commercial Apify Standby MCP Servers & AI Data Intelligence Suite (12 Engines)

**Live Storefront & Interactive Demos:** https://xuanbai-mcp-hub.yeqingzhu1971.workers.dev  
**Apify Store Publisher Profile:** https://apify.com/xbxbxb  
**Built by:** Xuanbai Zhu — UCL PhD Candidate in AI & Health | LSE MSc Global Health Economy

Zero-API-key, production-tested **Model Context Protocol (MCP)** Standby servers and Pay-Per-Event Apify Actors engineered for **Claude Desktop**, **Cursor**, **LangChain**, **CrewAI**, and enterprise automation pipelines.

---

## 1. Live Production Portfolio (12 Engines)

| # | Engine | Domain | Endpoint / Store Link | Pricing (PPE) |
|---|---|---|---|---|
| 1 | **Biotech & MedTech Clinical Catalyst & FDA Intel (MCP)** | ClinicalTrials.gov v2 + openFDA + PubMed | [apify.com/xbxbxb/biotech-catalyst-intel-mcp](https://apify.com/xbxbxb/biotech-catalyst-intel-mcp) | $20 / 1K dossiers |
| 2 | **SEC EDGAR Insider Trading, 8-K & Financials (MCP)** | Form 4 XML (10b5-1) + 8-K + XBRL | [apify.com/xbxbxb/sec-edgar-insider-catalyst-mcp](https://apify.com/xbxbxb/sec-edgar-insider-catalyst-mcp) | $18 / 1K dossiers |
| 3 | **NIH Grants, Funded Biotech Labs & PI Leads (MCP)** | NIH RePORTER v2 + OpenAlex h-index/ORCID | [apify.com/xbxbxb/nih-grants-biotech-pi-leads-mcp](https://apify.com/xbxbxb/nih-grants-biotech-pi-leads-mcp) | $25 / 1K leads |
| 4 | **US Federal Contracts & USAspending Award Intel (MCP)** | DoD/VA/HHS NAICS + Re-Compete Scoring | [apify.com/xbxbxb/us-federal-contracts-award-intel-mcp](https://apify.com/xbxbxb/us-federal-contracts-award-intel-mcp) | $20 / 1K awards |
| 5 | **App Store & Google Play Pain-Point Analyzer** | iOS + Android version regression & churn VoC | [apify.com/xbxbxb/app-reviews-pain-point-analyzer](https://apify.com/xbxbxb/app-reviews-pain-point-analyzer) | Pay-Per-Event |
| 6 | **B2B Website Email, MX Verifier & Ad Pixel Enricher** | Verified MX emails + Meta/Google/LinkedIn pixels | [apify.com/xbxbxb/b2b-website-contact-enricher](https://apify.com/xbxbxb/b2b-website-contact-enricher) | Pay-Per-Event |
| 7 | **ATS & Remote Jobs Scraper: Tech Stack & Hiring Signals** | Greenhouse, Lever, Ashby, SmartRecruiters | [apify.com/xbxbxb/ats-jobs-hiring-signals-scraper](https://apify.com/xbxbxb/ats-jobs-hiring-signals-scraper) | Pay-Per-Event |
| 8 | **ClinicalTrials, PubMed & HEOR Evidence Synthesizer (MCP)** | ClinicalTrials v2 + Europe PMC QALY/ICER + OpenAlex | [apify.com/xbxbxb](https://apify.com/xbxbxb) | $25 / 1K dossiers |
| 9 | **SEC 13F Hedge Fund Holdings & 13D/13G Activist Intel (MCP)** | 13F-HR XML (Berkshire, Baker Bros, RA Capital) + 13D | [apify.com/xbxbxb](https://apify.com/xbxbxb) | $22 / 1K filings |
| 10 | **FDA MedTech 510(k), PMA & Device Recall Intel (MCP)** | openFDA 510(k)/De Novo/PMA + Class I/II/III Recalls | [apify.com/xbxbxb](https://apify.com/xbxbxb) | $22 / 1K dossiers |
| 11 | **CISA KEV, EPSS Exploit & OSV Threat Intel (MCP)** | CISA KEV + FIRST EPSS 30-day probability + OSV.dev | [apify.com/xbxbxb](https://apify.com/xbxbxb) | $18 / 1K CVEs |
| 12 | **Website Tech Stack, SEO & AI-Readiness Auditor** | robots.txt AI crawlers, llms.txt, JSON-LD, pixels | [apify.com/xbxbxb](https://apify.com/xbxbxb) | $4 / 1K domains |

---

## 2. Connect to Claude Desktop / Cursor in 10 Seconds

Add to your `claude_desktop_config.json` or Cursor `mcp.json`:

```json
{
  "mcpServers": {
    "biotech-fda-intel": {
      "url": "https://xbxbxb--biotech-catalyst-intel-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "heor-clinical-evidence": {
      "url": "https://xbxbxb--clinicaltrials-pubmed-heor-evidence-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "sec-edgar-catalyst": {
      "url": "https://xbxbxb--sec-edgar-insider-catalyst-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "sec-13f-whale-activist": {
      "url": "https://xbxbxb--sec-13f-whale-activist-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "nih-biotech-pi-leads": {
      "url": "https://xbxbxb--nih-grants-biotech-pi-leads-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "us-federal-contracts": {
      "url": "https://xbxbxb--us-federal-contracts-award-intel-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "fda-medtech-510k-recalls": {
      "url": "https://xbxbxb--fda-medtech-510k-recall-intel-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "cisa-kev-epss-threats": {
      "url": "https://xbxbxb--cisa-kev-epss-threat-intel-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

---

## 3. Live Edge Demos & Custom B2B Sprints

- **Clinical & FDA Regulatory Copilot Live Demo:** https://catalystpulse-rovo.yeqingzhu1971.workers.dev
- **Solana Guardrailed Autonomous Agent Demo:** https://aegiscap-solana-agent.yeqingzhu1971.workers.dev
- **Fixed-Scope Sprints ($1,800–$6,000):** App Release Regression & Churn Diagnostic, HEOR / Markov Modeling & Payer Evidence Packs, and Custom Standby MCP Server Builds -> https://xuanbai-mcp-hub.yeqingzhu1971.workers.dev
- **Direct Contact:** `yeqingzhu1971@gmail.com`
