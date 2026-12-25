# okf-wiki-mcp

[![okf-wiki-mcp MCP server](https://glama.ai/mcp/servers/onemira-space/okf-wiki-mcp/badges/score.svg)](https://glama.ai/mcp/servers/onemira-space/okf-wiki-mcp) [![As seen on Open Source Alternatives](https://www.opensourcealternatives.to/badge-osa.svg)](https://www.opensourcealternatives.to)

Zero-dependency, 100% offline **Model Context Protocol (`MCP` JSON-RPC 2.0)** stdio server and CLI for querying local **Open Knowledge Format (`OKF v0.2`)** and **Obsidian Markdown** meeting-notes vaults inside **Claude Desktop**, **Claude Code**, **Cursor**, and **Windsurf**.

- **Zero npm runtime dependencies** — pure Node.js `>=18` standard library (`node:fs`, `node:path`), single-file auditable core (`src/index.mjs`).
- **100% Local & Zero Cloud** — reads `.md` transcripts, YAML frontmatter, `[[wiki-links]]`, and `- [ ]` action items directly from disk with zero external network calls.
- **Unicode / CJK & macOS NFD-safe** — normalizes macOS APFS NFD filenames against NFC `[[wiki-links]]`, and extracts Unicode/Hangul/CJK `@owner` assignments and inline speaker labels cleanly.
- **Works with any local Markdown vault** - Obsidian vaults, transcripts migrated via [`transcript-to-okf`](https://github.com/onemira-space/transcript-to-okf) from Otter/Zoom/Teams/SRT/VTT, or any plain-text Markdown meeting notes folder.

---

## Install & Run Instantly

### Via `npx` (Zero Global Install)
```bash
npx -y okf-wiki-mcp --vault ~/Documents/Meetings stats
```

### Via Homebrew (`macOS` & `Linux`)
```bash
brew tap onemira-space/tap https://github.com/onemira-space/homebrew-tap
brew install okf-wiki-mcp
okf-wiki-mcp --vault ~/Documents/Meetings stats
```

---

## Connect to Claude Desktop, Claude Code & Cursor (`mcpServers`)

Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "okf-wiki": {
      "command": "npx",
      "args": ["-y", "okf-wiki-mcp", "--vault", "/Users/you/Documents/Meetings", "--serve"]
    }
  }
}
```

### Provided MCP Tools (`tools/list`)
| Tool | Description |
| :--- | :--- |
| `okf_search_meetings` | Search `.md` transcripts and notes by keyword, `speaker`, `tag`, and ISO `fromDate`/`toDate`. |
| `okf_list_action_items` | Extract `- [ ]` / `- [x]` action items across all sessions filtered by `status` and `@owner`. |
| `okf_read_note` | Read a note by relative path, slug, or `[[wiki-link]]` title, including frontmatter and incoming **backlinks**. |
| `okf_topic_graph` | Compute the relational `[[wiki-link]]` graph, top referenced entities, and unresolved links. |
| `okf_vault_stats` | Audit total notes, YAML frontmatter coverage, unique speakers, and action-item completion counts. |

---

## Companion Open-Source Local Context Tools

- **[`okf-wiki-mcp` Documentation](https://onemira-space.github.io/okf-wiki-mcp/)** - Tool schema, read-only security model, and stdio MCP setup reference.
- **[`transcript-to-okf`](https://github.com/onemira-space/transcript-to-okf)** - Offline multi-vendor transcript migrator (Otter.ai, Zoom/Teams WebVTT, SRT, and timestamped `.txt`/`.md` exports -> OKF v0.2 Markdown).
- **[`okf-markdown`](https://github.com/onemira-space/okf-markdown)** - OKF v0.2 schema validator & relational `[[wiki-link]]` linter (Node.js, Python & Rust).

## License

MIT © OneMira
