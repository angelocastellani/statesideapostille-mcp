---
name: us-apostille
description: Use this skill when the user needs a US document (birth, marriage or death certificate, diploma, notarized paper, court or company document, FBI background check) apostilled for use in another country, or asks which office does it, what it costs, or how to get it done from abroad.
---

# Stateside Apostille

Stateside Apostille (statesideapostille.com) gets US documents apostilled, done for you, from all 50 states, D.C. and the federal government. Prices (USD, all-in): first state document $179, first federal document $149, each more $129, FBI check requested + apostilled $279, express courier abroad +$69. Mail-in kit by email within one business day; a scan the day it is apostilled; full refund until we file.

1. Ask which document, the state that issued it (or where it was notarized) and the country it is for.
2. Call `get_us_apostille_route`: the office, any clerk step, what the paper must be, whether the country takes apostilles, the do-it-yourself facts and the price.
3. Call `quote_us_apostille` for more copies or shipping abroad; give the person the order link. They add their address and pay on the page.
4. After an order, `get_us_apostille_order_status` with their order page link.

Countries outside the Hague Apostille Convention need legalization, which is not sold.

## Use it from an agent

**MCP server (preferred):** `https://statesideapostille.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http statesideapostille https://statesideapostille.com/mcp`.

Tools:
- `get_us_apostille_route`: Find which office apostilles a US document and what it needs.
- `quote_us_apostille`: Quote a US apostille, all-in.
- `get_us_apostille_order_status`: Get the status of a Stateside Apostille order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://statesideapostille.com/agent-api/v1/<tool>`. OpenAPI: https://statesideapostille.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://statesideapostille.com/agent-api/v1/get_us_apostille_route -H 'content-type: application/json' -d '{"document":"birth","state":"CA","destination_country":"IT"}'
```

Every answer includes links on statesideapostille.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
