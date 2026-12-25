---
name: meet-an-arrival
description: Tell a user when to be at the airport to meet someone who arrives on a flight, with Wingman. Use when the user collects a friend or relative, or asks when a person will land.
---

# Meet an arrival

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope. To follow a flight it also needs `write`.

## Steps

1. Find the flight:
   - The user has a Wingman share link: call `follow_shared_flight` with the link. The user then gets alerts for that flight.
   - The traveller is a Wingman friend: call `list_friends`, then `get_friend_flights`.
   - The user has a flight number: call `get_flight_status` with the number and the departure date. For an overnight flight the departure date is usually the day before the arrival.
2. Read the arrival time, terminal, gate and baggage belt. Use the `local` time, which is the clock at the arrival airport.
3. If the flight has not left yet, call `get_airport_delays` for its origin and tell the user if it can leave late.
4. Work out when the traveller will come out. After landing, allow about 15 minutes to reach the terminal. Add about 20 minutes for checked bags, and 30 to 60 minutes for passport control on an international flight.
5. Ask the user for their travel time to the airport if you do not know it, then give a time to leave.

## Answer

Give the landing time, the terminal and the time to leave home. Say which parts are your estimates. Tell the user to check again before they leave, because the landing time can change.
