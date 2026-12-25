---
name: check-connection-risk
description: Tell a traveller whether they will make a connecting flight, using Wingman connection risk, inbound aircraft and airport delay data. Use when the user asks about a tight layover or a missed connection.
---

# Check connection risk

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope.

## Steps

1. Call `get_trip_brief`. It shows the connected flights, the connections that need attention, and the delays and weather at each airport. If the user asks about a later trip, pass the id of its first flight from `list_flights`.
2. Call `get_connection_risk` with the id of the first flight. The level is `ok` (60 minutes or more), `tight` (30 to 59) or `at_risk` (under 30), with the minutes of buffer. `connection_timeline`, when present, adds the walk, security and passport control, and its verdict is the better guide.
3. If the level is `tight` or `at_risk`, call `get_inbound_aircraft` for both flights. A late plane for the second flight can save the connection.
4. Call `get_flight_extras` on the second flight for gate walking context, security wait and lounges when available.

## Answer

State the buffer in minutes, the level, and the main cause of any delay. Suggest practical steps such as moving to the front of the cabin or checking the next gate. Remind the user that estimates can change and that the airline has the final word.
