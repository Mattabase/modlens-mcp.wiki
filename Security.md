# Security

modlens runs as a local MCP server with filesystem and network access. This page documents the security hardening applied to tool operations, and the environment variables available to configure security behavior.

---

## Principles

1. **Secure by default** — all protections are active out of the box with no configuration needed
2. **Configurable overrides** — power users can relax restrictions via environment variables when they understand the risks
3. **Defense in depth** — multiple layers of validation (path, extension, URL, hash) at tool boundaries

---

## Path validation

All file path inputs are validated before use. The core validation logic lives in `src/security.ts`.

### JAR paths (`assertJarPath`)

JAR file parameters (`jarPath`, `inputJar`, `outputJar`) are validated to:
- Resolve to an absolute path (no relative traversal)
- End with `.jar` extension
- Actually exist on disk (for input JARs)

Used by: `mod ingest`, `batch_ingest`, `check_mod_compat`, `mappings remap`, all `mod_bytecode` actions that read JARs.

### Report save paths

The `reports` tool's `savePath` parameter is validated to prevent writing to sensitive system locations.

**Default behavior:**
- Only `.md`, `.markdown`, and `.txt` extensions are allowed
- System directories are blocked: `C:\Windows`, `C:\Program Files`, `C:\Program Files (x86)`, `C:\ProgramData` (Windows) and `/etc`, `/usr`, `/bin`, `/sbin`, `/lib`, `/var`, `/boot`, `/sys`, `/proc` (Unix)

**Environment overrides:**

| Variable | Description |
|----------|-------------|
| `MODLENS_REPORT_ALLOWED_EXTENSIONS` | Comma-separated list of additional allowed extensions (e.g. `.html,.json`) |
| `MODLENS_REPORT_BLOCKED_PATHS` | Comma-separated list of additional path prefixes to block |
| `MODLENS_REPORT_ALLOW_ANY_PATH` | Set to `1` to disable all save path validation |

### Path traversal guards

Internal file operations that extract or cache files validate that the resolved output path stays within the expected root directory. This prevents path traversal attacks (`../../etc/passwd`) in:

- **Mod JAR file extraction** (`mod_data get_file`) — resolved path must be under the JAR extraction root
- **mcmeta cache** (`mc_files`, `mc_data`) — resolved cache paths must stay under `MCMETA_CACHE`
- **Mod source browsing** (`mod source`) — path validated against decompiled source root

### Zip-slip protection

Archive extraction (modpack ZIP overrides in `modpacks_ch download_overrides`) validates each entry's resolved path before extraction. Entries that would escape the target directory are rejected.

---

## Network security

### Source download URL validation (`platform download_source`)

Source code downloads are restricted to HTTPS URLs from a fixed allowlist of hosting providers:

| Allowed host | Archive URL pattern |
|-------------|-------------------|
| `github.com` | `https://github.com/{owner}/{repo}/archive/refs/heads/{branch}.zip` |
| `gitlab.com` | `https://gitlab.com/{owner}/{repo}/-/archive/{branch}/{repo}-{branch}.zip` |
| `codeberg.org` | `https://codeberg.org/{owner}/{repo}/archive/{branch}.zip` |
| `bitbucket.org` | `https://bitbucket.org/{owner}/{repo}/get/{branch}.zip` |

- HTTP URLs are rejected
- Hosts not on the allowlist are rejected
- Archive URLs are constructed server-side from the repository URL — user-supplied URLs are never fetched directly
- Downloads use atomic writes (temp file → rename) with cleanup on failure

### Primer URL validation (`primers ingest`, `primers seed`)

Primer entry URLs are validated against a domain allowlist to prevent SSRF.

**Default behavior:**
- Only HTTPS URLs are accepted
- 16 known documentation hosts are allowed (NeoForge docs, Fabric wiki, GitHub, Modrinth, CurseForge, etc.)

**Environment overrides:**

| Variable | Description |
|----------|-------------|
| `MODLENS_PRIMER_ALLOWED_HOSTS` | Comma-separated list of additional allowed hostnames |
| `MODLENS_PRIMER_ALLOW_ANY_HTTPS` | Set to `1` to allow any HTTPS URL (bypass domain check) |

