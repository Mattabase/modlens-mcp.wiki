# Setup

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| **Node.js 22+** | Runtime for the MCP server. Download from [nodejs.org](https://nodejs.org) |
| **Docker Desktop** | Runs the PostgreSQL database. Download from [docker.com](https://www.docker.com/products/docker-desktop/) |
| **JDK 21+** | Required for decompilation and bytecode analysis. [Eclipse Adoptium](https://adoptium.net/) recommended |
| **Vineflower** | Decompiler — **auto-downloaded** on first use, no action needed |
| **mcsrc-indexer.jar** | Bytecode indexer — **auto-downloaded** on first use, no action needed |

> **JDK discovery order:** `C:/Program Files/Eclipse Adoptium` → `C:/Program Files/Java` → `C:/Program Files/Microsoft` → `JAVA_HOME` env var → `java` on PATH. Any JDK 21+ in those locations will be used automatically.

---

## Installation

### 1. Clone and install

```bash
git clone https://github.com/Mattabase/modlens-mcp
cd modlens-mcp
npm install
```

### 2. Start PostgreSQL

```bash
docker compose up -d
```

This starts a PostgreSQL 16 container on port **5433** using the included `docker-compose.yml`. Data is stored in a named Docker volume and persists across restarts.

Verify it's running:
```bash
docker compose ps
```

> **Security note:** The default credentials are `modlens:modlens`. This is fine for a local dev tool that only binds to `localhost:5433`. If you expose the port to a network, change `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` in `docker-compose.yml` and update your `.env` to match.

### 3. Create `.env`

**Windows (PowerShell):**
```powershell
echo DATABASE_URL=postgresql://modlens:modlens@localhost:5433/modlens > .env
```

**macOS / Linux:**
```bash
echo DATABASE_URL=postgresql://modlens:modlens@localhost:5433/modlens > .env
```

**Optional — add API keys for platform sync:**
```bash
# CurseForge (needed for sync_curseforge action)
echo CURSEFORGE_API_KEY=your_key_here >> .env

# Modrinth (raises rate limits for batch operations)
echo MODRINTH_TOKEN=your_token_here >> .env
```

### 4. Apply the database schema

```bash
npx prisma db push
```

This creates all tables in your PostgreSQL database. Run this once on first setup, and again after any future schema changes.

> **Optional — FTS index for `mc_source/search_indexed`:** If you plan to use the fast full-text search over decompiled vanilla source, create the GIN index once after migration. Without it, `search_indexed` falls back to a sequential scan (noticeably slow for large source sets):
> ```bash
> docker exec modlens-postgres psql -U modlens -d modlens -c \
>   "CREATE INDEX CONCURRENTLY IF NOT EXISTS mc_source_files_tsv_idx ON mc_source_files USING GIN (to_tsvector('simple', content));"
> ```
> This only needs to be run once. It takes a few seconds on an empty DB and a few minutes if source is already indexed.

### 5. Build

```bash
npm run build
```

Compiles TypeScript to `dist/`. The MCP server runs from `dist/server.js`.

---

## Verifying the setup

Run the CLI stats command to confirm the database connection and server are working:

```bash
node dist/cli.js stats
```

You should see DB statistics (all zeros on a fresh install — that's normal).

---

## Docker management

```bash
# Start
docker compose up -d

# Stop (data preserved)
docker compose down

# Stop and delete all data (clean slate)
docker compose down -v

# View logs
docker compose logs postgres
```

---

## Updating

```bash
git pull
npm install        # in case dependencies changed
npx prisma db push # in case schema changed
npm run build
```

---

## After rebuilding — VS Code cache reset

After running `npm run build`, VS Code's Copilot MCP integration caches the previous server state. New tools won't appear until you clear it:

1. Open the Command Palette (`Ctrl+Shift+P`)
2. Run **`MCP: Reset Cache`** — clears the tool list and connection state
3. Run **`Developer: Reload Window`** — fully restarts the extension host

Both steps are needed. Skipping either means the old tool list is still served and newly added tools won't be visible to the agent.

---

## Environment variables reference

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | **Yes** | PostgreSQL connection string |
| `CURSEFORGE_API_KEY` | No | Enables `sync_curseforge` action in `platform` tool |
| `MODRINTH_TOKEN` | No | Higher Modrinth API rate limits |
| `JAVA_HOME` | No | Override JDK path (auto-detected otherwise) |
| `DEBUG` | No | Set to any value to enable Prisma query logging |

---

Next: [[MCP-Configuration]]
