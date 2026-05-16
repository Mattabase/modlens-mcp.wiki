# MCP Configuration

modlens uses **stdio transport** — it works with any MCP-compatible client as long as Docker is running and `DATABASE_URL` is reachable.

Replace `/path/to/modlens-mcp` with the actual absolute path where you cloned the repo. On Windows use forward slashes, e.g. `C:/Users/you/modlens-mcp`.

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

## Adding optional API keys

If you have a CurseForge API key or Modrinth token, add them to the `env` block:

```json
"env": {
  "DATABASE_URL": "postgresql://modlens:modlens@localhost:5433/modlens",
  "CURSEFORGE_API_KEY": "your-curseforge-key",
  "MODRINTH_TOKEN": "your-modrinth-token"
}
```

Or put them in your `.env` file in the repo root — the server loads `.env` automatically on startup.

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
