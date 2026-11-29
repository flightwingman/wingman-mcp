---
name: check-connection-risk
description: Tell a traveller whether they will make a connecting flight, using Wingman connection risk, inbound aircraft and airport delay data. Use when the user asks about a tight layover or a missed connection.
---

# Check connection risk

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope.

## Steps

1. Call `list_flights` and find the two back-to-back flights.
2. Call `get_connection_risk` with the id of the first flight. The level is `ok` (60 minutes or more), `tight` (30 to 59) or `at_risk` (under 30), with the minutes of buffer.
3. If the level is `tight` or `at_risk`, call `get_inbound_aircraft` for both flights and `get_airport_delays` for the connecting airport.
4. Call `get_flight_extras` on the second flight for gate walking context, security wait and lounges when available.

## Answer

State the buffer in minutes, the level, and the main cause of any delay. Suggest practical steps such as moving to the front of the cabin or checking the next gate. Remind the user that estimates can change and that the airline has the final word.
