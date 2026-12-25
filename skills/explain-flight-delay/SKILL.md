---
name: explain-flight-delay
description: Find out why a flight is late, or if it will be late, with Wingman. Use when the user asks why a flight is delayed, if it will leave on time, or how much longer the delay will be.
---

# Explain a flight delay

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope.

## Steps

1. Find the flight. For the user's own flight call `list_flights`, then `get_flight` with its `flt_` id. For any other flight call `get_flight_status` with the flight number and date, and go to step 4.
2. If `checked_at` is more than 15 minutes old and the user has given write access, call `refresh_flight` once.
3. Look for the cause in this order. Stop when you have a cause that explains the delay.
   - The plane: `get_inbound_aircraft`. If it lands after the planned departure, or less than about 40 minutes before it (60 for a wide-body), the flight will leave late.
   - The airports: `get_airport_delays` for the origin, then the destination. A ground stop or a ground delay program at the destination holds flights at the origin.
   - The weather: `get_airport_weather` for the same two airports. Low visibility, strong gusts and thunderstorms slow an airport down.
4. For a flight that is not in the user's account, use only the airport and weather checks.
5. If the user has a flight after this one, call `get_connection_risk` with the id of the late flight.

## Answer

Start with the new departure time in local time and the length of the delay. Then give the cause in one sentence, and say which tool result shows it. If no result shows a cause, say that the cause is not known. Do not guess.

## Rules

- A delay prediction is an estimate. Tell the user to go to the airport for the original time unless the airline has changed it.
- If the arrival is 3 hours late or more, look at `compensation` in the `get_flight` result and tell the user if it is present. The airline decides, and it does not pay for causes that it cannot control.
