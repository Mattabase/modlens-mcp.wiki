# Setup

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| **Node.js 22+** | Runtime for the MCP server. Download from [nodejs.org](https://nodejs.org) |
| **Docker Desktop** | Runs the PostgreSQL database (and optionally Ollama). Download from [docker.com](https://www.docker.com/products/docker-desktop/) |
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
npm run build
```

### 2. Run the setup wizard

```bash
npm run setup
```

The wizard auto-detects whether this is a first-time install or an existing setup:

**Fresh install** — walks through all steps in order:

```
◆ modlens setup wizard

◇ Docker is running
◆ Enable semantic search? (Ollama + pgvector)  ›  Yes / No
◆ How should Ollama run?  ›  Docker / Local install / Remote
◆ Embedding model  ›  nomic-embed-text / mxbai-embed-large / custom
◇ Containers started
◇ Ollama ready — pulling nomic-embed-text…
◇ .env written
◇ Database schema applied
◇ pgvector ready
◆ Seed default docs and primers?  ›  Yes / No
◆ Embed existing docs and primers?  ›  Yes / No
◆ Configure MCP client?  ›  VS Code / Claude Desktop / Show snippet / Skip
◇ Written to C:\Users\…\mcp.json

◆ modlens is ready with semantic search!
```

**Existing setup / reconfigure** — shows current config and asks what to change:

```
◆ modlens — reconfigure

Current config:
  DATABASE_URL:       postgresql://modlens:modlens@localhost:5433/modlens
  OLLAMA_URL:         http://localhost:11434
  OLLAMA_EMBED_MODEL: nomic-embed-text

◆ What would you like to do?
  ○ Full wizard — re-run all steps  (safe for upgrades, all ops are idempotent)
  ● Pick tasks  — choose which steps to run

◆ Select sections to run
  ○ Start / verify Docker containers
  ● Semantic search config      current: http://localhost:11434
  ○ Re-apply Prisma schema
  ○ pgvector extension + embedding columns
  ○ Re-seed default docs and primers
  ○ Re-generate embeddings (docs + primers)
  ● Update MCP client config

◇ Done! Restart your MCP client if you changed the server config.
```

Common reconfigure scenarios:

| Goal | Sections to select |
|------|-------------------|
| Add semantic search to an existing install | Semantic, pgvector, Backfill |
| Switch Ollama from local to Docker | Semantic, Containers |
| Change embedding model | Semantic, Backfill |
| Point a new MCP client at the server | MCP client config |
| Upgrade after `git pull` | Full wizard |
| Re-seed after reset | Seed, Backfill |

---

## What the wizard does

| Step | What happens |
|------|-------------|
| **Docker check** | Verifies Docker is running — exits with a helpful message if not |
| **Semantic search** | Asks if you want Ollama. If yes, asks how to run it (Docker container, existing local install, or remote URL) |
| **Ollama via Docker** | Adds the `ollama/ollama` service to your compose stack with `--profile semantic`. Starts both `postgres` and `ollama` containers |
| **Model pull** | Pulls the selected embedding model via Ollama's streaming HTTP API (shows progress) |
| **`.env` write** | Creates `DATABASE_URL`, `OLLAMA_URL`, `OLLAMA_EMBED_MODEL` |
| **Schema** | Runs `npx prisma db push` to create all database tables |
| **pgvector** | Runs `npm run db:vector` — enables the `vector` extension and adds `embedding` columns + HNSW indexes (skipped if semantic was disabled) |
| **Seed** | Optionally seeds built-in documentation entries and NeoForge/Forge/Fabric migration primers |
| **Embed backfill** | Optionally generates vector embeddings for all seeded docs/primers so semantic search works immediately |
| **MCP client** | Optionally writes the server config directly into VS Code's `mcp.json` or Claude Desktop's config file |

---

## Manual setup (if you prefer not to use the wizard)

### 1. Start PostgreSQL

```bash
docker compose up -d
```

> **With Ollama in Docker:** use `docker compose --profile semantic up -d` to start both PostgreSQL and the Ollama container together.

### 2. Create `.env`

```bash
# Required
echo DATABASE_URL=postgresql://modlens:modlens@localhost:5433/modlens > .env

# Optional — semantic search
echo OLLAMA_URL=http://localhost:11434 >> .env
echo OLLAMA_EMBED_MODEL=nomic-embed-text >> .env

# Optional — platform API keys
echo CURSEFORGE_API_KEY=your_key_here >> .env
echo MODRINTH_TOKEN=your_token_here >> .env
```

Copy `.env.example` as a starting point — it documents all available variables.

### 3. Apply the database schema

```bash
npx prisma db push
```

### 4. (Optional) Enable semantic search

```bash
# Pull the Ollama model (if not using Docker Ollama)
ollama pull nomic-embed-text

# Enable pgvector extension + add embedding columns
npm run db:vector

# Embed existing docs and primers
node dist/cli.js backfill-embeddings

# Embed indexed MC source for a specific version (takes a while)
node dist/cli.js backfill-embeddings --type source --version 26.1.2
```

> `npm run db:vector` is safe to re-run. All statements use `IF NOT EXISTS`.

---

## Semantic search

Semantic search lets you find docs, primers, and MC source by meaning rather than keywords — e.g. *"how do I register a custom block entity?"* instead of needing the exact class name.

**How it works:** Ollama generates 768-dimensional vector embeddings locally. PostgreSQL stores them via the `pgvector` extension. Searches use cosine similarity (`<=>` operator) with an HNSW index.

**Fallback behaviour:** If `OLLAMA_URL` is not reachable, all tools silently fall back to keyword/FTS search. Semantic search is fully optional — nothing breaks without it.

**New tool actions enabled by semantic search:**

| Tool | New actions |
|------|------------|
| `docs` | `semantic_search` — find docs by meaning · `backfill_embeddings` — embed all existing rows |
| `primers` | `semantic_search` — find primers by meaning · `backfill_embeddings` — embed all existing rows |
| `mc_source` | `index_semantic` — embed indexed source files (batched, resumable) · `search_semantic` — semantic class search |

**Ollama model options:**

| Model | Dimension | Notes |
|-------|-----------|-------|
| `nomic-embed-text` | 768 | Fast, good quality — recommended default |
| `mxbai-embed-large` | 1024 | Higher quality, slower, larger |

> Changing models requires re-running `npm run db:vector` with a different `OLLAMA_EMBED_DIM` and re-embedding all rows.

**GPU acceleration (NVIDIA):** Uncomment the `deploy.resources` block in `docker-compose.yml` under the `ollama` service. Requires [nvidia-container-toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html).

---

## Verifying the setup

```bash
node dist/cli.js stats
```

Should print DB statistics (all zeros on a fresh install — that's normal).

---

## Docker management

```bash
# Start PostgreSQL only
docker compose up -d

# Start PostgreSQL + Ollama
docker compose --profile semantic up -d

# Stop (data preserved in named volumes)
docker compose down

# Stop and delete all data
docker compose down -v

# View logs
docker compose logs postgres
docker compose logs ollama
```

> **Security note:** The default credentials are `modlens:modlens`, binding only to `localhost:5433`. If you expose ports to a network, change `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` in `docker-compose.yml` and update your `.env` to match.

---

## Updating

```bash
git pull
npm install        # in case dependencies changed
npx prisma db push # in case schema changed
npm run build
```

If pgvector columns were added in the update, re-run:
```bash
npm run db:vector
```

---

## After rebuilding — VS Code cache reset

After running `npm run build`, VS Code's Copilot MCP integration caches the previous server state. New tools won't appear until you clear it:

1. Open the Command Palette (`Ctrl+Shift+P`)
2. Run **`MCP: Reset Cache`** — clears the tool list and connection state
3. Run **`Developer: Reload Window`** — fully restarts the extension host

---

## Environment variables reference

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | **Yes** | PostgreSQL connection string |
| `OLLAMA_URL` | No | Ollama base URL (default `http://localhost:11434`). Enables semantic search when set and reachable |
| `OLLAMA_EMBED_MODEL` | No | Embedding model name (default `nomic-embed-text`) |
| `OLLAMA_EMBED_DIM` | No | Embedding dimension (default `768`). Must match model output |
| `CURSEFORGE_API_KEY` | No | Enables `sync_curseforge` action in `platform` tool |
| `MODRINTH_TOKEN` | No | Higher Modrinth API rate limits |
| `JAVA_HOME` | No | Override JDK path (auto-detected otherwise) |
| `DEBUG` | No | Set to any value to enable Prisma query logging |

---

Next: [[MCP-Configuration]]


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
