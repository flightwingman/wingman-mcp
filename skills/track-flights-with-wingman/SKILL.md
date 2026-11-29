---
name: track-flights-with-wingman
description: Track a user's flights with the Wingman MCP server. Use when the user asks about flight status, delays, gates, inbound aircraft, or wants to add a flight to their trips.
---

# Track flights with Wingman

Wingman is a flight tracker with a remote MCP server at https://mcp.flightwingman.com/mcp. The user must connect it first (see the connect-wingman-mcp skill).

## Steps

1. Call `list_flights` to see the user's upcoming flights.
2. For one flight, call `get_flight` with its `flt_` id. It returns status, gate, terminal, delay, aircraft, timeline and a leave-by time.
3. To check a flight the user has not saved, call `get_flight_status` with the flight number and date.
4. To add a flight, call `add_flight` with the flight number (for example `BA117`) and a local departure date. This needs the `write` scope.
5. To explain a delay, call `get_inbound_aircraft`. A late inbound plane is the most common cause.
6. For airport-wide problems, call `get_airport_delays` with an IATA code.

## Rules

- Quote times, gates and delays from the tool results and say when the data was last updated.
- Delay predictions are estimates. Tell the user to confirm with the airline.
- Ask before calling `remove_flight`.
- Do not invent flight data.
