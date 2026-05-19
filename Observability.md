# Observability & Performance

ModLens includes optional logging, parallelism, and a built-in dashboard for monitoring operations.

---

## Quick setup

Pick a "+" profile during setup to get sensible defaults:

| Profile | Logging | Parallelism | Batch inserts | Dashboard |
|---------|---------|-------------|---------------|-----------|
| `full+` | info | auto | yes | manual |
| `zero-friction+` | info | auto | yes | manual |
| `lightweight+` | info | reads | yes | manual |
| `standard+` | info | auto | yes | manual |

Or configure manually:

```bash
npx modlens setup   # Pick tasks → Performance & Observability / Dashboard
```

---

## Logging

### Log levels

| Level | What's logged |
|-------|---------------|
| `none` | Nothing (default — zero overhead) |
| `error` | Operation failures only |
| `info` | Operation start/end with duration |
| `debug` | Per-batch progress updates |
| `trace` | Full MCP tool I/O (very verbose) |

Set via `MODLENS_LOG_LEVEL` in `.env` or the setup wizard.

### Where logs go

Logs are written to `~/.modlens/activity.db` (a standalone SQLite database, separate from your main data DB). Each MCP process writes with its own `instance_id`.

### Instance ID

Each MCP server process gets a unique ID (auto-derived from the parent process PID). Override with `MODLENS_INSTANCE_ID` if you run multiple named instances.

---

## Parallelism

### Modes

| Mode | Behavior |
|------|----------|
| `off` | Sequential — safest, current default behavior |
| `reads` | Parallel disk reads, sequential DB writes |
| `auto` | Detect from backend — Postgres: full parallel, PGlite: moderate, SQLite: reads only |
| `<number>` | Fixed concurrency for all operation types |

### Batch inserts

When `MODLENS_BATCH_INSERT=1`, first-time indexing uses `createMany` instead of per-row upserts. Much faster for bulk operations, same result.

### What gets parallelized

| Operation | Controlled by |
|-----------|---------------|
| MC source indexing (disk reads) | `diskReads` |
| MC source indexing (DB writes) | `dbWrites` |
| Mod source FTS indexing | `diskReads` / `dbWrites` |
| Embedding generation | `embeds` |
| JAR ingestion | `jarIngests` |
| JVM class indexing | `jvmProcesses` |
| Batch decompilation | `jvmProcesses` |

---

## Dashboard

A lightweight HTML dashboard for viewing operations, logs, DB stats, and server settings.

### Starting the dashboard

```bash
npx modlens dashboard          # starts on port 3777
npx modlens dashboard --port 4000
```

Or configure via the setup wizard → Dashboard section.

### Dashboard pages

| Page | What it shows |
|------|---------------|
| Operations | Recent operations with status, duration, progress |
| Logs | Event log viewer with level/operation filters |
| Database | Mod count, MC versions, source files, index stats |
| Settings | All env vars and their current values |
| Resources | Disk usage, DB size, Ollama status, Java version |
| Backups | Backup directory listing with restore commands |

### Log retention

Logs older than `MODLENS_LOG_RETENTION_DAYS` (default 30) can be pruned from the dashboard UI or automatically. Set to `0` or unset for 30-day default.

---

## Environment variable reference

| Variable | Values | Default | Set by |
|----------|--------|---------|--------|
| `MODLENS_LOG_LEVEL` | `none\|error\|info\|debug\|trace` | `none` | setup wizard (perf section) |
| `MODLENS_PARALLEL` | `off\|reads\|auto\|<N>` | `off` | setup wizard (perf section) |
| `MODLENS_BATCH_INSERT` | `1` or unset | unset (off) | setup wizard (perf section) |
| `MODLENS_INSTANCE_ID` | string or unset | auto-detect | setup wizard (perf section) |
| `MODLENS_DASHBOARD` | `skip\|manual` | `skip` | setup wizard (dashboard section) |
| `MODLENS_DASHBOARD_PORT` | number | `3777` | setup wizard (dashboard section) |
| `MODLENS_LOG_RETENTION_DAYS` | number or unset | `30` | setup wizard (dashboard section) |
| `MODLENS_BACKUP_DIR` | path or unset | `~/.modlens-backups` | setup wizard (dashboard section) |

---

## Customizing a "+" profile

When you pick a "+" profile, the wizard asks:

```
◆ Use Full power + Observability defaults, or customize which steps run?
  ● Use defaults
  ○ Customize
```

- **Use defaults** → preset values written silently (log=info, parallel=auto, etc.)
- **Customize** → multiselect shows all profile sections; toggle what you want

If you customize, the profile is stored as e.g. `full+:tweaked` so the settings page reflects this.

You can always reconfigure later: `npx modlens setup` → Pick tasks → Performance & Observability.
