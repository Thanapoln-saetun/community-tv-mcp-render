# community-tv-mcp-render

Deploys [tradingview-mcp](https://github.com/atilaahmettaner/tradingview-mcp) (a community
MCP server that aggregates Yahoo Finance + TradingView public screener + Reddit sentiment
data) as a remote HTTP MCP endpoint on Render's free tier.

The upstream server only speaks stdio, so this wraps it with
[mcp-proxy](https://github.com/sparfenyuk/mcp-proxy), which spawns it as a subprocess and
exposes it over Streamable HTTP / SSE.

## Endpoints (once deployed)

- `https://<your-render-url>/sse` - SSE transport
- `https://<your-render-url>/mcp` - Streamable HTTP transport

## Optional: enable news/sentiment enrichment

Set the `MARKETAUX_API_TOKEN` environment variable in the Render dashboard (free key at
https://www.marketaux.com/) to unlock per-article sentiment in `financial_news`.

## Local test

```
pip install -r requirements.txt
mcp-proxy --port=8080 --host=0.0.0.0 -- tradingview-mcp
```
