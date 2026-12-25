---
name: handle-flight-disruption
description: Help a traveller whose flight is delayed, cancelled or diverted. Finds the cause, the effect on the next flight, possible compensation and the next steps. Use when the user says a flight is late or cancelled, or asks about their rights.
---

# Handle a flight disruption

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope. `refresh_flight` needs `write`.

## Steps

1. Call `list_flights` and find the flight. Call `refresh_flight` if the data is more than 10 minutes old.
2. Call `get_flight` for the new times and the event timeline.
3. Find the cause. Call `get_inbound_aircraft`, then `get_airport_delays` for the origin and the destination.
4. If another flight follows, call `get_connection_risk`.
5. Call `get_flight_extras` for compensation (EU261, UK261 or APPR) and the airline contact.

## Answer

1. State what changed, with the old and the new time.
2. State the cause only if the data shows it. If not, say that the cause is not known.
3. Say what happens to the next flight.
4. Give the next step. For a cancellation or a missed connection, the user must contact the airline first, because the airline must rebook the ticket.
5. If Wingman shows possible compensation, give the rule and the amount. Say that it is an estimate, and that the airline does not pay for causes outside its control, such as weather.

Tell the user to keep receipts and boarding passes. Do not promise a refund, a seat or a payment.
