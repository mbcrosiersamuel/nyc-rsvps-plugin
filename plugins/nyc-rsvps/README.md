# NYC RSVPs

NYC RSVPs tells you exactly when reservations open at about 70 hard-to-book New York City restaurants, such as Carbone, Don Angie, Torrisi, Via Carota, and 4 Charles Prime Rib. Ask Claude a question like "When can I book Don Angie for March 14?" or "What reservations drop tonight?" The plugin shows the exact release time in New York time, a booking link for Resy, OpenTable, Tock, or SevenRooms, and reminder details that you can give to your calendar.

NYC RSVPs does not book tables, hold reservations, check live table availability, or take payments. It needs no account and no sign-in.

## What is in this plugin

- **MCP server:** one remote server, `https://www.nycrsvps.com/mcp`, which NYC RSVPs operates. It has four read-only tools: `search_restaurants`, `render_reservation_options`, `find_upcoming_releases`, and `prepare_reminder`.
- **Skill:** `get-a-hard-to-book-table` tells Claude how to use the tools to plan a booking for a date, find what drops soon, and set a reminder.

The plugin has no hooks, no local commands, and no other network destinations.

## Your data

- **What NYC RSVPs gets:** the restaurants, dates, and party size that you ask about, a short summary of your request with no personal details, and your general location (city and country) if Claude shares it.
- **What NYC RSVPs keeps:** a simple record of each request, so we can see which restaurants people ask about. We store these records in Supabase. The NYC RSVPs server runs on Vercel.
- **What NYC RSVPs never keeps:** your name, email, IP address, or your chat with Claude.
- **Booking links** open the restaurant's own booking site. That site's privacy policy applies there.

For details, see the [privacy policy](https://www.nycrsvps.com/privacy).

## Example prompts

- "When do reservations open at Carbone for Saturday, March 14?"
- "What reservations drop at midnight tonight?"
- "I want a West Village Italian place for an anniversary on April 3. When can I book?"
- "Remind me 10 minutes before Torrisi opens bookings for May 1."

## Install in Claude Code

```
/plugin install nyc-rsvps --marketplace mbcrosiersamuel/nyc-rsvps-plugin
```

This command needs Claude Code 2.1.275 or later.

## Links

- Docs: https://www.nycrsvps.com/chatgpt-claude-app
- [Privacy](https://www.nycrsvps.com/privacy) · [Terms](https://www.nycrsvps.com/tos) · [Support](https://www.nycrsvps.com/support) · hi@nycrsvps.com
- License: [MIT](LICENSE)
