# Setup

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| **Node.js 22+** | Runtime for the MCP server. Download from [nodejs.org](https://nodejs.org) |
| **JDK 21+** | Required for decompilation and bytecode analysis. [Eclipse Adoptium](https://adoptium.net/) recommended |
| **Vineflower** | Decompiler — **auto-downloaded** on first use |
| **mcsrc-indexer.jar** | Bytecode indexer — **auto-downloaded** on first use |
| **Docker Desktop** | Only required for `full` and `standard` profiles. Not needed for SQLite or PGlite. |

> **JDK discovery order:** `C:/Program Files/Eclipse Adoptium` → `C:/Program Files/Java` → `C:/Program Files/Microsoft` → `JAVA_HOME` env var → `java` on PATH.

---

## Choosing a backend profile

The setup wizard lets you pick a profile on first run. Each profile uses a different database backend:

| Profile | Backend | Docker required? | Semantic search | Best for |
|---------|---------|-----------------|-----------------|---------|
| **Full power** | PostgreSQL (Docker) | Yes | Optional (Ollama) | Teams, heavy workloads |
| **Standard** | PostgreSQL (Docker) | Yes | No | Docker users without Ollama |
| **Existing Postgres** | PostgreSQL (BYO) | No | Optional | Self-hosted Postgres |
| **Zero-friction** | PGlite (embedded) | No | Optional | Solo use, CI, no Docker |
| **Lightweight** | SQLite (embedded) | No | No | Minimal footprint |
| **Custom** | Any | Depends | Depends | Power users |

All backends use the same Prisma schema and the same MCP tools — the backend is transparent to Copilot.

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

---

## Fresh install walkthrough

### Profile picker

The first prompt on a fresh install is the profile selector:

```
◆ modlens setup wizard

◆ Choose a setup profile
  ● Full power  — Docker Postgres + optional semantic search    recommended
  ○ Zero-friction  — PGlite (embedded Postgres, no Docker)     great for solo use or CI
  ○ Lightweight  — SQLite (fully embedded, no Docker)          smallest footprint
  ○ Standard  — Docker Postgres, no semantic search
  ○ Existing Postgres server  — connect to a running instance  bring your own database
  ○ Custom  — choose individual steps                          power users
```

After selecting:
- **Full / Standard** → wizard continues with Docker setup
- **Zero-friction** → prompts for a PGlite data directory (default `~/.modlens-data`)
- **Lightweight** → prompts for a SQLite file path (default `~/.modlens-data/modlens.db`)
- **Existing Postgres** → prompts for your `postgresql://` URL
- **Custom** → shows the full section multiselect

The selected profile is saved as `MODLENS_PROFILE` in `.env`.

### Full power / Standard profiles (Docker)

```
◆ Enable semantic search? (Ollama + pgvector)  ›  Yes / No
◆ How should Ollama run?  ›  Docker / Local install / Remote
◆ Embedding model  ›  nomic-embed-text / mxbai-embed-large / custom
◇ Docker is running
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

### Zero-friction profile (PGlite)

```
◆ PGlite data directory (created if it does not exist)
  › C:\Users\you\.modlens-data

◇ .env written  (DATABASE_URL=pglite:///C:/Users/you/.modlens-data)
◇ Database schema applied
◇ pgvector ready
◆ Seed default docs and primers?  ›  Yes / No
◆ Configure MCP client?  ›  …
```

PGlite ships pgvector natively — no Docker required. Semantic search works the same as Postgres.

### Lightweight profile (SQLite)

```
◆ SQLite database file path (created if it does not exist)
  › C:\Users\you\.modlens-data\modlens.db

◇ .env written  (DATABASE_URL=file:C:/Users/you/.modlens-data/modlens.db)
◇ Database schema applied (SQLite schema)
◇ SQLite FTS5 and sqlite-vec ready
◆ Seed default docs and primers?  ›  Yes / No
◆ Configure MCP client?  ›  …
```

SQLite uses FTS5 for full-text search and sqlite-vec for vector search (if the optional `sqlite-vec` package is installed). Semantic search requires Ollama.

---

## Reconfigure

Running `npm run setup` again detects the existing `.env` and shows the reconfigure menu:

```
◆ modlens — reconfigure

Current config:
  Profile:            Full power — Docker Postgres + optional semantic search
  DATABASE_URL:       postgresql://modlens:modlens@localhost:5433/modlens
  OLLAMA_URL:         http://localhost:11434
  OLLAMA_EMBED_MODEL: nomic-embed-text

◆ What would you like to do?
  ○ Full wizard   — re-run all steps        safe for upgrades, all ops are idempotent
  ○ Pick tasks    — choose which steps to run
  ● Switch profile — change backend or feature set
```

### Full wizard

Re-runs all steps. Safe for upgrades — all operations are idempotent.

### Pick tasks

| Section | What it does |
|---------|-------------|
| Start / verify Docker containers | `docker compose up -d` |
| Semantic search config | Re-configure Ollama URL and model |
| Re-apply Prisma schema | `prisma db push` |
| pgvector / sqlite-vec extension | Enables vector extension + embedding columns |
| Re-seed default docs and primers | Upserts built-in docs/primers (safe, won't delete custom entries) |
| Re-generate embeddings | Re-embeds all docs/primers |
| Update MCP client config | Re-writes VS Code / Claude Desktop config |

Common scenarios:

| Goal | Sections to select |
|------|-------------------|
| Add semantic search | Semantic, pgvector, Backfill |
| Switch Ollama from local to Docker | Semantic, Containers |
| Change embedding model | Semantic, Backfill |
| Point a new MCP client at the server | MCP client config |
| Upgrade after `git pull` | Full wizard |
| Re-seed after reset | Seed, Backfill |

### Switch profile

Changes the backend. The wizard will:

1. **Auto-backup** the current database (see [Backup & restore](#backup--restore))
2. Prompt for new profile and connection details
3. Optionally **migrate** existing data (mods, docs, primers) to the new backend
4. Optionally **clean up** old backend data
5. Write the new `DATABASE_URL` and `MODLENS_PROFILE` to `.env`
6. Run the new profile's setup sections

> MC source files are not migrated (too large — re-run indexing on the new backend).

---

## What the wizard does (step reference)

| Step | What happens |
|------|-------------|
| **Docker check** | Only run for profiles that use Docker. Exits with a helpful message if Docker is not running |
| **Semantic search** | Asks if you want Ollama. If yes, asks how to run it (Docker / local / remote) and which model |
| **Containers** | `docker compose [--profile semantic] up -d`. Waits for Postgres and Ollama to be healthy |
| **Model pull** | Pulls the selected embedding model via Ollama's streaming HTTP API |
| **`.env` write** | Creates `DATABASE_URL`, `OLLAMA_URL`, `OLLAMA_EMBED_MODEL`, `MODLENS_PROFILE` |
| **Schema** | `prisma db push` (uses `prisma/backends/schema.sqlite.prisma` for SQLite) |
| **pgvector / sqlite-vec** | Runs `enable-pgvector.mjs` (Postgres/PGlite) or `enable-sqlite-vec.mjs` (SQLite) |
| **Seed** | Upserts built-in documentation entries and migration primers |
| **Embed backfill** | Generates vector embeddings for seeded docs/primers (requires Ollama) |
| **MCP client** | Writes the server config into VS Code's `mcp.json` or Claude Desktop's config file |

---

## Backup & restore

Run at any time:

```bash
npm run db:backup
```

Backups are written to `~/.modlens-backups/` (override with `MODLENS_BACKUP_DIR`). A `README.md` with restore commands is appended automatically.

| Backend | Backup method | Output |
|---------|--------------|--------|
| PostgreSQL | `pg_dump` | `.sql` file |
| PGlite | Directory copy | timestamped directory |
| SQLite | File copy | `.db` file |

Backups are also created automatically when switching profiles via the wizard.

---

## Cross-backend migration

To migrate data between backends manually:

```bash
SOURCE_DATABASE_URL=postgresql://... DATABASE_URL=file:modlens.db node scripts/migrate-backend.mjs
```

Migrates: `mods`, `mod_classes`, `mod_tags`, `doc_entries`, `primers`.  
Skips: `mc_versions`, `mc_source_files` (re-index after switching).

---

## Manual setup (Postgres)

### 1. Start PostgreSQL

```bash
docker compose up -d
```

### 2. Create `.env`

```bash
echo DATABASE_URL=postgresql://modlens:modlens@localhost:5433/modlens > .env
echo OLLAMA_URL=http://localhost:11434 >> .env
echo OLLAMA_EMBED_MODEL=nomic-embed-text >> .env
```

### 3. Apply schema and enable pgvector

```bash
npx prisma db push
npm run db:vector
node dist/cli.js backfill-embeddings
```

---

## Manual setup (SQLite)

```bash
echo DATABASE_URL=file:./modlens.db > .env
npm run db:push:sqlite
npm run db:vector:sqlite
```

---

## Manual setup (PGlite)

```bash
echo DATABASE_URL=pglite:///home/you/.modlens-data > .env
npx prisma db push
npm run db:vector
```

---

## Semantic search

**How it works:** Ollama generates 768-dimensional vector embeddings locally. PostgreSQL/PGlite store them via `pgvector`. Searches use cosine similarity with an HNSW index. On SQLite, `sqlite-vec` provides ANN search.

**Fallback:** If `OLLAMA_URL` is unreachable, all tools fall back to keyword/FTS search automatically.

**Ollama model options:**

| Model | Dimension | Notes |
|-------|-----------|-------|
| `nomic-embed-text` | 768 | Fast, good quality — recommended |
| `mxbai-embed-large` | 1024 | Higher quality, slower |
| custom | varies | Enter any model name shown in `ollama list`; set `OLLAMA_EMBED_DIM` to match |

> The wizard writes `OLLAMA_EMBED_DIM` to `.env` automatically. All embedding columns are sized to match — running `npm run db:vector` is safe to re-run if you switch models.

**GPU acceleration (NVIDIA):** Uncomment the `deploy.resources` block in `docker-compose.yml` under the `ollama` service.

---

## Verifying the setup

```bash
node dist/cli.js stats
```

---

## Docker management

```bash
docker compose up -d                         # Postgres only
docker compose --profile semantic up -d      # Postgres + Ollama
docker compose down                          # stop (data preserved)
docker compose down -v                       # stop + delete all data
docker compose logs postgres
```

---

## Updating

```bash
npm run update
```

This runs `git pull`, reinstalls dependencies, rebuilds, and then automatically detects your backend from `DATABASE_URL` in `.env` — running the correct schema migration and vector extension commands for Postgres, PGlite, or SQLite. After it finishes, **restart your MCP client** to pick up the new server build.

---

## After rebuilding — VS Code cache reset

1. Open the Command Palette (`Ctrl+Shift+P`)
2. Run **`MCP: Reset Cache`**
3. Run **`Developer: Reload Window`**

---

## Environment variables reference

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | **Yes** | Connection string. Prefix determines backend: `postgresql://` → Postgres, `pglite://` → PGlite, `file:` → SQLite |
| `MODLENS_PROFILE` | No | Active profile name (written by wizard). Informational only |
| `OLLAMA_URL` | No | Ollama base URL (default `http://localhost:11434`). Enables semantic search when set and reachable |
| `OLLAMA_EMBED_MODEL` | No | Embedding model name (default `nomic-embed-text`) |
| `OLLAMA_EMBED_DIM` | No | Embedding dimension (default `768`). Must match model output |
| `CURSEFORGE_API_KEY` | No | Enables `sync_curseforge` action in `platform` tool |
| `MODRINTH_TOKEN` | No | Higher Modrinth API rate limits |
| `MODLENS_BACKUP_DIR` | No | Override backup directory (default `~/.modlens-backups`) |
| `JAVA_HOME` | No | Override JDK path (auto-detected otherwise) |
| `DEBUG` | No | Set to any value to enable Prisma query logging |

---

Next: [[MCP-Configuration]]
