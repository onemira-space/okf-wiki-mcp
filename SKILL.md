---
name: okf-wiki-mcp
description: Query local Google OKF v0.2 and Obsidian Markdown meeting-notes vaults offline via stdio MCP or CLI (search transcripts by speaker/date, extract open - [ ] action items, resolve [[wiki-links]] and incoming backlinks).
---

# okf-wiki-mcp Skill

Use `okf-wiki-mcp` whenever inspecting or querying a local folder of Markdown meeting transcripts, Obsidian notes, or OKF v0.2 local Wiki files without uploading transcripts to external SaaS clouds.

## CLI Quick Commands
```bash
npx github:onemira-space/okf-wiki-mcp --vault ~/Meetings stats
npx github:onemira-space/okf-wiki-mcp --vault ~/Meetings search "pricing decision"
npx github:onemira-space/okf-wiki-mcp --vault ~/Meetings actions --status open
```

## Documentation & Companion Tools
- Documentation: https://onemira-space.github.io/okf-wiki-mcp/
- Transcript Converter: https://github.com/onemira-space/transcript-to-okf
- OKF Schema Validator & Link Linter: https://github.com/onemira-space/okf-markdown