The full default allowlist is exported as `DEFAULT_PRIMER_HOSTS` from `src/tools/primers.ts` and displayed in the setup wizard.

### mcmeta / vanilla data

Resource location components (namespaces, registries, tag IDs) are validated to contain only safe characters (`[a-z0-9_/.-]`) before being used in GitHub raw content URLs. This prevents URL injection via crafted resource identifiers.

---

## Input validation

### Database ID validation (`validateDbId`)

All tool actions that accept a numeric database ID (`dbId`, `dbIdA`, `dbIdB`) validate the input is a positive finite integer before any database query. This prevents NaN, Infinity, negative, or non-integer values from reaching SQL queries.

Used consistently across: `mod_bytecode` (all actions), `mod` (decompile, source, etc.), `platform` (sync, download), `mod_data` (diff).

### Class name validation (`validateClassName`)

Class name parameters are validated for format before use in bytecode analysis operations.

### Platform hash input validation

SHA-512 and Murmur2 hash values are validated before being sent to Modrinth/CurseForge APIs. Invalid formats (wrong length, non-hex characters) are rejected with a descriptive error before any network call is made.

### FTS LIKE metacharacter escaping

Full-text search queries that use SQL `LIKE` patterns (e.g. in `docs search`) escape metacharacters (`%`, `_`, `\`) before interpolation. This prevents user-supplied wildcards from altering query semantics.

---

## API response safety

### `safeJson` helper

All external API calls (Modrinth, CurseForge, modpacks.ch) are wrapped in `safeJson()` which:
- Validates the response `Content-Type` header is `application/json` before parsing
- Returns a typed error instead of crashing on HTML error pages, empty responses, or non-JSON payloads
- Protects against CDN edge cases (e.g. Cloudflare captcha pages returning HTML with a 200 status)

### Error response truncation

Tool error responses include a truncated stack trace (first 3 frames) for debuggability. Full stack traces are never exposed to prevent information leakage.

---

## Resource safety

### SQLite FTS handle lifecycle

All SQLite FTS5 operations (open → query → close) are wrapped in `try/finally` to prevent database handle leaks on error. If a query throws, the handle is still properly closed.

### Embedding text chunking

The `chunkText()` function includes a guard against infinite loops: if the overlap parameter is greater than or equal to the chunk size, it is clamped to zero. This prevents an edge case where the sliding window never advances.

### Embedding cache

KubeJS semantic search caches embeddings in memory. The cache is capped at 500 entries with oldest-first eviction to prevent unbounded memory growth.

---

## File integrity

### SHA-512 hash verification

The `platform sync_modrinth` action uses SHA-512 hashes from Modrinth's API to verify downloaded files match their expected content. Hash mismatches throw a `HashMismatchError`.

---

## Setup wizard security configuration

The setup wizard (`npm run setup`) includes a **Security** section in the automation/advanced configuration that covers:

1. **Primer URL policy** — choose between allowlist-only (default), allowlist + extra domains, or any HTTPS
2. The wizard displays the full default allowlist and lets you add additional trusted domains

---

## Environment variable summary

All security-related environment variables in one place:

| Variable | Default | Description |
|----------|---------|-------------|
| `MODLENS_REPORT_ALLOWED_EXTENSIONS` | `.md,.markdown,.txt` | Extra allowed report file extensions |
| `MODLENS_REPORT_BLOCKED_PATHS` | (system dirs) | Extra blocked path prefixes for report saves |
| `MODLENS_REPORT_ALLOW_ANY_PATH` | — | Set `1` to disable report save validation |
| `MODLENS_PRIMER_ALLOWED_HOSTS` | (16 doc hosts) | Extra allowed primer URL hostnames |
| `MODLENS_PRIMER_ALLOW_ANY_HTTPS` | — | Set `1` to allow any HTTPS primer URL |

---

Back to [[Home]] | [[Setup]] | [[Architecture]]
