# Wingman MCP server

Wingman is a flight tracker that your AI assistant can use. Ask Claude, ChatGPT, Cursor or any MCP client "Is my flight delayed?", "Add BA117 on 3 December" or "Will I make my connection in Frankfurt?" and it answers from live flight data.

The same account works in the [web app](https://flightwingman.com) and every connected AI client. An iPhone app is coming soon and will use the same account. Add a flight in one place and it shows in all of them.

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

### Read tools

| Tool | What it does |
|---|---|
| `list_flights` | List the user's tracked flights with status, gates and delays. Filter by airline, airport or year. total is the number of flights that match, which can be more than the number returned: use offset for the next page. For counts and distances over a whole history, use get_trip_stats. |
| `get_flight` | Get one tracked flight with status, times, gates, aircraft, inbound aircraft, connection risk and its event timeline. |
| `get_flight_status` | Look up live status for any flight by flight number and date without saving it to the user's account. |
| `get_inbound_aircraft` | Show where the plane for a tracked flight is coming from and whether it has landed. Empty when the data is unavailable. |
| `get_connection_risk` | Check whether a tracked flight leaves enough time to make the user's next connecting flight (ok 60+ min, tight 30-59, at_risk under 30). |
| `get_trip_stats` | Lifetime or per-year flying stats: flights, miles, hours, airports, countries, airlines, longest flight and top routes. |
| `get_flight_extras` | Extras for a tracked flight: in-flight WiFi, lounges, security wait, arrival weather, turbulence on the route, sun side, airline contacts, on-time history for the flight number, delays on the departure board, delay compensation (EU261, UK261, APPR), a leave-home plan, fast-track lanes, lounge crowd levels, your booked seat, points the flight earns (BA, AA, Flying Blue), the seat alert, seat map link and an award search link. |
| `get_seatmap` | Live seat availability for a tracked flight: seats free and taken per cabin, best available seats, extra-legroom rows and a seat map link. |
| `get_airport_delays` | Current delays at an airport: ground stops, ground delay programs, closures and average arrival and departure delays. Ground stops and programs cover US airports only (FAA and FlightQueue data). For major airports elsewhere it gives the share of recent departures that were delayed or cancelled. |
| `search_airports` | Find airports by IATA code, city, airport name or country. |
| `get_calendar_feed` | Get the private iCalendar subscription URL that shows all of the user's upcoming flights in Apple Calendar, Google Calendar or Outlook. |
| `list_favorite_airports` | List the user's favourite airports. Wingman sends an alert when one of them has a ground stop or ground delay program. |
| `get_notification_preferences` | Show which alert kinds push to the user's phone. Kinds: pushback, takeoff, landing, gate_arrival, gate_change, terminal_change, delay, cancel, diverted, baggage, departure_soon, inbound_aircraft, connection, arriving_soon, check_in, leave_by. All are on by default. |
| `list_followed_flights` | List the shared flights the user follows, with live status and times. |
| `list_followed_planes` | List the aircraft the user follows, with live status and the next known flight. |
| `list_friends` | List the user's friends with their alert level and whether they share flights. Also returns the user's invite link and when the user and a friend are on the same flight or at the same airport. |
| `get_friend_flights` | List a friend's upcoming flights (read-only). Get friend_id from list_friends. Works only when the friend shares flights. |
| `list_trip_documents` | List arrival cards, visas and travel authorisations found in the user's trip emails. Pass country (ISO code such as TH) to filter. |
| `travel_status` | The one flight that matters now: in the air, boarding soon, next departure within 48 hours, or landed within 3 hours. Returns one line and the flight. |
| `route_flights` | The user's own past and upcoming flights on one route, plus Wingman airport pages for its two ends. |
| `security_wait` | Current security wait at an airport from FlightQueue predictions. Says so when there is no current reading. No sign-in needed. |
| `wifi_check` | Whether a flight likely has in-flight Wi-Fi, from SeatWiFi fleet data. Answers yes, likely, not likely or no, with a reason, confidence and the percentage chance of Starlink. Predictions, not live readings. No sign-in needed. |
| `get_airport_weather` | Current METAR conditions and the TAF forecast for an airport, by IATA or ICAO code (aviationweather.gov). |
| `get_trip_brief` | Everything that matters for the user's next trip in one call: each flight with its connections, what needs attention, when to leave, the security wait, and delays and weather at each airport. Use it for "how does my trip look", "am I on time" or a travel-day check, in place of separate status, delay and weather calls. Starts at the current or next flight, or at the flight you pass. |
| `list_skills` | List Wingman's skills: short step-by-step guides for jobs that need more than one tool, such as planning a travel day or handling a cancelled flight. Read one with get_skill. No sign-in needed. |
| `get_skill` | Return the SKILL.md text of one Wingman skill by name. Names come from list_skills. No sign-in needed. |

### Write tools

| Tool | What it does |
|---|---|
| `share_flight` | Get a public link to a live status page for a tracked flight. Anyone with the link can see its status. Use rotate: true to replace the link. |
| `add_flight` | Start tracking a flight by flight number and local departure date. Adding the same flight again returns the existing one. For a flight more than 2 days in the past, also pass origin and destination: it is saved as travel history. |
| `import_flights_from_text` | Paste booking confirmation or itinerary text. Wingman finds each flight and starts tracking it. |
| `import_flights_from_csv` | Import flights from a CSV file or a calendar (.ics) file. Use it for exports from Flighty, myFlightradar24, OpenFlights, byAir, JetLovers and TripIt, and for a spreadsheet with a header row (Date, Flight number, From, To). Past flights are stored as history without flight-data lookups. Future flights are tracked. Duplicates are skipped. Max 2 MB and 5,000 rows. |
| `update_flight` | Set the seat, cabin, booking reference, passenger name or notes on a tracked flight. |
| `remove_flight` | Stop tracking a flight and delete it from the user's account. Ask the user first. |
| `refresh_flight` | Fetch the latest status for a tracked flight now. Limited to once every two minutes per flight. |
| `set_favorite_airports` | Replace the user's favourite airports with a list of IATA codes. |
| `set_notification_preferences` | Turn flight alert kinds on or off. Pass only the kinds to change, as a map of kind to true or false. Kinds: pushback, takeoff, landing, gate_arrival, gate_change, terminal_change, delay, cancel, diverted, baggage, departure_soon, inbound_aircraft, connection, arriving_soon, check_in, leave_by. |
| `follow_shared_flight` | Follow a flight someone shared with you (a /s/ link or its token). You get takeoff, landing and cancellation alerts. Up to 10 followers per flight. |
| `unfollow_flight` | Stop following a shared flight. Pass its share link or token. |
| `rotate_friend_invite` | Replace the user's friend invite link. The old link stops working at once. Ask the user first. |
| `remove_trip_document` | Delete one trip document (arrival card, visa or travel authorisation) from the user's account. Ask the user first. |
| `follow_plane` | Follow an aircraft by its registration (tail number such as N12345 or G-EUUU). Returns its live status and next known flight, and sends an alert when it departs or lands. Part of Wingman Pro. |
| `unfollow_plane` | Stop following an aircraft. Get plane_id from list_followed_planes. |
| `import_boarding_pass` | Add or update flights from an IATA boarding pass barcode string (the text under the barcode, format M). Sets the seat, booking reference and passenger name on each leg. |
| `set_seat_alert` | Tell the user when a seat they want opens on a tracked flight that leaves in the next 60 days. A flight has one alert: a new one replaces the old one. It does not change the user's seat. |
| `cancel_seat_alert` | Stop the active seat alert on a tracked flight. |

Read tools need the `read` scope. Tools that change data need `write`, which you approve on the consent screen.

In clients that support MCP Apps (Claude, ChatGPT and others), results show as interactive widgets: a flight card, a departures board, airport status, a seat map and trip stats. Other clients get the same data as text.

## Agent skills

The [`skills/`](skills) folder has agent skills for common tasks. They are also served from https://flightwingman.com/.well-known/agent-skills/index.json.

- [`check-connection-risk`](skills/check-connection-risk/SKILL.md): Tell a traveller whether they will make a connecting flight, using Wingman connection risk, inbound aircraft and airport delay data. Use when the user asks about a tight layover or a missed connection.
- [`choose-a-seat`](skills/choose-a-seat/SKILL.md): Recommend seats on a tracked flight from live seat availability, legroom, the sunny side and the user's wishes. Use when the user asks which seat to take or if their seat is good.
- [`connect-wingman-mcp`](skills/connect-wingman-mcp/SKILL.md): Connect an AI assistant to the Wingman remote MCP server. Use when the user wants to set up Wingman in Claude, ChatGPT, Cursor or Claude Code, or when an agent needs to authenticate to Wingman.
- [`explain-flight-delay`](skills/explain-flight-delay/SKILL.md): Find out why a flight is late, or if it will be late, with Wingman. Use when the user asks why a flight is delayed, if it will leave on time, or how much longer the delay will be.
- [`handle-flight-disruption`](skills/handle-flight-disruption/SKILL.md): Help a traveller whose flight is delayed, cancelled or diverted. Finds the cause, the effect on the next flight, possible compensation and the next steps. Use when the user says a flight is late or cancelled, or asks about their rights.
- [`import-flight-history`](skills/import-flight-history/SKILL.md): Move a user's past and future flights into Wingman from another app, a spreadsheet, a booking email or a boarding pass. Use when the user wants to import flights, switch from another flight tracker, or add a full booking at once.
- [`meet-an-arrival`](skills/meet-an-arrival/SKILL.md): Tell a user when to be at the airport to meet someone who arrives on a flight, with Wingman. Use when the user collects a friend or relative, or asks when a person will land.
- [`prepare-for-flight`](skills/prepare-for-flight/SKILL.md): Give a traveller one short briefing before a flight, with when to leave, terminal, weather, security, documents and risks. Use when the user asks to get ready for a flight, for a briefing, or what they need to know before a trip.
- [`set-up-wingman`](skills/set-up-wingman/SKILL.md): Set up Wingman for a new user. Adds their next flights, brings in their history, and sets home airports and alerts. Use when the user has just connected Wingman, asks what it can do, or has no flights in it.
- [`track-flights-with-wingman`](skills/track-flights-with-wingman/SKILL.md): Track a user's flights with the Wingman MCP server. Use when the user asks about flight status, delays, gates, inbound aircraft, or wants to add a flight to their trips.
- [`travel-year-review`](skills/travel-year-review/SKILL.md): Sum up a user's year of flying with totals, records and a comparison with the year before. Use when the user asks for a year in review, travel stats, or how much they flew.

## Discovery

- MCP server card: https://flightwingman.com/.well-known/mcp.json
- OAuth protected resource metadata: https://mcp.flightwingman.com/.well-known/oauth-protected-resource/mcp
- OAuth authorization server metadata: https://flightwingman.com/.well-known/oauth-authorization-server
- OpenAPI for the REST API: https://flightwingman.com/openapi.json
- `llms.txt`: https://flightwingman.com/llms.txt

## Data credits

Airport time zones: © [OpenFlights](https://openflights.org/data.php) contributors, licensed under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
