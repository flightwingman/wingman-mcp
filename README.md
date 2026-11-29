# Wingman MCP server

Wingman is a flight tracker that your AI assistant can use. Ask Claude, ChatGPT, Cursor or any MCP client "Is my flight delayed?", "Add BA117 on 3 December" or "Will I make my connection in Frankfurt?" and it answers from live flight data.

The same account works in the [web app](https://flightwingman.com), the iOS app and every connected AI client. Add a flight in one place and it shows in all of them.

- **Server URL:** `https://mcp.flightwingman.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration. You sign in to Wingman and approve access. There is no API key to copy.
- **Price:** free
- **Docs:** https://flightwingman.com/mcp

This repository holds the public server metadata, setup notes and agent skills. The service itself is hosted at flightwingman.com.

## Connect

### Claude (web, desktop and mobile)
1. Open **Settings → Connectors → Add custom connector**.
2. Name it `Wingman` and paste `https://mcp.flightwingman.com/mcp`.
3. Select **Connect**, sign in to Wingman and approve access.

### Claude Code
```sh
claude mcp add --transport http wingman https://mcp.flightwingman.com/mcp
```

### ChatGPT
Open **Settings → Apps & Connectors**, turn on developer mode if your plan needs it, then add a connector with the URL above.

### Cursor
Add this to `~/.cursor/mcp.json` and sign in when Cursor prompts:
```json
{
  "mcpServers": {
    "wingman": { "url": "https://mcp.flightwingman.com/mcp" }
  }
}
```

### Other clients
Any client that supports remote MCP servers with OAuth works. For a client that only supports local stdio servers:
```sh
npx mcp-remote https://mcp.flightwingman.com/mcp
```

Setup pages for more clients: https://flightwingman.com/mcp

## Tools

| Tool | What it does |
|---|---|
| `list_flights` | List tracked flights with live status, gates and delays (upcoming or past). |
| `get_flight` | One tracked flight with status, times, gates, aircraft, inbound aircraft, connection risk and its event timeline. |
| `get_flight_status` | Live status for any flight by number and date, without saving it. |
| `add_flight` | Start tracking a flight by flight number and local departure date. |
| `import_flights_from_text` | Paste a booking confirmation or itinerary; Wingman finds each flight and tracks it. |
| `update_flight` | Set the seat, booking reference or notes on a tracked flight. |
| `remove_flight` | Stop tracking a flight. |
| `refresh_flight` | Fetch the latest status now (at most once every two minutes per flight). |
| `get_inbound_aircraft` | Where the plane for a flight is coming from and whether it has landed. |
| `get_connection_risk` | Whether a flight leaves enough time for the next connection (ok, tight, at risk). |
| `get_flight_extras` | In-flight WiFi, lounges, security wait, seat map link and award search link. |
| `get_seatmap` | Live seat availability, best free seats and extra-legroom rows. |
| `get_airport_delays` | Ground stops, ground delay programs, closures and average delays at an airport. |
| `search_airports` | Find airports by IATA code, city, name or country. |
| `get_trip_stats` | Flights, miles, hours, airports, countries, airlines and top routes. |
| `share_flight` | A public live-status link for a flight. |
| `get_calendar_feed` | A private calendar subscription URL for all upcoming flights. |
| `list_favorite_airports` | Airports that send an alert on a ground stop or delay program. |
| `set_favorite_airports` | Replace the favourite airports list. |

Read tools need the `read` scope. Tools that change data need `write`, which you approve on the consent screen.

In clients that support MCP Apps (Claude, ChatGPT and others), results show as interactive widgets: a flight card, a departures board, airport status, a seat map and trip stats. Other clients get the same data as text.

## Agent skills

The [`skills/`](skills) folder has agent skills for common tasks. They are also served from https://flightwingman.com/.well-known/agent-skills/index.json.

## Discovery

- MCP server card: https://flightwingman.com/.well-known/mcp.json
- OAuth protected resource metadata: https://mcp.flightwingman.com/.well-known/oauth-protected-resource/mcp
- OAuth authorization server metadata: https://flightwingman.com/.well-known/oauth-authorization-server
- OpenAPI for the REST API: https://flightwingman.com/openapi.json
- `llms.txt`: https://flightwingman.com/llms.txt
