<p align="center"><img src="logo.png" width="96" alt="Solar Israel logo"></p>

# Solar Israel MCP Server

Free, read-only remote MCP server for [Solar Israel](https://www.solarisrael.co) (סולאר ישראל). Search visible Hebrew solar guides, estimate a solar system, and read visible Israeli solar companies. No API key.

סולאר ישראל: חיפוש מדריכי סולאר בעברית, הערכת מערכת סולארית וקריאת חברות סולאר גלויות, ישירות מתוך סוכני AI. חינם, ללא מפתח API.

- Endpoint: `https://www.solarisrael.co/mcp` (Streamable HTTP, no authentication)
- Official MCP Registry: `co.solarisrael/solarisrael`
- Website: https://www.solarisrael.co
- API docs: https://www.solarisrael.co/developers
- OpenAPI: https://www.solarisrael.co/openapi.json
- For AI agents: https://www.solarisrael.co/llms.txt

## Install

Claude Code:

```
claude mcp add --transport http solarisrael https://www.solarisrael.co/mcp
```

Cursor, Windsurf, Claude Desktop and other clients with remote MCP support (`mcp.json`):

```json
{
  "mcpServers": {
    "solarisrael": { "url": "https://www.solarisrael.co/mcp" }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "solarisrael": { "type": "http", "url": "https://www.solarisrael.co/mcp" }
  }
}
```

Cline and clients that only run stdio servers:

```json
{
  "mcpServers": {
    "solarisrael": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.solarisrael.co/mcp"] }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_guides` | Search visible Hebrew solar guides on Solar Israel. Returns titles, summaries, dates, and source URLs. |
| `get_guide` | Read one visible guide by slug, including extracted Markdown. |
| `estimate_system` | Estimate a solar system (kW, annual production, savings, cost range, payback, 25-year ROI) using the site calculator formulas from roof area and monthly bill/kWh. |
| `list_companies` | List visible Israeli solar companies with filters (city, region, search query, min_rating, sort, pagination). |
| `get_company` | Read one visible solar company profile and its approved reviews (without reviewer email/phone). |
| `get_solar_facts` | Return verified 2026 Israeli solar price ranges, feed-in tariff text, and calculator assumptions. |
| `get_whatsapp_consultation_link` | Build a privacy-safe WhatsApp handoff link (`https://www.solarisrael.co/go/wa` and `wa.me/972552843011`) to נגה with optional roof area, monthly bill, city, and intent (no PII, no installer names, no quote counts). |

## Example prompts

- "Search visible Hebrew solar guides and show titles, summaries, dates, and source URLs."
- "Read one visible solar guide by its slug, including the extracted Markdown."
- "Estimate a solar system from my roof area and monthly bill. Include kW, annual production, savings, cost range, payback, and 25-year ROI."
- "List visible Israeli solar companies in one city. Filter by region, search query, and minimum rating."
- "Show one visible solar company profile and its approved reviews. Omit reviewer email and phone."
- "What are the verified 2026 Israeli solar price ranges, feed-in tariff text, and calculator assumptions?"
- "Build a WhatsApp consultation link to נגה with roof area, monthly bill, city, and intent only."
- "חפש מדריכי סולאר גלויים בעברית והצג כותרות, תקצירים ותאריכים."
- "הערך מערכת סולארית לפי שטח הגג והחשבון החודשי."
- "הצג חברות סולאר גלויות לפי עיר ואזור."
- "בנה קישור וואטסאפ לנגה לייעוץ, בלי פרטים אישיים, בלי שמות מתקינים ובלי מספר הצעות."

## Limits and data

- Read-only. No sign-up and no API key.
- Fair use: 30 requests per minute and 500 requests per day per IP.
- Data: visible Hebrew solar guides, visible solar company profiles, and approved reviews on [Solar Israel](https://www.solarisrael.co). Reviews omit reviewer email and phone. Estimates use the site calculator formulas.

This repository holds documentation only. The server is hosted by [Solar Israel](https://www.solarisrael.co).
