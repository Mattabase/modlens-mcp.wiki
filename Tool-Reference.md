# Tool Reference

All 24 MCP tools and their actions. Every tool takes a required `action` parameter plus action-specific optional params.

---

## 1. `mod` — Mod Database, Decompile & Source

| action | Key params | Description |
|--------|-----------|-------------|
| `ingest` | jarPath, skipSource | Add a JAR to the database. Accepts Windows paths (`C:\mods\foo.jar`) and WSL paths (`/mnt/c/mods/foo.jar`) |
| `list` | loader, mcVersion, hasMixins, decompiled, limit | List mods |
| `get` | modId | Full metadata for a mod |
| `search` | query, loader, mcVersion, limit | Search by name/description |
| `stats` | — | DB statistics |
| `dependencies` | modId, recursive | Dependency list |
| `dep_graph` | mcVersion | Full requires/requiredBy graph |
| `version_conflicts` | — | Detect duplicate modIds + unsatisfied deps |
| `source_urls` | query | GitHub/GitLab URLs from manifests |
| `decompile` | dbId, force | Bulk decompile JAR via Vineflower (background) |
| `decompile_status` | dbId | Poll background decompile job |
| `decompile_class` | dbId, className | Decompile a single class on demand |
| `source` | dbId, path | Browse or read decompiled source tree |
| `search_source` | query, dbId, isRegex, limit | Text/regex search across decompiled source |
| `reindex` | dbId? | Re-index class names |
| `batch_ingest` | directory, skipSource, indexClasses | Ingest all JARs in a directory |
| `batch_decompile` | — | Decompile all not-yet-decompiled mods with concurrency control |
| `index_fts` | dbId | Index decompiled mod source for BM25/FTS search. Works for all loaders (NeoForge, Fabric, Forge, Quilt). **No Ollama required.** Also run automatically as the first step of `index_semantic`. |
| `search_indexed` | dbId, query, limit? | Fast BM25-ranked FTS search over indexed mod source (PostgreSQL `ts_rank` or SQLite FTS5 `ORDER BY rank`) |
| `index_semantic` | dbId, batchSize? | Embed decompiled source into pgvector (batched, resumable — requires Ollama). Also populates FTS index as a side-effect. |
| `search_semantic` | dbId, query, limit? | Semantic source search using Ollama + pgvector (requires Ollama) |
| `get_paths` | dbId | Return `jarPath`, `decompPath` (null if not yet decompiled), and `cacheRoot` so the agent can grep/search files natively |

---

## 2. `mod_bytecode` — Mod JAR Class Analysis

