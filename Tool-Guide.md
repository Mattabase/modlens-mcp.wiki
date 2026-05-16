# Tool Guide

Common workflows showing how to use modlens through an AI chat interface (VS Code Copilot, Claude, etc.).

All examples assume the `modlens` MCP server is connected. You can also run any operation from the CLI — see `node dist/cli.js --help`.

---

## Getting started — ingest your first mod

Before using any mod-specific features, you need to ingest the JAR:

> Ingest the mod at `C:/mods/mymod-1.0.0.jar`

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

## Platform sync

### Modrinth / CurseForge lookup

> Sync mod 5 with Modrinth

> Sync mod 5 with CurseForge  *(requires `CURSEFORGE_API_KEY`)*

> Check if there are newer versions of mod 5

### Batch sync

> Sync all unmatched mods with Modrinth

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
