# modlens-mcp

MCP server and CLI for browsing, decompiling, and analyzing Minecraft mod JARs — and vanilla Minecraft itself.

Store mod metadata, class indexes, mixin targets, AT/AW entries, and decompiled source in a local PostgreSQL database. Query everything via AI (MCP) or the command line.

---

## What can it do?

| Area | What you get |
|------|-------------|
| **Mod analysis** | Ingest mod JARs, decompile with Vineflower, search source, inspect bytecode, diff versions |
| **Mixin & AT/AW** | List mixin targets, detect conflicts, AT/AW access conflicts across mods, validate access wideners |
| **Vanilla MC** | Search/decompile any vanilla class, get `@Inject`/`@Shadow` strings, find references, diff versions |
| **Platform sync** | Look up mods on Modrinth and CurseForge, unified cross-platform search, batch update checks, download sources |
| **Vanilla data** | Browse tags, recipes, loot tables, biomes, blockstates, lang, enchantments, advancements, and more |
| **Mappings** | Translate between official/intermediary/Yarn/Mojmap, Parchment parameter names |
| **Minecraft registry** | Block states, commands, sounds, item components |
| **Primers & Docs** | Version migration guides, documentation database with optional semantic search |
| **Semantic search** | Meaning-based search over docs, primers, and MC source via Ollama + pgvector (optional) |
| **Modpack tools** | Asset conflict detection, vanilla override tracking, sidedness analysis, pack changelog, complexity scoring, config diff, dependency graph, pack health overview |
| **KubeJS** | Index and search KubeJS script directories — see what recipes, loot tables, and events a pack overrides |
| **Reports** | Markdown reports: pack compatibility audit, mixin matrix, dependency graph, mod complexity, tag conflicts |
| **Observability** | Operation logging, parallel I/O, built-in dashboard |

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Setup]] | Install prerequisites, start PostgreSQL, build, first run |
| [[MCP-Configuration]] | Connect to VS Code Copilot, Claude Desktop, Claude CLI, Cursor |
| [[Tool-Guide]] | Common workflows with example prompts |
| [[Tool-Reference]] | All 24 tools and their actions |
| [[Architecture]] | How it works under the hood — embedding queue, decompile pipeline, DB backends |
| [[Security]] | Path validation, network hardening, input validation, configurable overrides |
| [[Observability]] | Logging, parallelism, dashboard configuration |
| [[Acknowledgements]] | Credits for the tools, APIs, and communities that make this possible |

---

## Quick start

```bash
git clone https://github.com/Mattabase/modlens-mcp
cd modlens-mcp
npm install
npm run setup
```

The setup wizard handles everything: starts Docker containers, applies the schema, optionally configures Ollama for semantic search, seeds docs/primers, and writes your MCP client config.

See [[Setup]] for details and manual steps.
