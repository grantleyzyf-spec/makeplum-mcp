# MakePlum Niche & GEO Intelligence MCP Server

[![M8ven Score](https://m8ven.ai/badge/mcp/makeplum-com?variant=verified)](https://m8ven.ai/mcp/makeplum-com?s=readme)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/grantleyzyf-spec/makeplum-mcp)

Hosted Streamable HTTP MCP server exposing **8 read-only decision tools** for solo builders, indie hackers, SEO/GEO practitioners, and AI agents.

- **Hosted Endpoint**: `https://makeplum.com/mcp`
- **Documentation & Prepaid Credits**: [makeplum.com/atlas/mcp/](https://makeplum.com/atlas/mcp/)
- **M8ven Verified Publisher**: [m8ven.ai/mcp/makeplum-com](https://m8ven.ai/mcp/makeplum-com)
- **mcpservers.org Listing**: [mcpservers.org/servers/grantleyzyf-spec/makeplum-mcp](https://mcpservers.org/servers/grantleyzyf-spec/makeplum-mcp)
- **Support**: `support@makeplum.com`

## Client Configuration

```json
{
  "mcpServers": {
    "makeplum-com": {
      "type": "http",
      "url": "https://makeplum.com/mcp"
    }
  }
}
```

Pass `Authorization: Bearer mp_mcp_...` for metered `tools/call` requests (unauthenticated `initialize`, `ping`, and `tools/list` work out of the box).

## Available Tools (8 Read-Only Tools with Full MCP Boolean Annotations)

Every tool exposes explicit boolean `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` annotations:

| Tool | Credits | Purpose |
| :--- | :---: | :--- |
| `geo_live_audit` | 5 | Live SSRF-safe `real200` GEO & AI crawler audit for any public URL with prioritized P0/P1/P2 fixes |
| `niche_goldmine_search` | 3 | Query daily-cleaned 1,340+ commercial keywords (788+ ultra-low KD <= 15) with Goldmine scores |
| `profitable_site_teardown` | 4 | Verified revenue, pricing psychology, Ahrefs DR, sitemap forensics & overtaking blueprints for 60+ profitable AI sites |
| `find_geo_vulnerable_rivals` | 4 | Find profitable AI tools missing `/llms.txt`, lacking JSON-LD, or scoring below a target `real200` threshold |
| `competitor_revenue_model` | 1 | Estimate monthly revenue bands and GO/WATCH/KILL verdict from traffic, CPC & ad signals |
| `compare_niche_rivals` | 5 | Side-by-side matrix of 2-4 profitable AI tools plus open pricing and positioning gaps |
| `llms_txt_blueprint` | 3 | Probe a live website and generate a lean (<=6KB) GEO-compliant `/llms.txt` Markdown file |
| `atlas_market_pulse` | 1 | Live macro snapshot of audited AI sites, `/llms.txt` gaps & top low-KD commercial opportunities |

## License

Documentation and MCP manifest in this repository are MIT-licensed. The hosted API endpoint is operated by MakePlum.
