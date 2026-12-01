# ParseShelf Amazon Best Sellers & Seller Intelligence MCP Server

<!-- mcp-name: io.github.offx366/parseshelf-mcp -->

[![ParseShelf MCP connector](https://glama.ai/mcp/connectors/io.github.offx366/parseshelf-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.offx366/parseshelf-mcp)

Official remote **Model Context Protocol (MCP)** server for [ParseShelf](https://parseshelf.com/amazon-mcp-server/) — giving Claude, ChatGPT, Cursor, Windsurf, VS Code, and custom AI agents instant read-only access to daily Amazon.com (US) Best Sellers data across 200 categories, empirical BSR-to-sales curves, 2026 FBA fee & ROI math, verified 14-day AI shopping demand telemetry, and the **Pre-Breakout AI Radar**.

- **Remote Endpoint (Streamable HTTP):** `https://parseshelf.com/mcp`
- **Authentication:** None required (free, public, read-only, zero API key)
- **Protocol:** MCP Streamable HTTP (`2025-06-18`, `2025-03-26`, `2024-11-05`)
- **Documentation & Live Explorer:** [https://parseshelf.com/amazon-mcp-server/](https://parseshelf.com/amazon-mcp-server/)
- **Empirical AI Demand Research Study:** [ChatGPT Lookups as an Amazon Top-10 Lead Indicator (`2.13×` pre-BFCM / `1.75×` all-days lift)](https://parseshelf.com/research/chatgpt-amazon-top10-lead-indicator/)
- **Companion Open Dataset:** [offx366/amazon-best-sellers-daily-dataset](https://github.com/offx366/amazon-best-sellers-daily-dataset)

## Try Online (Glama MCP Directory & Inspector)

Visit the [ParseShelf MCP listing on Glama](https://glama.ai/mcp/connectors/io.github.offx366/parseshelf-mcp) to:
- browse all 7 read-only tools and inspect the server's quality score, or
- test live queries online with [Glama MCP Inspector](https://glama.ai/mcp/inspector) before connecting your client.

## Quick Connect (No Installation Required)

### Claude Code
```bash
claude mcp add --transport http parseshelf https://parseshelf.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "parseshelf-amazon": {
      "url": "https://parseshelf.com/mcp"
    }
  }
}
```

### Claude.ai & ChatGPT
- **Claude:** Settings → Connectors → Add custom connector → paste `https://parseshelf.com/mcp`
- **ChatGPT (Developer Mode):** Create a custom connector pointing to `https://parseshelf.com/mcp`

## Included Read-Only Tools (v2.1 — 7 Tools)

All 7 tools set `readOnlyHint: true`, `destructiveHint: false`, and require no authentication.

| Tool | Parameters | What It Returns |
|---|---|---|
| `search` | `query` | Search 200 tracked Amazon US Best Sellers categories and 24,000+ Top-100 products by title, brand, or ASIN. Returns IDs (`list:...`, `asin:...`) for `fetch`. |
| `top_100` | `list`, `limit` (1–100) | Today's ranked Top-100 rows for any tracked Amazon US list: rank, daily rank delta, consecutive days in Top 100, ASIN, title, price, rating, review count, and Amazon URL. |
| `fetch` | `id` | Dated facts for a list (today's Top 100 plus 7-day climbers, declines, entries, exits, and price shifts) or an ASIN (multi-day rank & price history per category). |
| `estimate_sales` | `bsr`, `department` | Empirical monthly & daily Amazon US unit sales estimate calibrated on observed Amazon *"K+ bought in past month"* badges across 22 US departments. |
| `fba_profit` | `price`, `department`, `buy_cost`, `prep_cost` | 2026 Amazon US referral fee, standard-size FBA fulfillment fee, net payout, net profit, ROI %, margin %, and maximum wholesale buy cost to hit 25% ROI. |
| `ai_demand` | `asin` | First-party verified 14-day AI shopping assistant product lookup counts (`ChatGPT`, `Claude`, `Perplexity`, `OpenAI Search`) plus latest tracked rank & USD price. |
| `ai_radar` | `department` (optional), `limit` (1–25) | **Pre-Breakout AI Radar:** Amazon US products ranked #11–#50 whose BSR is flat or falling while verified `ChatGPT-User` fetches surged (`≥3` fetches in the last 2 days) — the early signal documented in our [empirical Top-10 lead-indicator study](https://parseshelf.com/research/chatgpt-amazon-top10-lead-indicator/). |

## Example Prompts

- *"Pull today's top 15 Amazon Kitchen Best Sellers and flag which items climbed the most this week."*
- *"Use `ai_radar` to find flat or falling Amazon products ranked #11–#50 that are surging in ChatGPT shopping lookups right now."*
- *"Estimate monthly unit sales for BSR #450 in Amazon Kitchen, then calculate FBA net profit and ROI at $29.99 with an $8 wholesale cost."*
- *"How many verified ChatGPT, Claude, and Perplexity shopping lookups did ASIN `B015TKUPIC` receive in the last 14 days?"*

## Verify the Live Endpoint

```bash
curl -s -X POST https://parseshelf.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Public Companion Endpoints & Resources

- **Pre-Breakout AI Radar:** [parseshelf.com/best-sellers/ai-radar/](https://parseshelf.com/best-sellers/ai-radar/)
- **Google Sheets Live `=IMPORTDATA` Hub (200 lists):** [parseshelf.com/best-sellers/google-sheets/](https://parseshelf.com/best-sellers/google-sheets/)
- **Free Public ASIN JSON Badge API (no auth, CORS `*`):** `GET https://parseshelf.com/api/v1/public/asin-badge/B015TKUPIC.json`
- **Amazon Price History & BSR Tracker:** [parseshelf.com/best-sellers/price-history/](https://parseshelf.com/best-sellers/price-history/)
- **Amazon AI Shopping Visibility Index:** [parseshelf.com/best-sellers/ai-visibility/](https://parseshelf.com/best-sellers/ai-visibility/)
- **LLM Documentation Map:** [parseshelf.com/llms.txt](https://parseshelf.com/llms.txt)

## License

MIT License — see [LICENSE](./LICENSE).
