# Tool Guide

Common workflows showing how to use modlens through an AI chat interface (VS Code Copilot, Claude, etc.).

All examples assume the `modlens` MCP server is connected. You can also run any operation from the CLI — see `node dist/cli.js --help`.

---

## Which tool should I use?

| I want to... | Use this tool |
|---|---|
| Search/read **vanilla Minecraft** classes (`net/minecraft/...`) | `mc_source` (with `version` param) |
| Search/read classes from an **ingested mod** | `mod_bytecode` (with `dbId` or `modId`) |
| Browse vanilla **data packs, recipes, tags, loot tables** | `mc_data` |
| Browse vanilla **files** from misode/mcmeta | `mc_files` |
| Browse **mod** data (recipes, loot tables, models, etc.) | `mod_data` |
| Look up **mod metadata**, search, decompile | `mod` |
| Analyze **mixin conflicts** across mods | `mixin_scan` |
| Check a **single mod's** mixin targets | `mod_mixins` |

> **Common mistake:** Don't use `mod_bytecode` for vanilla MC classes — it requires an ingested mod. Use `mc_source` instead.

> **Tip:** `modId` on `mod_bytecode`, `mod_mixins`, and `mod` accepts either a numeric DB id (e.g. `204`) or a string mod identifier (e.g. `"polylib"`) — string IDs are resolved via DB lookup.

---

## Getting started — ingest your first mod

Before using any mod-specific features, you need to ingest the JAR:

> Ingest the mod at `C:/mods/mymod-1.0.0.jar`

WSL paths are also accepted on Windows:

> Ingest the mod at `/mnt/c/mods/mymod-1.0.0.jar`

Or with the CLI:
```bash
node dist/cli.js ingest C:/mods/mymod-1.0.0.jar
```

