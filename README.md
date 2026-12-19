# Stateside Apostille MCP server

US document apostilles for use abroad: which office, what it needs, all-in price, order link.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://statesideapostille.com/mcp`. Official MCP Registry name: `com.statesideapostille/statesideapostille`. Docs: https://statesideapostille.com/agents

## Tools

- `get_us_apostille_route`: Use this when someone needs a US document apostilled for another country and asks who issues the apostille, what has to happen first, whether the country accepts apostilles, or whether they can do it themselves. Returns the route (the state's apostille office or the U.S. Department of State), whether a county or court clerk must certify it first, what the paper must be, the office's own fee, payment, processing note, address and pre-certification rules with sources and the date checked, whether the destination is a Hague Convention party, the all-in price and a prefilled order link. Do not use for non-US documents. Free; the service costs $179 for a first state document, $149 federal.
- `quote_us_apostille`: Use this when someone wants the price to have a US document apostilled, or a link to order it: one kind of document, the state, how many copies and where to ship it. Returns the price lines from the site's own price list (clerk step and new certified copy where they apply), the USD total, what is included and the prefilled order link (/order?doc=…) whose Pay button shows the same total. Do not use for countries outside the Hague Apostille Convention. Free; $179 first state document, $149 first federal, $129 each more, +$69 express courier abroad.
- `get_us_apostille_order_status`: Use this when a Stateside Apostille buyer asks where their apostille order is and gives their order page link (statesideapostille.com/order/…) or the id in it. Returns the order number, the documents by type, the current step (paid, kit sent, documents received, filed with the office, apostilled, on its way back, delivered) and the order page link. No names or addresses are returned. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://statesideapostille.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http statesideapostille https://statesideapostille.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/statesideapostille-mcp` then `/plugin install statesideapostille@statesideapostille-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/statesideapostille-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=statesideapostille&config=eyJ1cmwiOiJodHRwczovL3N0YXRlc2lkZWFwb3N0aWxsZS5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522statesideapostille%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fstatesideapostille.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://statesideapostille.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/statesideapostille-mcp` (skill `us-apostille`)
- **No MCP?** POST JSON to `https://statesideapostille.com/agent-api/v1/<tool>` ([OpenAPI](https://statesideapostille.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://statesideapostille.com/privacy · Support: hello@statesideapostille.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://statesideapostille.com.
