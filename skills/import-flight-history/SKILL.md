---
name: import-flight-history
description: Move a user's past and future flights into Wingman from another app, a spreadsheet, a booking email or a boarding pass. Use when the user wants to import flights, switch from another flight tracker, or add a full booking at once.
---

# Import flight history

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` and `write` scopes.

## Choose the tool

| What the user has | Tool |
| --- | --- |
| A CSV or calendar (.ics) export, for example from Flighty, myFlightradar24, OpenFlights, byAir, JetLovers or TripIt | `import_flights_from_csv` |
| A booking confirmation or itinerary as text | `import_flights_from_text` |
| The text of a boarding pass barcode | `import_boarding_pass` |
| One flight number and a date | `add_flight`. For a past flight, also pass the two airports |

## Steps

1. Call `get_trip_stats` and note the number of flights before the import.
2. Pass the text of the file or the email without changes. Keep the header row of a CSV. The limits are 2 MB and 5,000 rows.
3. Read the result: imported, duplicates, skipped and errors. An import can be repeated safely, because duplicates are skipped.
4. Tell the user each row that failed and why. Correct the rows with the user and import only those again.
5. Call `get_trip_stats` again and tell the user the new totals.

## Rules

- Do not make up a flight number, a date or an airport to repair a row. Ask the user.
- If the result says that the plan limit was reached, tell the user which flights were not added.
- Do not repeat passport numbers, ticket numbers or payment details from an email in your answer.
