# MCP Client Setup (Claude Desktop, Claude Code, Cursor)

Add `okf-wiki-mcp` to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "okf-wiki": {
      "command": "npx",
      "args": [
        "-y",
        "okf-wiki-mcp",
        "--vault",
        "/Users/you/Documents/Meetings",
        "--serve"
      ]
    }
  }
}
```

## Security Model

- Strictly **read-only** filesystem access scoped inside `--vault`.
- Supports both newline-delimited JSON-RPC 2.0 and `Content-Length` stdio framing.
- Zero outbound HTTP requests, zero telemetry, zero API keys required.

## Related Repositories

- [`okf-wiki-mcp` Source (MIT)](https://github.com/onemira-space/okf-wiki-mcp)
- [`transcript-to-okf` Offline Transcript Converter](https://github.com/onemira-space/transcript-to-okf)
- [`okf-markdown` Schema Validator & Link Graph CLI](https://github.com/onemira-space/okf-markdown)
