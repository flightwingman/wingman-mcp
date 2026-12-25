---
name: track-flights-with-wingman
description: Track a user's flights with the Wingman MCP server. Use when the user asks about flight status, delays, gates, inbound aircraft, or wants to add a flight to their trips.
---

# Track flights with Wingman

Wingman is a flight tracker with a remote MCP server at https://mcp.flightwingman.com/mcp. The user must connect it first (see the connect-wingman-mcp skill).

## Steps

1. For the next trip or the travel day, call `get_trip_brief`. It returns the connected flights, what needs attention, delays, weather and when to leave in one call.
2. Call `list_flights` to see the user's upcoming flights. For past flights, pass `scope: past`, and filter by `airline`, `airport` or `year`. `total` is the number of flights that match.
3. For one flight, call `get_flight` with its `flt_` id. It returns status, gate, terminal, delay, aircraft, timeline and a leave-by time.
4. To check a flight the user has not saved, call `get_flight_status` with the flight number and date.
5. To add a flight, call `add_flight` with the flight number (for example `BA117`) and a local departure date. This needs the `write` scope.
6. To explain a delay, use the explain-flight-delay skill.
7. For airport-wide problems, call `get_airport_delays` with an IATA code.

## Rules

- Quote times, gates and delays from the tool results. Use the `local` times, and say when the status was last checked (`checked_at`).
- Delay predictions are estimates. Tell the user to confirm with the airline.
- Ask before calling `remove_flight`.
- Do not invent flight data.
