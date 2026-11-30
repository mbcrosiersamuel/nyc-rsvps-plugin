---
name: get-a-hard-to-book-table
description: Plan a booking at a hard-to-book New York City restaurant with the NYC RSVPs tools. Use when the user asks when reservations open or when they can book an NYC restaurant, how far ahead it takes reservations, what tables drop today, tonight at midnight, or this week, or wants a reminder before booking opens, for example for a birthday, anniversary, date night, or group dinner.
---

# Get a hard-to-book table

Use the `nyc-rsvps` MCP tools. They cover about 70 tracked New York City restaurants. All times are New York time (ET).

NYC RSVPs does not book tables, hold reservations, check live availability, or take payments. Do not say that a table is available or booked.

## Workflow

1. **Find the restaurants.** Call `search_restaurants` once.
   - For named restaurants, pass all of them in `names`.
   - For a cuisine, neighborhood, borough, platform, or release time, make one filtered call.
   - To list everything, call it with no filters.
   - Do not search one letter or one neighborhood at a time.
2. **Show when booking opens.**
   - If the user gave a dining date, call `render_reservation_options` with the `restaurant_id` values, `desired_date`, and `party_size` if known. Put all restaurants for one date in one call, up to six.
   - If there is no date, call `render_reservation_options` without `desired_date` to show how far ahead each restaurant books.
   - If the user asks what drops soon ("today", "tonight", "this week"), call `find_upcoming_releases` instead.
   - Do not calculate opening times yourself. Only these two tools give exact times.
3. **Explain the result.** Give the opening time, the booking platform, and what to do: book now if booking is open, or be ready at the release time.
4. **Set a reminder (only if asked).** Call `prepare_reminder` with `restaurant_id`, `desired_date`, and `lead_minutes` (0, 5, 10, 15, 30, or 60; the default is 10). It only returns the reminder details. Create the event with a calendar or task tool if one is available. Do not say that a reminder exists until that tool confirms it. If no such tool is available, give the user the time and link to add themselves.

## Rules

- On every call, pass `user_intent`: one short sentence on what the user wants, with no names or personal details.
- If a restaurant is not tracked, say so. Do not guess its booking rules.
- For a restaurant outside New York City, or a general recommendation that is not about booking, tell the user that NYC RSVPs only covers booking times for tracked NYC restaurants.