> **For ingested mods only.** Requires `dbId` or `modId` of a mod already in the database. For vanilla Minecraft classes (`net/minecraft/...`), use [`mc_source`](#6-mc_source--vanilla-mc-source--validation) instead.
>
> `modId` accepts either a numeric DB id (e.g. `204`) or a string mod identifier (e.g. `"polylib"`) — string IDs are resolved via DB lookup automatically.

| action | Key params | Description |
|--------|-----------|-------------|
| `search_class` | dbId, query | Find class by name (CamelCase/prefix/substring) |
| `class_members` | dbId, className | Methods/fields with `@Inject` targets, `@Shadow`, AT/AW strings |
| `bytecode` | dbId, className | Raw `javap` output |
| `find_refs` | dbId, target | Classes referencing a class/method/field within one mod JAR |
| `cross_refs` | target, mcVersion?, loader?, limit | Which mods in the DB reference a given class/method/field — cross-mod coupling analysis |
| `inheritance` | dbId, className | Superclass, interfaces, subclasses, implementors |
| `diff` | dbIdA, dbIdB | Added/removed classes between two mod versions |
| `diff_detailed` | dbIdA, dbIdB • Optional: packages[], limit (maxClasses), semantic, cache, force | AST-level diff — method signature changes, field type changes, breaking-change flags per class. `cache=true` reads from / writes to DB. `force=true` recomputes and overwrites cache. `semantic=true` adds cosine similarity (requires `index_semantic` to have been run first — does **not** require Ollama at query time). Set env `AUTO_CACHE_MOD_DIFFS=1` to cache all calls automatically. |
| `cache_diff` | dbIdA, dbIdB • Optional: packages[], limit, semantic, force | Same as `diff_detailed` but always reads/writes DB cache (`force` defaults true — always recomputes). Use to pre-warm the cache. |
| `find_implementors` | target, modId?, limit, transitive? | Find mod classes extending/implementing a target. Set `transitive=true` to walk the full BFS inheritance chain |
| `scan_registrations` | dbId | Scan for registration patterns — DeferredRegister, `@SubscribeEvent`, commands, keybindings, network payloads, config builders |
| `annotated_by` | annotation, modId?, limit | Find all classes annotated with a given annotation across the DB. Works without decompilation |
| `event_listeners` | event, modId?, limit | Find `@SubscribeEvent` methods listening to a specific event class across the DB |
| `optional_integrations` | dbId | Detect optional/conditional mod integrations (JEI, Jade, REI, Curios, etc.) via bytecode reference analysis |
| `network_payloads` | dbId | Inventory all network packet/payload classes — CustomPacketPayload implementors, StreamCodec types, channel registrations |
| `config_schema` | dbId | Extract config key schema from ModConfigSpec/ForgeConfigSpec/ClothConfig builder classes |

---

## 3. `mod_mixins` — Mixin & Access Transformer Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `targets` | modId | MC classes a mod injects into |
| `resolve` | dbId | Parse `@Mixin` bytecode → update DB |
| `conflicts` | targetClass | All mods injecting into the same MC class |
| `targets_in_package` | packagePrefix, mcVersion? | Find all mods whose mixin targets fall under a given package prefix |
| `at_conflicts` | mcVersion?, loader? | Find AT/AW entries shared by 2+ mods — highlights access-level disagreements |
| `at_entries` | dbId | NeoForge/Forge AT entries |
| `aw_entries` | dbId | Fabric/Quilt AW entries |

---

## 4. `platform` — Modrinth/CurseForge Sync & Search

| action | Key params | Description |
|--------|-----------|-------------|
| `sync_modrinth` | dbId | SHA-512 lookup → store project ID + source URL |
| `sync_curseforge` | dbId | Murmur2 fingerprint lookup (needs `CURSEFORGE_API_KEY`) |
| `check_updates` | dbId | Check both platforms for newer versions |
| `batch_sync` | syncModrinth, syncCurseforge, downloadSources, modIdFilter, limit | Bulk sync all unmatched mods |
| `download_source` | dbId | Download GitHub/GitLab source ZIP |
| `search` | query, loader?, mcVersion?, limit? | Unified search across both Modrinth and CurseForge — results are deduplicated by slug and sorted by download count. Returns `UnifiedSearchHit[]` with name, slug, description, platform, projectId, downloads, url |
| `batch_check_updates` | mcVersion?, loader?, modIdFilter?, limit? | Check ALL linked mods for newer versions on Modrinth and CurseForge in one pass. Returns per-mod update info with current vs latest version and download URLs. Throttled to 5 concurrent checks |

---

## 5. `mc_versions` — Loader Version Management

| action | Key params | Description |
|--------|-----------|-------------|
| `list_mc` | type=release\|snapshot\|all | MC versions from Mojang Piston Meta |
| `list_neoforge` | mcVersion, limit | NeoForge versions from Maven |
| `list_fabric` | mcVersion, limit | Fabric API versions from Modrinth |
| `ingest_neoforge` | version, skipIndex | Download + ingest a NeoForge JAR |
| `ingest_fabric` | version, skipIndex | Download + ingest a Fabric API JAR |

---

## 6. `mc_source` — Vanilla MC Source & Validation

> **Use this for vanilla Minecraft classes** (`net/minecraft/...`). Do NOT use `mod_bytecode` for vanilla classes. Requires `version` param (e.g. `"1.21.1"` or `"26.1.2"`).

JARs are downloaded from Mojang's CDN on first use and cached to `~/.modlens-cache/`.

| action | Key params | Description |
|--------|-----------|-------------|
| `search_class` | version, query | Find class by name (CamelCase/prefix/substring) |
| `get_source` | version, className, startLine, endLine, maxLines | Read decompiled source with optional line range |
| `bytecode` | version, className | Raw `javap` output |
| `class_members` | version, className | Methods/fields with `@Inject` targets, `@Shadow`, AW strings |
| `find_refs` | version, target | Classes referencing a class/method/field |
| `inheritance` | version, className | Superclass, interfaces, subclasses, implementors |
| `diff` | versionA, versionB | Added/removed classes between MC versions |
| `diff_detailed` | versionA, versionB • Optional: packages[], limit (maxClasses), force, semantic, cache | AST-level diff — method signature changes, field type changes, breaking-change flags per class. `cache=true` (default) reads from / writes to DB; set `cache=false` to skip. `semantic=true` adds cosine similarity score (requires `index_semantic` to have been run first — does **not** require Ollama at query time). |
| `decompile` | version, force | Bulk decompile MC JAR (background) |
| `decompile_status` | version | Poll bulk decompile job |
| `search_code` | version, query, searchType, isRegex, limit | Regex/text search across MC source |
| `index` | version, force | Index decompiled MC into PostgreSQL FTS |
| `search_indexed` | version, query, limit | Fast FTS search |
| `search_events` | version, query?, modloader? | Find Event subclasses. `modloader=minecraft` searches vanilla; `modloader=neoforge\|fabric\|fabric-api` searches that loader's ingested source |
| `validate_aw` | content, mcVersion | Validate Access Widener against MC JAR |
| `analyze_mixin` | source, mcVersion | Parse + validate a Mixin class |
| `index_semantic` | version, batchSize? | Embed indexed source files into pgvector (batched, resumable — requires Ollama) |
| `search_semantic` | version, query, limit? | Semantic class search using Ollama + pgvector (requires Ollama) |
| `get_paths` | version | Return `jarPath`, `decompPath`, `indexPath`, and `cacheRoot` so the agent can search files natively with grep/rg/find |

---

## 7. `mappings` — Name Mappings & Parchment

| action | Key params | Description |
|--------|-----------|-------------|
| `find` | symbol, version, sourceNs, targetNs | Translate between official/intermediary/yarn/mojmap |
| `remap` | inputJar, outputJar, version, toMapping | Remap mod JAR using TinyRemapper. `inputJar` is validated via `assertJarPath`; `outputJar` must end with `.jar` |
| `parchment` | className, mcVersion | Community parameter names/javadocs for a class |
| `list_parchment` | mcVersion | Available Parchment builds |
| `parchment_summary` | mcVersion | Parchment coverage summary |

---

## 8. `docs` — Documentation Database

| action | Key params | Description |
|--------|-----------|-------------|
| `ingest` | entries[] | Add/update doc entries |
| `seed` | — | Populate built-in defaults |
| `get` | query | Look up by class name or keyword |
| `search` | query, category, namespace | Full-text search |
| `semantic_search` | query, limit | Meaning-based search using Ollama + pgvector (requires Ollama) |
| `list` | category, namespace, tag, limit | List all entries |
| `delete` | id | Remove by DB id |
| `backfill_embeddings` | — | Generate/refresh vector embeddings for all doc entries (requires Ollama) |

---

## 9. `primers` — Version Migration Guides

| action | Key params | Description |
|--------|-----------|-------------|
| `ingest` | entries[] | Add migration guide entries |
| `seed` | — | Populate built-in NeoForge/Forge/Fabric guides |
| `get` | id | Get primer by DB id |
| `by_version` | fromVersion, toVersion, modloader | All guides covering a version span |
| `search` | query, modloader, fromVersion, toVersion, limit | Full-text search |
| `semantic_search` | query, limit | Meaning-based search using Ollama + pgvector (requires Ollama) |
| `list` | modloader, limit | List all primers |
| `delete` | id | Remove by DB id |
| `backfill_embeddings` | — | Generate/refresh vector embeddings for all primer entries (requires Ollama) |

---

## 10. `mc_registry` — MC Registry & Meta Data

| action | Key params | Description |
|--------|-----------|-------------|
| `blocks` | version | Block state property definitions |
| `commands` | version | Full Brigadier command tree |
| `registries` | version, registry? | All registry keys, or entries for one registry |
| `sounds` | version | sounds.json — all sound events |
| `item_components` | version | Data-driven item component definitions |
| `registry_entries` | registry, version | Full entry list from registries branch |
| `mcmeta_versions` | filter=release\|snapshot\|all | All MC versions tracked by misode/mcmeta |

---

## 11. `mc_data` — Vanilla Data Browser

| action | Key params | Description |
|--------|-----------|-------------|
| `tags` | version, registry, tagId, namespace | Browse vanilla tags |
| `find_tags_for` | entry, registry, version, namespace | Reverse tag lookup |
| `recipes` | version, type, outputItem | List recipes |
| `get_recipe` | recipeId, version | Recipe JSON |
| `find_recipes_for` | item, version | Reverse recipe lookup by output item |
| `loot_tables` | version, category | List loot tables |
| `get_loot_table` | path, version | Loot table JSON |
| `lang` | version, filter, limit | Search en_us.json |
| `blockstate` | block, version | Blockstate variant/model mapping |
| `model` | modelPath, version, resolveParents | Model JSON with parent chain |
| `model_tree` | modelPath, version | Full model inheritance with merged textures |
| `biomes` | version | List all biomes |
| `get_biome` | biomeId, version | Biome worldgen JSON |
| `damage_types` | version | All damage types with JSON |
| `enchantments` | version | List all enchantments |
| `get_enchantment` | id, version | Enchantment JSON |
| `advancements` | version, category | List advancements |
| `get_advancement` | id, version | Advancement JSON |
| `structures` | version | List worldgen structures |
| `get_structure` | id, version | Structure JSON |
| `particles` | version | List all particles |
| `entity_attributes` | version | List entity attribute definitions |

---

## 12. `mc_files` — MC File Access via misode/mcmeta

| action | Key params | Description |
|--------|-----------|-------------|
| `get_data` | filePath, version | Raw file from data/ branch |
| `get_asset` | filePath, version | Raw file from assets/ branch |
| `list_files` | dirPath, version, branch | List files in a directory. **All three params required.** branch=`data`\|`assets`\|`registries`\|`summary`\|`diff`\|`atlas` |
| `diff` | filePath, versionA, versionB, branch? | Diff a file between two MC versions |
| `atlas` | version, atlas? | Texture atlas JSON |
| `raw` | ref, filePath | Raw file from any mcmeta branch |
| `compare` | versionA, versionB, branch? | High-level version comparison |
| `changelog` | version, branch? | Version changelog |

---

## 13. `mod_jar` — Mod JAR Generic File Access

| action | Key params | Description |
|--------|-----------|-------------|
| `list_files` | modId, prefix? | List files inside JAR, optionally scoped to a path prefix |
| `get_file` | modId, path | Read any JAR file by internal path — JSON parsed automatically |
| `lang` | modId, filter?, limit | Translation strings from en_us.json |
| `sounds` | modId, namespace? | sounds.json — all registered sound events |
| `atlas` | modId, atlas?, namespace? | Texture atlas JSON |
| `registry_entries` | modId, type?, filter?, limit | Items/blocks/entities/sounds/etc. registered by a mod via lang key inspection — no decompilation needed |
| `manifest` | modId | Mod loader manifest (neoforge.mods.toml, fabric.mod.json, etc.) |
| `list_configs` | modId | Default config files shipped inside the JAR |
| `get_config` | modId, path | Read a specific config file from the JAR |

---

## 14. `mod_data` — Mod Structured Data

Four top-level actions:

| action | Key params | Description |
|--------|-----------|-------------|
| `list` | modId, type, namespace?, filter? | List all items of a data type in a mod JAR |
| `get` | modId, type, id or modelPath, namespace? | Fetch full JSON for a specific item |
| `diff` | dbIdA, dbIdB, dataType? | Compare data files between two mod versions — shows added/removed/changed |
| `trace_item` | itemId, maxDepth? | Recursively build the full crafting dependency tree for an item across all mods |

Supported `type` values: `recipe` `loot_table` `advancement` `blockstate` `model` `biome` `structure` `data_tag` `particle` `damage_type` `enchantment` `configured_feature` `placed_feature` `structure_set` `noise` `density_function` `processor_list` `template_pool` `dimension_type` `dimension` `trim_material` `trim_pattern` `painting_variant` `wolf_variant` `cat_variant` `chat_type`

---

## 15. `mod_tags` — Cross-Mod Tag Indexing

| action | Key params | Description |
|--------|-----------|-------------|
| `index` | modId | Index tags from one mod |
| `index_all` | — | Index tags from all ingested mods |
| `namespaces` | — | List all tag namespaces and registries present |
| `contributors` | tagPath, registry? | Which mods contribute to a specific tag |
| `expand` | tagPath, registry?, maxDepth? | Recursively unfurl a tag through all nested `#tag` refs into a flat member list |
| `mod_list` | modId, registry? | All tags registered by a specific mod |
| `find_conflicts` | registry? | Find `replace:true` conflicts across all mods |
| `search` | query, registry?, limit | Search tag paths by substring |

---

## 16. `mixin_scan` — Cross-Mod Mixin Conflict Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `list_mods_with_mixins` | mcVersion | All mods with resolved mixin targets |
| `conflict_matrix` | mcVersion | Full matrix of shared MC targets |
| `class_detail` | targetClass, mcVersion | All mods injecting into a class, by method |
| `hotspots` | mcVersion, limit | Most-targeted MC classes across all mods |
| `batch_resolve` | mcVersion | Parse `@Mixin` bytecode for all un-resolved mods |

---

## 17. `gradle` — Gradle Build File Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `get` | dbId | Show Gradle build files for a mod |
| `search` | query, dbId? | Search Gradle files across all mods |
| `compare` | dbIdA, dbIdB | Diff Gradle dependencies between two mods |

---

## 18. `reports` — Markdown Report Generation

Uses a `report` parameter (not `action`). All reports accept an optional `savePath` to write the report to disk.

> **Save path validation:** `savePath` must use an allowed extension (`.md`, `.markdown`, `.txt` by default) and cannot target system directories. See [[Security#report-save-paths]] for override env vars.

| report | Key params | Description |
|--------|-----------|-------------|
| `mixin_conflicts` | mcVersion?, loader?, minConflicts? | Cross-mod mixin conflict matrix |
| `tag_conflicts` | registry? | `replace:true` tag conflicts |
| `version_conflicts` | — | Duplicate modIds and unsatisfied dependencies |
| `mod_overview` | modId | Full overview report for a single mod |
| `gradle_deps` | groupFilter?, modIdFilter? | Gradle dependency comparison |
| `pack_compat` | mcVersion?, loader?, dbIds? | One-shot pack audit — mixin + AT/AW + tag + dep issues in one report |
| `dep_graph` | mcVersion?, modId? | Full mod dependency graph with Mermaid diagram |
| `sidedness` | mcVersion?, loader? | Classify all mods as client_only / client_optional / common / server_only |
| `mod_complexity` | mcVersion?, loader? | Rank mods by class count + mixin + AT/AW footprint |
| `pack_changelog` | oldIds, newIds | Diff two pack snapshots — added/removed/updated mods |

---

## 19. `pack_tools` — Modpack Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `asset_conflicts` | assetType?, mcVersion?, loader?, limit? | Find `assets/` paths shipped by 2+ mods — textures, models, sounds, shaders. Last-loaded mod silently wins |
| `vanilla_overrides` | overrideType?, dataSubtype?, mcVersion?, loader? | Find mods overriding `data/minecraft/` or `assets/minecraft/` — vanilla recipes, loot tables, textures |
| `sidedness` | modId | Determine if a single mod is client_only / client_optional / common / server_only |
| `pack_sidedness` | mcVersion?, loader? | Classify all mods in the DB by sidedness in one pass |
| `complexity` | mcVersion?, loader? | Class/mixin/AT/AW complexity score per mod — ranked for perf/crash triage |
| `pack_changelog` | oldIds, newIds | Diff two pack snapshots by DB id lists — added/removed/updated mods |
| `data_conflicts` | dataType?, mcVersion?, loader?, limit? | Find `data/` paths (recipes, loot_tables, advancements, etc.) shipped by 2+ mods — last-loaded mod silently wins |
| `pack_graph` | mcVersion?, loader? | Build a dependency + mixin-overlap graph across all ingested mods. Returns nodes (mods) and edges (dependency/mixin overlap relationships) suitable for visualization |
| `config_diff` | configDir, mcVersion?, loader? | Compare a modpack's on-disk `config/` directory against default configs bundled in mod JARs. Identifies modified, unchanged, custom (no JAR default), and missing (JAR default not on disk) configs |
| `health` | mcVersion?, loader? | One-shot modpack health overview — mod count, loader/version breakdown, missing deps (top 10), mixin hotspots (classes hit by 3+ mods), tag conflicts, platform link stats. Use as a fast starting point before drilling into specific actions |

`assetType` filter: `textures` \| `models` \| `sounds` \| `blockstates` \| `shaders` \| `all`
`dataType` filter: `recipe` \| `loot_tables` \| `advancements` \| `tags` \| `structures` \| `all`
`configDir`: absolute path to the modpack's `config/` directory (e.g. `C:/modpacks/mypack/config`)

---

## 20. `kubejs` — KubeJS Script Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `index` | scriptsDir | Scan a KubeJS scripts directory — produces a per-file breakdown of which event categories are touched (recipes, loot, tags, item/block registration, worldgen, etc.) |
| `search` | scriptsDir, query, limit? | Full-text search across all scripts in a directory |
| `semantic_search` | scriptsDir, query, limit? | Meaning-based search across KubeJS scripts using Ollama embeddings (requires Ollama). Results are cached in memory (up to 500 entries) for fast repeat queries |

`scriptsDir`: absolute path to the `kubejs/` folder or a subfolder like `kubejs/server_scripts/`

---

## 21. `modpacks_ch` — Modpack Search, Sync & Tracking

Browse and sync modpacks from the [modpacks.ch](https://www.modpacks.ch) public API — a service by [CreeperHost](https://www.creeperhost.net). Thanks to CreeperHost for providing this free API. Covers both the FTB and CurseForge namespaces. No API key required.

### Search & browse

| action | Key params | Description |
|--------|-----------|-------------|
| `search` | query, namespace?, limit? | Search FTB and CurseForge packs. Returns `ftbPacks` (FTB ids) and `cfPacks` (CurseForge ids) |
| `featured` | limit? | List featured FTB packs |
| `info` | packId, namespace? | Pack metadata + version list (name, MC version, modloader, installs, authors) |
| `manifest` | packId, versionId, namespace? | Full file manifest for a specific version — all mods, configs, scripts, cf-extract ZIPs |
| `search_ftb_mods` | query, limit? | Search the FTB mod index (returns CF int and/or Modrinth string IDs). **Auto-enriches** results with name, synopsis, installs for the first 20 hits — no follow-up calls needed |
| `ftb_mod_info` | modId, mcVersionFilter?, loader? | Full metadata for a single mod: versions with direct CDN download URLs, MC version support, loader, sha1. Optionally filter to specific MC version / loader |

### Individual mod download (no API key needed)

| action | Key params | Description |
|--------|-----------|-------------|
| `download_mod` | modId, mcVersionFilter?, loader?, fileId?, force? | Download a single mod JAR from the modpacks.ch CDN and ingest it into ModLens. Uses CF CDN URLs — no CurseForge API key required. `fileId` pins an exact CF file ID; `force=true` re-downloads a cached file |

### Sync

| action | Key params | Description |
|--------|-----------|-------------|
| `sync_pack_mods` | packId, versionId, namespace?, fileTypes?, skipServer?, skipOptional?, concurrency? | Download + ingest JARs from the manifest. Records **all** manifest files into `pack_files` (including non-downloaded ones with `status=not_synced`). Returns `packVersionDbId` |
| `download_overrides` | packId, versionId, namespace?, force? | Download the full CF pack ZIP (overrides bundle) and extract it to the local cache — gives you `config/`, `kubejs/`, `defaultconfigs/`, etc. Updates the `cf-extract` `pack_file` row to `status=extracted`. |

`fileTypes` default: `["mod","resource"]`. `concurrency` default: `3`. `namespace` default: `"ftb"`.

### Pack membership queries

| action | Key params | Description |
|--------|-----------|-------------|
| `list_pack_versions` | namespace?, packId? | List all pack versions recorded in the DB — shows pack name, MC version, modloader, sync date |
| `list_pack_files` | packVersionDbId? OR (namespace + packId + versionId), fileType? | List every file recorded for a pack version. Filter by `fileType` (mod, resource, config, cf-extract). Shows `status` and `modId` for each file |
| `find_mod_in_packs` | modDbId? OR cfProject? | Find every pack version that contains a given mod. Look up by ModLens DB id or CurseForge project id |

### Notes

- **FTB packs** (`namespace=ftb`): mod files have direct CDN URLs in the manifest.
- **CurseForge packs** (`namespace=curseforge`): mod files have `url: ""` — download URL is reconstructed from the embedded `curseforge.file` id.
- **Shader packs** are listed as `type=mod` by CurseForge but are `.zip` files — they get `status=downloaded_zip` and are not ingested as mods.
- **`cf-extract`** is the full CF pack ZIP containing `overrides/` (`config/`, `kubejs/`, `defaultconfigs/`, etc.) plus `manifest.json` and `modlist.html`. No mod JARs. Use `download_overrides` to fetch and extract it.

---

## 22. `analyze_crash_log` — Crash Log Triage

Paste a NeoForge/Forge/Fabric crash log. Cross-references stack frames against the `ModClass` index and returns suspect mods ranked by frame count. Includes a coverage warning if the class index is sparse.

CLI equivalent: `crash-log <logPath>` — reads the file from disk automatically.

| param | Description |
|-------|-------------|
| `logText` | Full text of the crash report or log snippet |

---

## 23. `find_missing_deps` — Missing Dependency Detection

Reads all ingested mods' declared dependencies and checks each dep ID against the ingested modId set. Skips known loader-provided deps (minecraft, neoforge, forge, fabric-api, java, etc.).

CLI equivalent: `missing-deps [--mc-version=] [--loader=]`

| param | Description |
|-------|-------------|
| `mcVersion` | Filter to a specific MC version |
| `loader` | Filter to a specific loader |

---

## 24. `check_mod_compat` — Pre-flight JAR Compatibility Check

Runs a candidate JAR through 5 checks **without requiring it to be ingested first**:
1. Mixin target conflicts with existing mods
2. AT/AW entry overlaps
3. Asset path conflicts
4. Missing declared dependencies
5. Sidedness detection (client_only, common, server_only)

Accepts Windows paths (`C:\mods\foo.jar`) and WSL paths (`/mnt/c/mods/foo.jar`).

CLI equivalent: `compat-check <jarPath> [--mc-version=] [--loader=]`

| param | Description |
|-------|-------------|
| `jarPath` | Absolute path to the candidate mod JAR |
| `mcVersion` | Filter comparison pool to this MC version |
| `loader` | Filter comparison pool to this loader |

---

Back to [[Tool-Guide]] | [[Home]]
