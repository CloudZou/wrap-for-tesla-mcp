# Wrap for Tesla — MCP server

A hosted remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants find digital wraps for the Tesla Paint Shop (the picture on the car's screen, not vinyl).

- **Endpoint:** `https://wrapfortesla.com/mcp` (Streamable HTTP, no sign-in, read-only)
- **Website:** [wrapfortesla.com](https://wrapfortesla.com)
- **Registry name:** `com.wrapfortesla/wraps` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=wrapfortesla)
- **Server card:** `https://wrapfortesla.com/mcp/server-card`

Not affiliated with, endorsed by or sponsored by Tesla, Inc. Tesla and its model names are trademarks of Tesla, Inc.

## Tools

| Tool | What it does | Inputs |
| --- | --- | --- |
| `search_wraps` | Search the public gallery of 200 free wraps. Returns titles, prices, preview images and page links. | `query` (words about the look, English), `model` (a model line like `model-y` or an exact version like `model-y-2025-premium`), `style` (`racing`, `camo`, `nature`, `retro`, `abstract`, `other`), `limit` (1–20) — all optional |
| `get_wrap` | Details of one wrap: the exact car it fits, price, preview picture, page with 3D view and PNG download, upload steps. | `slug` |
| `get_wrap_template` | Template size, panel orientation and template link for a Tesla model, plus the file rules and how to load a wrap with the Tesla app or a USB drive. | `model` |

Every wrap is free to download. Each model year has its own outline, so ask which car the owner has before recommending a wrap.

## Connect

**Claude, ChatGPT and other clients that take a custom connector:** add `https://wrapfortesla.com/mcp` as a remote MCP server (Streamable HTTP, no authentication).

**Claude Code, Cursor and other JSON-configured clients:**

```json
{
  "mcpServers": {
    "wrap-for-tesla": {
      "type": "http",
      "url": "https://wrapfortesla.com/mcp"
    }
  }
}
```

## Example prompts

- "Find a dark green racing wrap for a 2024 Model 3."
- "What size template does a Cybertruck wrap use?"
- "How do I load a wrap PNG into my Tesla?"

## Notes

- Read-only and anonymous. No cookies, no account, no credits are spent.
- Rate limit: 30 requests per minute per IP address.
- Search works best in English.

## License

MIT (this repository's documentation and metadata). The website, gallery artwork and trademarks belong to their respective owners.
