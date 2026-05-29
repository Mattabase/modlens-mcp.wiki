# Architecture & Implementation

Technical reference for contributors and advanced users. Covers how modlens works under the hood.

---

## Overview

modlens is a **stdio MCP server** written in TypeScript. It exposes a set of tools to AI clients (VS Code Copilot, Claude Desktop, etc.) that allow querying, decompiling, and semantically searching Minecraft mod JARs and vanilla MC source.

```
AI client (VS Code / Claude)
        │  stdio (JSON-RPC)
        ▼
  dist/server.js  ←→  PostgreSQL / PGlite / SQLite (via Prisma)
        │
        ├── logger.ts         Operation logging → activity.db (better-sqlite3)
        ├── parallel.ts       Concurrency-controlled pMap
        ├── java-tools.ts     Vineflower, javap, mcsrc-indexer.jar
        ├── embed-queue.ts    Background semantic embedding worker
        ├── embeddings.ts     Ollama /api/embeddings client
        ├── fetch-utils.ts    safeJson — validated JSON parsing for API responses
        └── tools/            One file per tool group

  dist/dashboard/server.js  ←→  activity.db  (standalone HTTP dashboard)
```

---

## Database backends

Prisma is the ORM. The backend is selected by the `DATABASE_URL` prefix in `.env`:

| Prefix | Backend | Notes |
|--------|---------|-------|
| `postgresql://` | PostgreSQL | Full feature set. Requires Docker or external Postgres |
| `pglite://` | PGlite (embedded Postgres) | No Docker. pgvector built-in. Good for solo use |
| `file:` | SQLite | Smallest footprint. FTS5 + sqlite-vec for search |

PostgreSQL and PGlite use `prisma/schema.prisma`. SQLite uses `prisma/backends/schema.sqlite.prisma`.