This stores metadata, indexes all classes, and optionally fetches platform info from Modrinth. Decompilation happens separately (it's slow, runs in the background).

---

## Mod analysis

### List and search mods in the database

> List all NeoForge mods for MC version 26.1.2

> Search for mods related to "energy storage"

### Inspect a mod

> Get full details for mod "mymod"

> Show the dependency tree for mod "mymod" recursively

> Check for version conflicts across all ingested mods

### Decompile a mod

Decompilation runs in the background via Vineflower. Kick it off then poll:

> Decompile mod with DB id 5

> What's the decompile status for mod 5?

Once done:

> Show the source file tree for mod 5

> Read the file `com/example/mymod/MyBlock.java` in mod 5

> Search source of mod 5 for uses of "getDrops"

> Search all decompiled mods for the regex `@SubscribeEvent\s+public.*Tick`

---

## Bytecode and class analysis

### Find a class

> Search mod 5 for a class named "EnergyStorage"

> Find classes in mod 5 matching "ITE" (CamelCase search)

### Inspect class members

> Get all methods and fields of `com/example/mymod/block/entity/MyBlockEntity` in mod 5

This returns methods with ready-to-paste `@Inject` target strings and fields with `@Shadow` snippets.

### Bytecode and references

> Show raw bytecode for `com/example/MyClass` in mod 5

> Find all classes in mod 5 that reference `net/minecraft/world/level/block/Block`

> Find all classes in mod 5 that call `net/minecraft/world/level/block/Block:defaultBlockState:()Lnet/minecraft/world/level/block/state/BlockState;`

### Inheritance

> Show the inheritance chain for `com/example/MyBlockEntity` in mod 5

> Find all classes across the entire database that implement `net/minecraft/world/level/block/entity/BlockEntity`

### Diff two mod versions

> Diff mod DB id 3 against mod DB id 7 (two versions of the same mod)

---

### Fast keyword search over mod source (BM25 / no Ollama required)

After decompiling, you can build a BM25 full-text index and search by keyword instantly — no Ollama needed. Works for all loaders (NeoForge, Fabric, Forge, Quilt):

> Index mod 5 for fast FTS search

> Search mod 5 source for "getDrops"

> Search mod 825 (NeoForge) source for "DeferredRegister"

> Search mod 826 (Fabric API) source for "FluidStorage"

Running `index_semantic` (Ollama) automatically indexes FTS as well, so you don’t need to run `index_fts` separately if you’re already doing the semantic pass.

---

### Semantic search over decompiled mod source

After decompiling a mod, you can build a vector index and search by meaning rather than keywords (requires Ollama):

> Index semantic embeddings for mod 825  *(NeoForge)*

> Index semantic embeddings for mod 826  *(Fabric API)*

Once indexed:

> Semantically search mod 825 for "block break event handling"

> Semantically search mod 826 for "fluid transfer API"

You can also trigger this from the CLI (runs in the terminal, no MCP timeout):
```bash
node dist/cli.js backfill-embeddings --type=mod --db-id=825
```

---

## Vanilla Minecraft analysis

No ingestion needed — MC JARs are downloaded directly from Mojang on first use.

### Search and browse

> Search Minecraft 26.1.2 for a class named "LivingEntity"

> Search MC 26.1.2 for classes matching "LvE" (CamelCase)

### Members — get @Inject and @Shadow strings

> Get all methods and fields of `net/minecraft/world/entity/LivingEntity` in MC 26.1.2

Returns `mixinTarget` strings ready for `@Inject(method = "...")` and `shadowAnnotation` strings ready for `@Shadow`.

### Decompile vanilla source

> Decompile `net/minecraft/world/entity/player/Player` in MC 26.1.2

> Show lines 100–200 of `net/minecraft/world/entity/LivingEntity` in MC 26.1.2

### Find references in vanilla

> Find all vanilla classes that reference `net/minecraft/world/entity/LivingEntity:hurt:(Lnet/minecraft/world/damagesource/DamageSource;F)Z` in MC 26.1.2

### Inheritance in vanilla

> Show the full inheritance tree for `net/minecraft/world/entity/LivingEntity` in MC 26.1.2

### Search decompiled vanilla code

First trigger a full decompile (slow, one-time):
> Decompile all of MC 26.1.2

Then search:
> Search MC 26.1.2 source for all Event subclasses

> Search MC 26.1.2 source for methods named "tick" that take no parameters

### Find events across loaders

`search_events` routes automatically based on `modloader`:

> Find all block events in MC 26.1.2 for modloader=minecraft

> Find all block events in MC 26.1.2 for modloader=neoforge

> Find all block events in MC 26.1.2 for modloader=fabric-api

NeoForge and Fabric API must be ingested first via `mc_versions ingest_neoforge` / `ingest_fabric`.

### Diff vanilla versions

> What classes were added or removed between MC 26.1.1 and 26.1.2?

---

## Mixin and AT/AW analysis

### Per-mod mixin targets

> What Minecraft classes does mod "mymod" inject into?

> Resolve mixin targets for mod DB id 5 (parses `@Mixin` bytecode)

### Cross-mod conflict detection

> Are there any mods injecting into `net/minecraft/world/entity/LivingEntity`?

> Show the full mixin conflict matrix across all ingested mods

> Which MC classes have the most mixin injections?

### Validate an Access Widener

> Validate this AW file against MC 26.1.2:
> ```
> accessWidener v2 named
> accessible class net/minecraft/world/entity/LivingEntity
> accessible method net/minecraft/world/entity/LivingEntity hurt (Lnet/minecraft/world/damagesource/DamageSource;F)Z
> ```

### Analyze a Mixin class

> Analyze this mixin class and validate it against MC 26.1.2: [paste mixin source]

---

## Platform sync & search

### Modrinth / CurseForge lookup

> Sync mod 5 with Modrinth

> Sync mod 5 with CurseForge  *(requires `CURSEFORGE_API_KEY`)*

> Check if there are newer versions of mod 5

### Unified platform search

Search both Modrinth and CurseForge in one call — results are deduplicated and sorted by downloads:

> Search Modrinth and CurseForge for "create" mods for NeoForge

> Search platforms for "JEI" filtered to MC 26.1.2

### Batch sync

> Sync all unmatched mods with Modrinth

### Batch update check

Check all linked mods for newer versions in one pass:

> Check all mods for updates on Modrinth and CurseForge

> Check NeoForge 26.1.2 mods for updates

Returns a summary with counts and per-mod update details (current vs latest version, download URLs).

---

## Vanilla data

### Tags

> What tags contain `minecraft:diamond` in MC 26.1.2?

> List all item tags in MC 26.1.2

> Show the contents of `minecraft:logs` in MC 26.1.2

### Recipes

> List all crafting shaped recipes in MC 26.1.2

> What recipes produce `minecraft:diamond_sword` in MC 26.1.2?

> Get the recipe JSON for `minecraft:crafting_table` in MC 26.1.2

### Loot tables

> List all chest loot tables in MC 26.1.2

> Show the loot table for `minecraft:chests/simple_dungeon` in MC 26.1.2

### Language / translation keys

> Search MC 26.1.2 lang for keys containing "block.minecraft.chest"

### Other data

> List all biomes in MC 26.1.2

> Get the worldgen JSON for `minecraft:plains` in MC 26.1.2

> List all enchantments in MC 26.1.2

> Show the blockstate variants for `minecraft:oak_door` in MC 26.1.2

> List all advancements in MC 26.1.2

---

## Mappings

> Translate `net/minecraft/world/entity/LivingEntity` from official to intermediary in MC 26.1.2

> Get Parchment parameter names for `net/minecraft/world/entity/LivingEntity` in MC 26.1.2

---

## MC Registry

> List all block registry entries for MC 26.1.2

> Show the full command tree for MC 26.1.2

> List all sound events in MC 26.1.2

---

## Mod tags (cross-mod)

> Index all mod tags from ingested mods for MC 26.1.2

> What mods contribute to the `c:ores/iron` item tag?

> Expand `#forge:storage_blocks` recursively into all its members

> Are there any `replace:true` tag conflicts in my item tags?

---

## Advanced bytecode analysis

### Cross-mod reference analysis

> Which mods in the database reference `net/minecraft/world/entity/LivingEntity:hurt`?

### Transitive implementors

> Find all mod classes that transitively implement `net/minecraft/world/item/crafting/Recipe` (full BFS chain)

Set `transitive=true` to walk the entire inheritance tree, not just direct implementors.

### Annotation search

> Find all classes across all mods annotated with `net/neoforged/bus/api/SubscribeEvent`

> Find all `@SubscribeEvent` methods listening to `LivingDeathEvent` across all mods

### Integration detection

> What optional mod integrations does mod 5 support? (JEI, Jade, REI, Curios, etc.)

### Network and config inspection

> Show all network payload classes for mod 5

> Extract the config schema for mod 5

---

## Modpack analysis

### Pack compatibility audit

> Run a full pack compatibility audit for NeoForge 26.1.2

This combines mixin conflicts, AT/AW access conflicts, tag conflicts, and dependency issues in one report.

### Asset conflict detection

> Find all texture conflicts across ingested mods

> Find all model conflicts for NeoForge mods

A conflict means 2+ mods ship the same `assets/` path — the last-loaded mod silently wins.

### Vanilla override tracking

> Which mods override vanilla recipes?

> Which mods override anything under `data/minecraft/loot_tables`?

### Sidedness analysis

> Is mod 5 client-only or does it need to be on the server?

> Classify all ingested mods by sidedness

### Pack changelog

> Generate a changelog between old pack (mod DB ids 1,2,3) and new pack (DB ids 1,2,4,5)

### Mod complexity ranking

> Rank all NeoForge mods by mixin + AT/AW complexity for crash triage

### Pack dependency graph

> Build a dependency graph across all ingested NeoForge mods

Returns nodes (mods) and edges (dependency and mixin-overlap relationships) suitable for visualization tools.

### Config drift detection

Compare a modpack's on-disk config directory against the defaults bundled inside mod JARs:

> Compare configs at `C:/modpacks/mypack/config` against JAR defaults

> Diff configs at `C:/modpacks/mypack/config` for NeoForge 26.1.2 mods

Identifies modified configs (changed from JAR default), custom configs (no JAR default found), and missing configs (JAR ships a default but no file on disk).

### Pack health overview

Get a one-shot health summary of the entire modpack:

> Show pack health for NeoForge 26.1.2

> Give me a health overview of all ingested mods

Returns mod count, loader/version breakdown, missing deps (top 10), mixin hotspots (classes targeted by 3+ mods), tag conflicts, and platform link stats (how many mods are linked to Modrinth/CurseForge). Use as a starting point before drilling into specific issues.

---

## KubeJS scripts

### Index a scripts directory

> Index the KubeJS scripts at `C:/modpacks/mypack/kubejs`

This produces a per-file breakdown of what each script touches — recipe overrides, loot table changes, tag additions, item/block registration, worldgen events, etc.

### Search scripts

> Search KubeJS scripts in `C:/modpacks/mypack/kubejs` for "steel_ingot"

### Semantic search (requires Ollama)

Search scripts by meaning rather than exact keywords:

> Semantically search KubeJS scripts at `C:/modpacks/mypack/kubejs` for "ore processing recipes"

> Find KubeJS scripts related to "custom enchantment" in `C:/modpacks/mypack/kubejs`

Results are cached in memory for fast repeat queries.

---

## Modpack sync & membership tracking

ModLens can pull entire modpacks from FTB or CurseForge via the [modpacks.ch](https://www.modpacks.ch) public API — a free service by [CreeperHost](https://www.creeperhost.net) (no API key needed). It tracks exactly which mods, configs, and files belong to each pack version.

### Find and inspect a pack

> Search for "All the Mods 10"

Returns both FTB pack ids and CurseForge pack ids. Use `namespace=curseforge` for CF packs.

> Get info for CurseForge pack 925200

Shows metadata, version history, MC version, modloader, install count.

> Get the manifest for CurseForge pack 925200 version 8091114

Lists all 482 files by type — mods, configs, resource packs, overrides ZIP — with CF project ids and sha1 hashes.

### Sync a pack (download + ingest all mods)

> Sync all mods from CurseForge pack 925200 version 8091114

This downloads every mod JAR, ingests them into the DB, and records all 482 manifest entries into `pack_files`. Runs with concurrency 3 by default; bump to 5–8 for faster downloads.

To just record the manifest without downloading JARs (fast, metadata-only):

> Sync CurseForge pack 925200 version 8091114 with fileTypes=["cf-extract"]

### Download the overrides bundle (KubeJS scripts, configs, etc.)

CurseForge packs bundle their `config/`, `kubejs/`, `defaultconfigs/`, and other override files into a single `cf-extract` ZIP entry in the manifest. Use `download_overrides` to fetch and extract it:

> Download overrides for CurseForge pack 925200 version 8091114

This downloads the full CF pack ZIP, extracts all entries (including `overrides/`, `manifest.json`, and `modlist.html`) to the local cache, and updates the `pack_file` row to `status=extracted`. Typical packs produce thousands of files. Use `force=true` to re-download a cached ZIP.

### Query pack membership

> List all pack versions recorded in the DB

> List all mods in pack version DB id 1

> List only the config files in pack version 1

> Which packs contain the mod with CurseForge project id 64760?

> Which packs contain the mod with DB id 42?

After a sync you can use the `packVersionDbId` returned as a shortcut:

> List all files in pack version 1 filtered to fileType=mod

### Cross-pack analysis

Once multiple packs are synced, use existing tools across the combined mod set:

> Find all texture asset conflicts across all ingested mods

> Which mods have mixin conflicts in the pack?

> Run a full compatibility report for NeoForge 1.21.1

> Generate a pack changelog between old mod id list [1,2,3] and new list [1,2,4,5]

---

## Individual mod search & download (no API key)

Search for and download individual mods directly from the modpacks.ch CDN — no CurseForge API key required.

### Search for a mod

> Search FTB mod index for "jei"

Returns enriched results (name, synopsis, installs) for the top hits alongside the raw ID list. IDs are CF integers or Modrinth strings.

### Browse mod versions

> Get FTB mod info for mod 238222

Returns all available versions with direct CDN download URLs, MC version support, loaders, and sha1 hashes.

> Get FTB mod info for mod 238222 filtered to mcVersion=26.1.2 and loader=neoforge

Narrows the version list to only NeoForge 26.1.2 builds.

### Download and ingest a mod

> Download mod 238222 for MC version 26.1.2 with loader=neoforge

Downloads the most recent matching JAR from the CF CDN and ingests it into ModLens. Returns the DB id.

> Download mod 238222 with fileId=8014757

Pins an exact CF file ID — skips version filtering entirely.

> Download mod 238222 for MC 26.1.2 loader=neoforge with force=true

Re-downloads even if the file is already cached (useful after a corrupt download).

**Works for both CF (integer IDs) and Modrinth (string IDs) mods.**

---

## Crash log analysis

> Analyze this crash report and tell me which mods are most likely responsible

> Which mods are in the stack trace of this crash?

The tool cross-references every class in the stack trace against the `ModClass` index and returns a ranked list of suspect mods. Ingest your mod JARs first for best coverage.

CLI equivalent:
```bash
node dist/cli.js crash-log /path/to/crash-report.txt
```

---

## Missing dependency detection

> Are there any mods in the pack that have unsatisfied dependencies?

> Find mods with missing deps for NeoForge 26.1.2

CLI equivalent:
```bash
node dist/cli.js missing-deps --mc-version=26.1.2 --loader=neoforge
```

---

## Pre-flight compatibility check (single JAR)

> Is this JAR safe to add to the pack? Check `C:/mods/candidate-1.0.0.jar`

Runs 5 checks without ingesting the JAR: mixin conflicts, AT/AW overlaps, asset conflicts, missing declared deps, and sidedness classification.

CLI equivalent:
```bash
node dist/cli.js compat-check C:/mods/candidate-1.0.0.jar --mc-version=26.1.2 --loader=neoforge
```

---

## Reports

> Generate a mixin conflict report for MC 26.1.2

> Generate a full dependency graph for all NeoForge mods

> Save a pack compatibility report to `C:/reports/pack-audit.md`

---

## Native grep / rg / find over decompiled source

If you prefer to search decompiled source with `rg`, `grep`, your editor's search, or any other tool — instead of going through MCP search calls — you can get the exact on-disk paths first.

### Mod source path

> Get the paths for mod DB id 5

Returns:
- `jarPath` — the original ingested JAR
- `decompPath` — Vineflower output directory (`null` if not yet decompiled)
- `cacheRoot` — the root cache directory

```bash
# All uses of LivingEntity in a decompiled mod
rg "LivingEntity" ~/.modlens-cache/decompiled/mymod/1.0.0/

# All @SubscribeEvent handlers across a mod
rg -l "@SubscribeEvent" --glob "*.java" ~/.modlens-cache/decompiled/mymod/1.0.0/
```

> **Note:** if `decompPath` is `null`, call `mod action=decompile dbId=<id>` first and poll `decompile_status` until done.

### Vanilla MC source path

> Get the paths for MC 26.1.2

Returns `jarPath`, `decompPath` (full decompiled source tree), and `indexPath` (bytecode index JSON):

```bash
rg "class.*extends.*LivingEntity" ~/.modlens-cache/mc-decompiled/26.1.2/
find ~/.modlens-cache/mc-decompiled/26.1.2/ -name "*.java" | xargs grep -l "getDrops"
```

The decompiled source is plain `.java` files organised in the standard package directory layout, so any tool that works on a source tree works here.

---

## FTS search over decompiled vanilla source

> Fast-search MC 26.1.2 source for "getDrops"

> Search indexed MC 26.1.2 source for the regex `BlockBehaviour.*getDrops`

> Index MC 26.1.2 source into PostgreSQL for fast search

**Note:** Fast FTS search requires the GIN index to be created once after first indexing. See [[Setup]] for the one-time SQL command. Without it, `search_indexed` works but runs as a sequential scan.

> Find conflicts in `minecraft:blocks/mineable/pickaxe` across all mods

> What mods contribute entries to the `forge:ingots/iron` tag?

---

## Gradle analysis

> Show the Gradle build file for mod 5

> Search all mod Gradle files for dependencies on "mekanism"

> Compare Gradle dependencies between mod 3 and mod 7

---

## Reports

> Generate a full mod summary report for MC 26.1.2

> Generate a mixin conflict report

> Generate a tag conflict report

---

Next: [[Tool-Reference]]
