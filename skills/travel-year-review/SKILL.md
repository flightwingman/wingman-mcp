---
name: travel-year-review
description: Sum up a user's year of flying with totals, records and a comparison with the year before. Use when the user asks for a year in review, travel stats, or how much they flew.
---

# Review a year of travel

Requires the Wingman MCP server at https://mcp.flightwingman.com/mcp with the `read` scope.

## Steps

1. Find the year. If the user names none, use the current year.
2. Call `get_trip_stats` with that year.
3. Call `get_trip_stats` with the year before, to compare.

## Answer

Write a short and friendly summary: flights, distance, hours in the air, countries, the most used airline or route, and the longest flight. Then give one comparison with the year before.

Say that hours are an estimate when `hours_estimated` is true. If there are fewer than two flights in the year, say that past flights can be imported from Flighty, Flightradar24 or OpenFlights as a CSV file on the Past tab.