Raw SQL (`$queryRawUnsafe` / `$executeRawUnsafe`) is used for:
- pgvector operations (Prisma doesn't understand the `vector` type)
- `CREATE INDEX CONCURRENTLY` (can't run inside a transaction)
- FTS queries (`to_tsvector` / `@@`)

---

## Semantic search pipeline

Semantic search is **fully optional**. Every tool falls back to keyword/FTS search if `OLLAMA_URL` is not set or Ollama is unreachable.

### Tables with vector embeddings

| Table | Embedded field | Scope |
|-------|---------------|-------|
| `doc_entries` | `summary` | docs tool `semantic_search` |
| `primers` | `content` | primers tool `semantic_search` |
| `mc_source_files` | Java source (first 1500 chars) | `mc_source search_semantic` |
| `mod_source_files` | Java source (first 1500 chars) | `mod search_semantic` |

All embedding columns are `vector(N)` where `N` = `OLLAMA_EMBED_DIM` from `.env`. The dimension must match the Ollama model output exactly — mismatches cause a Postgres error at write time.

Running `npm run db:vector` (or `node scripts/enable-pgvector.mjs`) resizes all columns to the current `OLLAMA_EMBED_DIM` value. It is safe to re-run.

### Embedding flow

```
source file
    │
    ▼
chunkText(content, 1500 chars)[0]   ← first chunk only (class-level granularity)
    │
    ▼
Ollama /api/embeddings  →  number[]  (768 or 1024 dimensions)
    │
    ▼
UPDATE table SET embedding = $1::vector WHERE id = $2
    │
    ▼
HNSW index (cosine) on embedding column
```

Search is `ORDER BY embedding <=> $query::vector LIMIT N` (cosine distance via pgvector).

---

## Background embedding queue (`src/embed-queue.ts`)

Because Ollama is sequential (one embedding at a time) and decompilation produces thousands of files, embedding runs in a managed background queue rather than blocking tool responses.

### Design

- **Single worker**: only one mod embeds at a time. Multiple concurrent embedding jobs would saturate Ollama and produce slower results than sequential processing.
- **FIFO Set**: backed by a `Set<number>` (dbIds). Adding the same dbId twice is a no-op — safe to call repeatedly.
- **Retry loop**: each queued mod is retried up to **8 times** with a **10 s** backoff between attempts until `remaining === 0`. This handles Ollama timeouts mid-batch transparently.
- **Ollama availability**: before processing each item the worker checks `isOllamaAvailable()`. If Ollama goes down, the worker pauses **30 s** and re-checks without dequeuing, so no work is lost.
- **Startup scan**: on every server start, `startupEmbedScan()` runs one SQL query — `SELECT DISTINCT mod_id FROM mod_source_files WHERE embedding IS NULL` — and enqueues any mods that were partially embedded before the last restart. This means restarts are safe and nothing gets stuck.

### How mods get into the queue

1. **Automatic** — when `decompile_status` first transitions to `done`, `enqueueModEmbed(dbId)` is called fire-and-forget. No manual step needed.
2. **Manual** — `mod index_semantic { dbId }` via MCP, or `node dist/cli.js backfill-embeddings --type=mod --db-id=<n>` from the CLI.
3. **Startup** — `startupEmbedScan()` catches anything missed by 1 or 2.

### Queue lifecycle

```
decompile_status → done
        │
        ▼
enqueueModEmbed(dbId)   ← returns immediately, non-blocking
        │
        ▼
drainQueue() [singleton loop]
    while pending.size > 0:
        check Ollama available  →  if not, sleep 30s and retry
        pop dbId
        retry loop (up to 8x, 10s backoff):
            indexModSourceSemantic(dbId)
            if remaining === 0 → done
            else → sleep 10s, retry
```

---

## Decompilation pipeline

Decompilation uses [Vineflower](https://github.com/Vineflower/vineflower) (a Fernflower fork). The JAR is auto-downloaded to `~/.modlens-cache/tools/vineflower.jar` on first use.

### JDK discovery order

1. `C:/Program Files/Eclipse Adoptium` (glob for any JDK subdirectory)
2. `C:/Program Files/Java`
3. `C:/Program Files/Microsoft`
4. `JAVA_HOME` env var
5. `java` on `PATH`

JDK 21+ is required for Vineflower.

### JiJ (Jar-in-Jar) bundles

Fabric API and some other mods ship as JiJ bundles — the outer JAR contains no classes, only nested JARs under `META-INF/jars/*.jar`.

`decompileJarJiJ()` in `src/java-tools.ts` handles this automatically:
1. Detects `META-INF/jars/` entries in the outer JAR
2. Extracts each nested JAR to a temp directory
3. Runs Vineflower on each nested JAR sequentially
4. Writes a `.decompile.done` sentinel when all are complete
5. Falls back to normal `decompileJar()` for plain JARs

`listClasses()` in `src/jar.ts` also recurses one level into `META-INF/jars/` so class scanning works correctly before decompilation.

### Decompile status sentinels

Vineflower runs in a background worker process. Status is tracked via sentinel files in the output directory:

| File | Meaning |
|------|---------|
| `.decompile.running` | Process is active |
| `.decompile.done` | Successfully completed |
| `.decompile.error` | Vineflower exited non-zero |

`isDecompileDone()` checks for these files. Polling `decompile_status` is the intended pattern — it never blocks the MCP tool response.

---

## Class indexing

After ingestion, `indexJar()` (via `mcsrc-indexer.jar`) scans the JAR bytecode and stores:
- Class name, superclass, interfaces, access flags
- `@Mixin` targets (parsed from bytecode annotations)
- AT / AW entries

This runs in a background `Promise` after `ingestMod()` returns — it's non-blocking and non-fatal if it fails.

---

## FTS indexing (PostgreSQL)

`mc_source_files` and `mod_source_files` both have a GIN index on `to_tsvector('simple', content)` for fast keyword search. This is separate from the vector embedding column.

The GIN index is created by post-migrate scripts (`create-fts-index.mjs`, `migrate-mod-source-files.mjs`) because `CREATE INDEX CONCURRENTLY` cannot run inside a transaction.

SQLite uses FTS5 virtual tables (`fts_mc_source`, `fts_mod_source`) with sync triggers.

---

## Tool dispatch pattern

Every MCP tool follows the same pattern in `src/server.ts`:

```typescript
server.tool("tool_name", { action: z.enum([...]), ...params }, async (args) => {
    switch (args.action) {
        case "foo": return out(await doFoo(args));
        case "bar": return out(await doBar(args));
    }
});
```

`out()` serializes the result to MCP's `{ content: [{ type: "text", text: JSON.stringify(...) }] }` format.

This single-tool-per-group design keeps the MCP tool count low (24 tools vs potentially 100+), reducing the per-turn token overhead from tool schema serialization.

---

## Operation logging (`src/logger.ts`)

Logger writes operation lifecycle events to `~/.modlens/activity.db` — a standalone SQLite database (via `better-sqlite3`), completely separate from the main Prisma-managed data DB.

### Design

- **No-op by default**: When `MODLENS_LOG_LEVEL=none` (the default), all exports are inlined no-ops — zero runtime overhead.
- **Buffered writes**: Events are batched and flushed every 500ms or when `endOp()` is called, minimizing I/O.
- **Instance isolation**: Each MCP process writes with a unique `instance_id` (auto-derived from parent PID, overridable via `MODLENS_INSTANCE_ID`).
- **`traceWrap`**: At `trace` level, `traceWrap()` decorates MCP tool handlers to log input/output without modifying tool logic.

### Schema (activity.db)

| Table | Purpose |
|-------|---------|
| `operations` | Operation start/end with status, duration, progress |
| `events` | Per-event log entries with level, operation FK, timestamp |
| `instances` | MCP process metadata (start time, parent PID) |

---

## Parallelism (`src/parallel.ts`)

Provides concurrency-controlled `pMap()` for I/O-heavy operations.

### Design

- **`resolveParallelism()`**: Reads `MODLENS_PARALLEL` and the detected DB backend to produce a limits object with per-category concurrency: `diskReads`, `dbWrites`, `embeds`, `jarIngests`, `jvmProcesses`.
- **Backend-aware**: Postgres gets full parallelism, PGlite moderate, SQLite reads-only.
- **Phase A / Phase B pattern**: Tools read files in parallel (Phase A), then write to the DB in parallel or batched (Phase B). This maximizes throughput without lock contention.
- **Batch inserts**: When `MODLENS_BATCH_INSERT=1`, Phase B uses `createMany` instead of per-row upserts.

---

## Dashboard (`src/dashboard/`)

A standalone HTTP dashboard for viewing operations, logs, DB stats, and settings. Runs as a separate process from the MCP server.

### Architecture

| File | Role |
|------|------|
| `server.ts` | `node:http` server with routing, SSE, static file serving |
| `data.ts` | Reads from `activity.db` (via `better-sqlite3`) + main Prisma DB |
| `db.ts` | Low-level SQLite queries for the dashboard |
| `views/*.ts` | Server-rendered HTML templates (one per page) |
| `fragments/*.ts` | HTMX partial fragments for live updates |
| `public/` | Vendored htmx 2.0.4 + htmx-ext-sse 2.2.2 |

### Communication

- Dashboard reads `activity.db` in **readonly** mode — no writes to the logger's database.
- SSE endpoint (`/sse/logs`) polls `activity.db` every 200ms for new events.
- The only write operation is log pruning (`POST /api/prune-logs`), which opens a separate read-write connection.

---

## Platform adapters

Modrinth and CurseForge lookups are implemented as platform adapters (`src/platform-adapter.ts`). Each adapter implements a `lookup(hashes)` method that accepts `{ sha512, murmur2 }` and returns a `PlatformHit | null`.

Adapters are tried in parallel after ingestion. Results are merged into the mod's metadata JSON column.

### modpacks.ch (CreeperHost)

The `modpacks_ch` tool uses the [modpacks.ch](https://www.modpacks.ch) public API — a free service provided by [CreeperHost](https://www.creeperhost.net). This API covers both the FTB and CurseForge pack namespaces and requires no authentication. A custom `User-Agent` header is set per the modpacks.ch team's request for usage tracking.

### misode

[misode](https://github.com/misode) is an independent developer who maintains **[mcmeta](https://github.com/misode/mcmeta)** — a version-controlled repository of Minecraft data files. The `mc_data`, `mc_files`, and `mc_registry` tools fetch all their data from this repo via GitHub raw content URLs.

### mcsrc.dev (FabricMC)

[mcsrc.dev](https://mcsrc.dev) is a Minecraft source browser built by the [FabricMC team](https://github.com/FabricMC). Its class analysis, `@Inject`/`@Shadow` target generation, and source search features directly inspired the `mc_source` tool.

---

## Default seeded data sources

The `docs seed` and `primers seed` commands populate the database with content from these community projects:

| Source | What's seeded |
|--------|--------------|
| [Fabric Wiki](https://fabricmc.net/wiki) | Class docs, Mixin/AW tutorials, API guides (FabricMC team) |
| [Yarn mappings](https://github.com/FabricMC/yarn) | Fabric mapping namespace reference |
| [NeoForge docs](https://docs.neoforged.net) | Events, capabilities, registries, networking, AT, Mixin, tags, config, data maps |
| [NeoForge CHANGELOG](https://github.com/neoforged/NeoForge) | Migration primers for 1.20.1 → 26.1.2 |
| [MinecraftForge CHANGELOG](https://github.com/MinecraftForge) | Pre-fork migration primers for 1.18.2 → 1.20.1 |
| [ApexModder](https://github.com/ApexModder) | NeoForge update primers |
| [Curios API wiki](https://github.com/TheIllusiveC4/Curios/wiki) | Curios custom equipment slot API reference (TheIllusiveC4) |
| [ParchmentMC](https://parchmentmc.org) | Parchment parameter name mappings reference |

---

## Security

Path validation, network hardening, and input sanitization are applied at tool boundaries. See [[Security]] for full details including configurable env var overrides.

Key layers:
- **`assertJarPath()`** — validates JAR file inputs exist and have `.jar` extension
- **`validatePath()`** — prevents path traversal in extracted/cached files
- **URL allowlists** — source downloads restricted to GitHub/GitLab/Codeberg/Bitbucket; primer URLs restricted to known doc hosts
- **Zip-slip protection** — archive entries validated before extraction
- **`validateDbId()` / `validateClassName()`** — input sanitization at all bytecode tool entry points

---

## Environment variable reference

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATABASE_URL` | — | Required. Backend prefix determines driver |
| `MODLENS_PROFILE` | — | Set by wizard. Informational only |
| `OLLAMA_URL` | `http://localhost:11434` | Enables semantic search when reachable |
| `OLLAMA_EMBED_MODEL` | `nomic-embed-text` | Model used for all embeddings |
| `OLLAMA_EMBED_DIM` | `768` | Must match model output dimension |
| `CURSEFORGE_API_KEY` | — | Enables `sync_curseforge` and CurseForge pack sync |
| `MODRINTH_TOKEN` | — | Higher Modrinth rate limits |
| `MODLENS_BACKUP_DIR` | `~/.modlens-backups` | Override backup directory |
| `MODLENS_REPORT_ALLOWED_EXTENSIONS` | `.md,.markdown,.txt` | Extra allowed report file extensions |
| `MODLENS_REPORT_BLOCKED_PATHS` | (system dirs) | Extra blocked path prefixes for report saves |
| `MODLENS_REPORT_ALLOW_ANY_PATH` | — | Set `1` to disable report save validation |
| `MODLENS_PRIMER_ALLOWED_HOSTS` | (16 doc hosts) | Extra allowed primer URL hostnames |
| `MODLENS_PRIMER_ALLOW_ANY_HTTPS` | — | Set `1` to allow any HTTPS primer URL |
| `JAVA_HOME` | auto-detected | Override JDK path |
| `DEBUG` | — | Set any value to enable Prisma query logging |

---

Back to [[Home]] | [[Setup]] | [[Tool-Reference]]
