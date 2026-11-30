# NYC RSVPs for Claude

This repository holds the NYC RSVPs plugin for Claude. NYC RSVPs tells you exactly when reservations open at about 70 hard-to-book New York City restaurants, with booking links and reminder details.

The plugin connects Claude to the hosted NYC RSVPs MCP server at `https://www.nycrsvps.com/mcp` and adds a skill for planning a booking. See [`plugins/nyc-rsvps/README.md`](plugins/nyc-rsvps/README.md) for what the plugin does and what data it sends.

## Install

**Claude Code** (plugin: MCP server and skill):

```
/plugin marketplace add mbcrosiersamuel/nyc-rsvps-plugin
/plugin install nyc-rsvps@nyc-rsvps
```

**MCP server only:**

```
claude mcp add --transport http nyc-rsvps https://www.nycrsvps.com/mcp
```

## Layout

| Path | Contents |
| - | - |
| `.claude-plugin/marketplace.json` | Marketplace that lists the plugin |
| `plugins/nyc-rsvps/.claude-plugin/plugin.json` | Plugin manifest |
| `plugins/nyc-rsvps/.mcp.json` | Remote MCP server entry |
| `plugins/nyc-rsvps/skills/` | The `get-a-hard-to-book-table` skill |

For a new release, raise `version` in `plugins/nyc-rsvps/.claude-plugin/plugin.json`.

## Links

[nycrsvps.com](https://www.nycrsvps.com) · [Privacy](https://www.nycrsvps.com/privacy) · [Terms](https://www.nycrsvps.com/tos) · [Support](https://www.nycrsvps.com/support)

## License

[MIT](LICENSE)
