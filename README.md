# Map2Minecraft MCP server

Turn any real place into a playable Minecraft world from a chat assistant.

[Map2Minecraft](https://map2minecraft.com) builds a city, a neighbourhood, an address, a school or a landmark as a Minecraft world from OpenStreetMap buildings, streets, land use and terrain. Java and Bedrock editions, no mods.

This is a hosted remote MCP server. There is nothing to install and no API key.

- **Endpoint:** `https://map2minecraft.com/mcp` (Streamable HTTP)
- **Auth:** none
- **Guide:** https://map2minecraft.com/agents
- **Official MCP Registry name:** `com.map2minecraft/map2minecraft`
- **Server card:** https://map2minecraft.com/mcp/server-card

## Glama listing

[![Map2Minecraft MCP connector](https://glama.ai/mcp/connectors/com.map2minecraft/map2minecraft/badges/score.svg)](https://glama.ai/mcp/connectors/com.map2minecraft/map2minecraft)

On the Glama listing you can browse the tools and try the server online before connecting it.

## Connect

Claude Code:

```
claude mcp add --transport http map2minecraft https://map2minecraft.com/mcp
```

Clients that take a JSON config (Cursor, Windsurf, VS Code and others):

```json
{
  "mcpServers": {
    "map2minecraft": { "url": "https://map2minecraft.com/mcp" }
  }
}
```

Claude and ChatGPT: add a custom connector with the endpoint address above.

## Tools

| Tool | What it does |
|---|---|
| `search_places` | Find a city, address or landmark and get its coordinates |
| `get_pricing` | Current prices, sizes, editions and limits |
| `create_world_preview` | Start a free build of a place (up to 24.5 km², Java or Bedrock) |
| `get_world_status` | Build progress, a picture of the generated world, and its price |
| `create_checkout_link` | A Stripe Checkout link for that exact world |
| `get_download` | The download page once the world is paid for |

## How buying works

Building and previewing are free. When the person wants the world, the assistant returns a Stripe Checkout link and the person pays on Stripe. No card details pass through the assistant. An unpaid build is kept for about 30 minutes.

## Example prompts

- "Build my neighbourhood in Minecraft. I live near Churchill Downs in Louisville."
- "Make a Bedrock world of central Paris and show me what it looks like."
- "How much is a Minecraft world of downtown Austin?"

## Support

https://map2minecraft.com/contact
