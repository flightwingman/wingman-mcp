---
name: connect-wingman-mcp
description: Connect an AI assistant to the Wingman remote MCP server. Use when the user wants to set up Wingman in Claude, ChatGPT, Cursor or Claude Code, or when an agent needs to authenticate to Wingman.
---

# Connect Wingman MCP

Server URL: `https://mcp.flightwingman.com/mcp` (Streamable HTTP, OAuth 2.1 with PKCE, no API key).

## Claude

Settings, Connectors, Add custom connector. Paste the URL, then connect and approve access.

## Claude Code

```
claude mcp add --transport http wingman https://mcp.flightwingman.com/mcp
```

## ChatGPT

Settings, Apps and Connectors, turn on Developer mode, create a connector, paste the URL and choose OAuth.

## Cursor

Add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "wingman": { "url": "https://mcp.flightwingman.com/mcp" } } }
```

## Agents and custom clients

Discover the authorization server from `https://mcp.flightwingman.com/.well-known/oauth-protected-resource/mcp`. Register with `POST https://flightwingman.com/oauth/register`, use PKCE (S256) and request `read` first. Ask for `write` only to add or change flights. Full guide: https://flightwingman.com/auth.md

Users can revoke access at https://flightwingman.com/connect.
