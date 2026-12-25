---
name: choose-a-seat
description: Recommend seats on a tracked flight from live seat availability, legroom, the sunny side and the user's wishes. Use when the user asks which seat to take or if their seat is good.
---

# Choose a seat

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope. Seat alerts need `write`.

## Steps

1. Call `list_flights` and find the flight.
2. Call `get_seatmap` with the flight id. It returns free seats for each cabin, the best free seats, extra-legroom rows and details of the user's own seat.
3. If the user wants a window or a view, call `get_flight_extras` and read `sun_side`.
4. If the user has a connection soon after landing, prefer seats near the front.
5. Only if the user asks for an alert, call `set_seat_alert` with the seat or the type of seat they want. Call `cancel_seat_alert` when they ask to stop it.

## Answer

Recommend at most three free seats, best first, with one reason for each. If the user already has a seat, say if it is worth a change. Say that a seat can cost extra and that the user must change it with the airline. Wingman does not change the booking.

If there is no live seat data, say so. Do not guess which seats are free.
