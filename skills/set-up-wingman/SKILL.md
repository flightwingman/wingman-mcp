---
name: set-up-wingman
description: Set up Wingman for a new user. Adds their next flights, brings in their history, and sets home airports and alerts. Use when the user has just connected Wingman, asks what it can do, or has no flights in it.
---

# Set up Wingman

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` and `write` scopes. To connect it, see the connect-wingman-mcp skill.

## Steps

Do one step at a time. Skip a step that the user does not want.

1. Call `list_flights`. If there are flights already, show them and go to step 3.
2. Ask for the next trip. The user can give a flight number and date for `add_flight`, or paste a booking confirmation for `import_flights_from_text`.
3. Call `get_trip_brief` and show the user what Wingman knows about that trip.
4. Ask for the airports that the user flies from most, and save them with `set_favorite_airports`.
5. Call `get_notification_preferences`, say which alerts are on, and change them with `set_notification_preferences` if the user asks.
6. Ask if the user has a flight history in another app. If yes, use the import-flight-history skill.

## Finish

Give three things that the user can ask next, made from their own trip. For example, "Will I make my connection in Chicago?" or "When do I leave for the airport on Friday?"

## Rules

- Do not turn off an alert that the user did not mention.
- If a tool says that a feature is part of a paid plan, say so once and continue with the next step.
