---
name: prepare-for-flight
description: Give a traveller one short briefing before a flight, with when to leave, terminal, weather, security, documents and risks. Use when the user asks to get ready for a flight, for a briefing, or what they need to know before a trip.
---

# Prepare for a flight

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope.

## Steps

1. Call `get_trip_brief`. Pass the flight the user named, or no flight for the next departure. It returns the flight and its connections, what needs attention, the leave-home plan, the security wait and the airport conditions.
2. Call `get_flight_extras` for lounges, Wi-Fi, arrival weather and turbulence.
3. If the flight departs in the next 24 hours and the brief shows a delay or a risk, call `get_inbound_aircraft`.
4. For an international trip, call `list_trip_documents`. Compare the expiry date of each document with the travel date.

## Answer

Give the briefing in this order, and leave out a line when there is no data:

- When to leave and the departure time, in the local time of the airport
- Terminal, gate and seat
- Anything that is wrong or can go wrong
- Security wait, lounge and Wi-Fi
- Weather at the destination
- Documents that are saved, and documents that expire before the trip

Do not say that the user needs no visa or permit. Wingman knows only the saved documents. Tell the user to check the entry rules on the official site of the country.
