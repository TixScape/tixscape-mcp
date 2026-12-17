# TixScape MCP server
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/tixscape/tixscape-mcp) [![TixScape MCP server on Glama](https://glama.ai/mcp/connectors/com.tixscape/tixscape/badges/score.svg)](https://glama.ai/mcp/connectors/com.tixscape/tixscape)

Compare ticket prices across retailers and find the lowest all-in price, right inside your AI assistant.

TixScape is a ticket price comparison site: [tixscape.com](https://tixscape.com). Its remote Model Context Protocol (MCP) server lets assistants like Claude and ChatGPT look up upcoming concerts, sports and theater events. For each event it returns:

- the title, date, venue and city;
- the starting all-in price (fees included) and how many retailers sell tickets;
- a link to the event on tixscape.com, with an interactive seat map, a view from the seat where available, and price alerts.

- **Server URL:** `https://tixscape.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none (public, read-only data)
- **Official MCP Registry:** `com.tixscape/tixscape`

This repository holds only the connection details. The server is hosted by TixScape, so there is nothing to install or run.

## Tools

All tools are read-only.

| Tool | What it does |
|---|---|
| `search_events` | Search upcoming events by performer, team, event or venue name, optionally by city and dates |
| `get_event` | One event by its tixscape.com URL or id |
| `get_performer_events` | Upcoming events for a performer or team |
| `get_venue_events` | Upcoming events at a venue |
| `get_city_events` | Upcoming events in a city, optionally between two dates |
| `search` / `fetch` | Standard search and fetch, for assistants that use them |

## Connect

**Claude:** Settings → Connectors → Add custom connector → paste `https://tixscape.com/mcp`.

**ChatGPT:** add TixScape from ChatGPT's app directory (listing in review).

**VS Code** (`.vscode/mcp.json`):
```json
{ "servers": { "tixscape": { "type": "http", "url": "https://tixscape.com/mcp" } } }
```

**Cursor** (`~/.cursor/mcp.json`):
```json
{ "mcpServers": { "tixscape": { "url": "https://tixscape.com/mcp" } } }
```

## Example prompts
- "What events are coming up at Madison Square Garden?"
- "When do the Lakers play next, and what's the cheapest ticket?"
- "What's happening in Boise this month?"

## Links
- More about the server: https://tixscape.com/mcp
- Privacy policy: https://tixscape.com/policy
- Terms of service: https://tixscape.com/terms
- Support: support@tixscape.com

Publisher: Spill Productions LLC.
