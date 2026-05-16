# Tool Reference

All 18 MCP tools and their actions. Every tool takes a required `action` parameter plus action-specific optional params.

---

## 1. `mod` — Mod Database, Decompile & Source

| action | Key params | Description |
|--------|-----------|-------------|
| `ingest` | jarPath, skipSource | Add a JAR to the database |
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

---

## 2. `mod_bytecode` — Mod JAR Class Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `search_class` | dbId, query | Find class by name (CamelCase/prefix/substring) |
| `class_members` | dbId, className | Methods/fields with `@Inject` targets, `@Shadow`, AT/AW strings |
| `bytecode` | dbId, className | Raw `javap` output |
| `find_refs` | dbId, target | All classes referencing a class/method/field |
| `inheritance` | dbId, className | Superclass, interfaces, subclasses |
| `diff` | dbIdA, dbIdB | Added/removed classes between two mod versions |
| `find_implementors` | target, modId?, limit | Find mod classes extending/implementing a target across the DB |

---

## 3. `mod_mixins` — Mixin & Access Transformer Analysis

| action | Key params | Description |
|--------|-----------|-------------|
| `targets` | modId | MC classes a mod injects into |
| `resolve` | dbId | Parse `@Mixin` bytecode → update DB |
| `conflicts` | targetClass | All mods injecting into the same MC class |
| `at_entries` | dbId | NeoForge/Forge AT entries |
| `aw_entries` | dbId | Fabric/Quilt AW entries |

---

## 4. `platform` — Modrinth/CurseForge Sync

| action | Key params | Description |
|--------|-----------|-------------|
| `sync_modrinth` | dbId | SHA-512 lookup → store project ID + source URL |
| `sync_curseforge` | dbId | Murmur2 fingerprint lookup (needs `CURSEFORGE_API_KEY`) |
| `check_updates` | dbId | Check both platforms for newer versions |
| `batch_sync` | syncModrinth, syncCurseforge, downloadSources, modIdFilter, limit | Bulk sync all unmatched mods |
| `download_source` | dbId | Download GitHub/GitLab source ZIP |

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

Fully replaces mcsrc-mcp. JARs are downloaded from Mojang's CDN on first use and cached to `~/.modlens-cache/`.

| action | Key params | Description |
|--------|-----------|-------------|
| `search_class` | version, query | Find class by name (CamelCase/prefix/substring) |
| `get_source` | version, className, startLine, endLine, maxLines | Read decompiled source with optional line range |
| `bytecode` | version, className | Raw `javap` output |
| `class_members` | version, className | Methods/fields with `@Inject` targets, `@Shadow`, AW strings |
| `find_refs` | version, target | Classes referencing a class/method/field |
| `inheritance` | version, className | Superclass, interfaces, subclasses, implementors |
| `diff` | versionA, versionB | Added/removed classes between MC versions |
| `decompile` | version, force | Bulk decompile MC JAR (background) |
| `decompile_status` | version | Poll bulk decompile job |
| `search_code` | version, query, searchType, isRegex, limit | Regex/text search across MC source |
| `index` | version, force | Index decompiled MC into PostgreSQL FTS |
| `search_indexed` | version, query, limit | Fast FTS search |
| `search_events` | version, query?, modloader? | Find Event subclasses in decompiled source |
| `validate_aw` | content, mcVersion | Validate Access Widener against MC JAR |
| `analyze_mixin` | source, mcVersion | Parse + validate a Mixin class |

---

## 7. `mappings` — Name Mappings & Parchment

| action | Key params | Description |
|--------|-----------|-------------|
| `find` | symbol, version, sourceNs, targetNs | Translate between official/intermediary/yarn/mojmap |
| `remap` | inputJar, outputJar, version, toMapping | Remap mod JAR using TinyRemapper |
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
| `list` | category, namespace, tag, limit | List all entries |
| `delete` | id | Remove by DB id |

---

## 9. `primers` — Version Migration Guides

| action | Key params | Description |
|--------|-----------|-------------|
| `ingest` | entries[] | Add migration guide entries |
| `seed` | — | Populate built-in NeoForge/Forge/Fabric guides |
| `get` | id | Get primer by DB id |
| `by_version` | fromVersion, toVersion, modloader | All guides covering a version span |
| `search` | query, modloader, fromVersion, toVersion, limit | Full-text search |
| `list` | modloader, limit | List all primers |
| `delete` | id | Remove by DB id |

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
| `get_data_file` | path, version | Raw file from data/ branch |
| `get_asset_file` | path, version | Raw file from assets/ branch |
| `list_data_files` | version, directory | List files in a data directory |
| `diff_data` | path, versionA, versionB | Diff a file between two MC versions |
| `get_atlas` | atlasId, version | Texture atlas JSON |
| `get_raw` | branch, path, version | Raw file from any mcmeta branch |
| `compare_versions` | versionA, versionB | High-level version comparison |
| `get_changelog` | version | Version changelog |

---

## 13. `mod_jar` — Mod JAR Generic File Access

| action | Key params | Description |
|--------|-----------|-------------|
| `list_files` | dbId, path? | List files/directories inside JAR |
| `get_file` | dbId, path | Read a file from the JAR |
| `list_recipes` | dbId | List recipe JSON files |
| `list_loot_tables` | dbId | List loot table files |
| `list_advancements` | dbId | List advancement files |
| `get_registry_entries` | dbId, registry | Mod's registry entries for a given registry |

---

## 14. `mod_data` — Mod Structured Data

List and get operations for 11 data types from mod JARs:

| Data type | list action | get action |
|-----------|------------|------------|
| Recipes | `list_recipes` | `get_recipe` |
| Loot tables | `list_loot_tables` | `get_loot_table` |
| Advancements | `list_advancements` | `get_advancement` |
| Blockstates | `list_blockstates` | `get_blockstate` |
| Models | `list_models` | `get_model` |
| Biomes | `list_biomes` | `get_biome` |
| Structures | `list_structures` | `get_structure` |
| Lang | `get_lang` | — |
| Sounds | `get_sounds` | — |
| Data tags | `list_data_tags` | `get_data_tag` |
| Particles | `list_particles` | `get_particle` |
| Damage types | `list_damage_types` | `get_damage_type` |
| Enchantments | `list_enchantments` | `get_enchantment` |

All actions take `dbId` plus an optional `path` or `id`.

---

## 15. `mod_tags` — Cross-Mod Tag Indexing

| action | Key params | Description |
|--------|-----------|-------------|
| `index` | dbId, mcVersion | Index tags from one mod |
| `index_all` | mcVersion | Index tags from all ingested mods |
| `namespaces` | mcVersion | List all tag namespaces |
| `contributors` | tagId, mcVersion | Which mods contribute to a tag |
| `list` | modId, mcVersion | All tags from a specific mod |
| `conflicts` | tagId, mcVersion | Entry conflicts across mods for a tag |
| `search` | query, mcVersion, namespace, limit | Search tags by name |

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

| action | Key params | Description |
|--------|-----------|-------------|
| `mod_summary` | mcVersion | Full mod inventory report |
| `mixin_matrix` | mcVersion | Mixin conflict matrix |
| `tag_conflicts` | mcVersion | Tag conflict report |
| `dependency_graph` | mcVersion | Mod dependency overview |
| `platform_sync` | mcVersion | Modrinth/CurseForge sync status |

---

Back to [[Tool-Guide]] | [[Home]]
