# MCP Configuration

modlens uses **stdio transport** — it works with any MCP-compatible client as long as Docker is running and `DATABASE_URL` is reachable.

> **Tip:** `npm run setup` can write this config automatically. Run it and choose your client at the end, or re-run it and select only the **MCP client config** task.

Replace `/path/to/modlens-mcp` with the actual absolute path where you cloned the repo. On Windows use forward slashes, e.g. `C:/Users/you/modlens-mcp`.

**Semantic search env vars** (optional — omit if not using Ollama):
```json
"OLLAMA_URL": "http://localhost:11434",
"OLLAMA_EMBED_MODEL": "nomic-embed-text"
```
Add these to any `env` block below. If omitted, all tools still work; semantic search actions silently fall back to keyword search.

---

## VS Code Copilot

Create or edit `.vscode/mcp.json` in your project (or `%APPDATA%\Code\User\mcp.json` for global):

```json
{
  "servers": {
    "modlens": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/modlens-mcp/dist/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens"
      }
    }
  }
}
```

After saving, reload the window. The `modlens` server should appear in the MCP servers list in Copilot Chat.

---

## Claude Desktop

**Config file location:**
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "modlens": {
      "command": "node",
      "args": ["/path/to/modlens-mcp/dist/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens"
      }
    }
  }
}
```

Restart Claude Desktop after saving. The modlens tools will appear in the tools panel.

---

## Claude CLI

```bash
claude mcp add modlens node /path/to/modlens-mcp/dist/server.js \
  --env DATABASE_URL=postgresql://modlens:modlens@localhost:5433/modlens
```

Verify it's registered:
```bash
claude mcp list
```

---

## Gemini CLI

Gemini CLI reads MCP servers from `~/.gemini/settings.json`.

**Config file location:**
- Windows: `%USERPROFILE%\.gemini\settings.json`
- macOS / Linux: `~/.gemini/settings.json`

Add the `mcpServers` key (or merge into it if it already exists):

```json
{
  "mcpServers": {
    "modlens": {
      "command": "node",
      "args": ["/path/to/modlens-mcp/dist/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens"
      }
    }
  }
}
```

Restart Gemini CLI after saving. Use it with `@modlens` prefix:
```
@modlens list mods for MC 26.1.2
@modlens get members for net/minecraft/world/entity/LivingEntity in 26.1.2
```

---

## Antigravity (Google)

Antigravity uses a separate MCP config file from Gemini CLI.

**Config file location:**
- Windows: `%USERPROFILE%\.gemini\antigravity\mcp_config.json`
- macOS / Linux: `~/.gemini/antigravity/mcp_config.json`

Add modlens to the `mcpServers` object:

```json
{
  "mcpServers": {
    "modlens": {
      "command": "node",
      "args": ["C:/path/to/modlens-mcp/dist/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens"
      }
    }
  }
}
```

> **Windows paths:** Use forward slashes (`C:/Users/you/...`) or escaped backslashes (`C:\\Users\\you\\...`) inside the JSON string.

---

## Cursor

Add to your Cursor MCP settings (`.cursor/mcp.json` or global Cursor settings):

```json
{
  "mcpServers": {
    "modlens": {
      "command": "node",
      "args": ["/path/to/modlens-mcp/dist/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens"
      }
    }
  }
}
```

---

## Adding optional env vars

Add any of these to the `env` block in your client config:

```json
"env": {
  "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens",

  "OLLAMA_URL": "http://localhost:11434",
  "OLLAMA_EMBED_MODEL": "nomic-embed-text",

  "CURSEFORGE_API_KEY": "your-curseforge-key",
  "MODRINTH_TOKEN": "your-modrinth-token"
}
```

Alternatively, put them in a `.env` file in the repo root — the server loads it automatically on startup.

---

## Performance & Observability (optional)

These env vars enable logging, parallelism, and dashboard features. All are **off by default** — omit them for zero-overhead operation.

| Variable | Purpose | Default |
|----------|---------|---------|
| `MODLENS_LOG_LEVEL` | Operation logging level (`none`, `error`, `info`, `debug`, `trace`) | `none` (disabled) |
| `MODLENS_PARALLEL` | Parallel I/O mode (`off`, `reads`, `auto`, or a number) | `off` (sequential) |
| `MODLENS_BATCH_INSERT` | Use `createMany` for bulk indexing | unset (off) |
| `MODLENS_INSTANCE_ID` | MCP instance identifier | auto-detect |
| `MODLENS_DASHBOARD` | Dashboard launch mode (`skip`, `manual`) | `skip` |
| `MODLENS_DASHBOARD_PORT` | Dashboard HTTP port | `3777` |
| `MODLENS_LOG_RETENTION_DAYS` | Days before log pruning | `30` |
| `MODLENS_BACKUP_DIR` | Backup directory path | `~/.modlens-backups` |

> See [[Observability]] for detailed configuration.

---

## Updating

When a new version is released, update with one command:

```bash
npm run update
```

This runs `git pull && npm install && npm run build` then auto-detects your backend from `.env` and runs the right schema migration and vector extension commands — Postgres, PGlite, or SQLite are all handled automatically. After it finishes, restart your MCP client to load the new server.

---

## Troubleshooting

**Server won't start / connection refused**
- Make sure `docker compose up -d` is running before starting the MCP client
- Verify with `docker compose ps` — the postgres container should show `healthy`

**"mcsrc-indexer.jar not found" / download error**
- The JAR auto-downloads from the GitHub release on first use of class analysis features. Requires internet access.
- If the repo is private and you see a 404, wait until the repo is made public or place the JAR manually at `~/.modlens-cache/tools/mcsrc-indexer.jar`

**Tools not appearing in client**
- Ensure the `dist/server.js` path is correct and the project has been built (`npm run build`)
- Check the client's MCP server logs for error output

---

Next: [[Tool-Guide]]
