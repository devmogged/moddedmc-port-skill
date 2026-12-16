# CLI Routing & Command Cookbook

All 22 executable CLI entrypoints under `scripts/port_*.py` in `devmogged/moddedMC-rust`, verified
against the codebase. Run from the repository root with Python 3.11+ (and JDK 25+ for classfile and
NBT inspection).

## 1. Intake & Release Discovery

### `scripts/port_intake.py`
Fetch or replay verified Modrinth releases into a fresh directory under `cache/`. Outputs
`intake.lock.json`, `manifest.json`, and (with `--against`) `changed.json`.

```sh
# Pull from a local .mrpack index (required server mods + datapacks by default)
python scripts/port_intake.py --mrpack cache/pack.mrpack --fetch --out cache/pack-run
python scripts/port_intake.py --mrpack cache/pack.mrpack --include-optional --fetch --out cache/pack-opt

# Pull newest stable release for a Modrinth project slug/ID
python scripts/port_intake.py --project create-ultimate-factory --minecraft 26.2 --loader fabric --fetch --out cache/factory

# Pull exact Modrinth version IDs, checking local JAR dirs first
python scripts/port_intake.py pNPvDSxA --jars cache/port-jars --out cache/exact

# Offline replay of an existing intake lock (re-verifies SHA-512)
python scripts/port_intake.py --locked cache/pack-run/intake.lock.json --out cache/replay

# Diff a newer .mrpack against a prior intake lock (writes changed.json)
python scripts/port_intake.py --mrpack cache/update.mrpack --against cache/pack-run/intake.lock.json --fetch --out cache/update
```

### `scripts/port_updates.py`
Build an update manifest under `cache/` for existing pack crates in `mods/`.

```sh
python scripts/port_updates.py quark alexs-mobs --jars cache/port-jars --fetch --manifest cache/updates.json
python scripts/port_updates.py --project slug version_id mods/demo --manifest cache/custom-update.json
```

## 2. Static Planning, Hooks & Method Diffs (`scripts/port_batch.py`)

`port_batch.py` accepts either a JSON manifest (`[{"port": "mods/demo", "jar": "cache/new.jar", "against": "cache/old.jar"}]`) or a single JAR paired with `--port-dir` (and optional `--against`).

```sh
# Plan work, check module locks, and audit vanilla minecraft: registry references
python scripts/port_batch.py cache/new.jar --plan --port-dir mods/demo --json
python scripts/port_batch.py cache/releases.json --plan --limit 10 --json
python scripts/port_batch.py cache/new.jar --plan --port-dir mods/demo --against cache/old.jar --goal-adapters --json

# Rank Mixin, Forge/NeoForge/Fabric/Zeta hooks and map to candidate Rust ABI hooks (JDK 25+)
python scripts/port_batch.py cache/releases.json --hooks --limit 20
python scripts/port_batch.py cache/releases.json --hooks --select "moddedmc:interaction.on_pre_use_on_block" --json
python scripts/port_batch.py recompiler/corpus/top500.tsv --hooks --corpus-cache cache/corpus

# Survey native AI goals and compare Java method bodies across releases (JDK 25+)
python scripts/port_batch.py cache/releases.json --goals --json
python scripts/port_batch.py cache/changed.json --methods --json
```

## 3. Whole-Project Generation & Joint Pack Verification

Use these for data/recipe/simple-content mods that do not need a custom handwritten architecture.

### `scripts/port_recipes.py` (Single recipe add-on trial)
```sh
python scripts/port_recipes.py cache/addon.jar --dependency target/mods/create.mmc --loaded-mods create,farmersdelight --trial
# Add --partial to skip unsupported serializers and list them in recipes.json
# Add --ingredient minecraft:planks=minecraft:oak_planks or --fluid c:milk=minecraft:milk
# Add --basin-bucket 1000 or 81000 for Create basin fluid units
```

### `scripts/port_pack.py` (Multi-mod joint generation & local server)
```sh
python scripts/port_pack.py cache/releases.json --verify --all-stations --catalog
python scripts/port_pack.py cache/releases.json --verify --local-server
python scripts/port_pack.py cache/releases.json --verify --projects cache/generated-workspace --write
```

### `scripts/port_suite.py` (Full suite generation, installed verify, persistent workspace sync)
```sh
python scripts/port_suite.py cache/releases.json --verify --all-stations --dependency target/mods/create.mmc
python scripts/port_suite.py cache/releases.json --verify-installed target/mods
python scripts/port_suite.py cache/releases.json --verify --projects cache/workspace --write
```

### `scripts/port_server.py` (Run or replay a `--local-server` directory)
```sh
python scripts/port_server.py cache/port-trials/<dir>/server --run
python scripts/port_server.py cache/port-trials/<dir>/server --replay
python scripts/port_server.py cache/port-trials/<dir>/server --client <harness-fixture> --port-number 25570
```

## 4. Module-Level Generators & Lock Maintenance

### `scripts/port_batch.py --modules` (Lock-safe adoption, update, and generator refresh)
Valid module family names: `book`, `maps`, `settings`, `layouts`, `models`, `goal`, `diet`, `motion`, `spawn`, `sound`, `entity`, `egg`, `colors`.

```sh
# Preview adoption of matching generated files into module-lock.json
python scripts/port_batch.py cache/old.jar --modules --port-dir mods/demo --adopt goal spawn
python scripts/port_batch.py cache/old.jar --modules --port-dir mods/demo --adopt goal spawn --write

# Preview and apply an upstream release update across locked modules
python scripts/port_batch.py cache/new.jar --modules --port-dir mods/demo --against cache/old.jar
python scripts/port_batch.py cache/changed.json --modules --write

# Refresh generated output after a generator template change (same release, unchanged rules)
python scripts/port_batch.py cache/releases.json --modules --regenerate motion
python scripts/port_batch.py cache/releases.json --modules --regenerate motion --write
```

### `scripts/port_native.py` (Items, blocks, entities, eggs, goals, diets, motion, sounds, spawns)
```sh
# Generate items or blocks (add --init for a new crate, --partial to skip unsupported decls)
python scripts/port_native.py cache/mod.jar --port mods/demo --blocks --write
python scripts/port_native.py cache/mod.jar --port mods/demo --select "demo:*_pie" --eat --scenario cache/eat.txt

# Inspect or generate creature/AI modules from *-rules.json (pass optional policy path or omit to use port's rules)
python scripts/port_native.py cache/mod.jar --port mods/demo --entities --write
python scripts/port_native.py cache/mod.jar --port mods/demo --eggs --write
python scripts/port_native.py cache/mod.jar --port mods/demo --goals --write --client-scenario cache/goals-client.txt
python scripts/port_native.py cache/mod.jar --port mods/demo --diets --write
python scripts/port_native.py cache/mod.jar --port mods/demo --motion --write
python scripts/port_native.py cache/mod.jar --port mods/demo --mob-sounds --write
python scripts/port_native.py cache/mod.jar --port mods/demo --spawns --write
# Use --check instead of --write to verify zero drift; pass --against old.jar (and --against-goals/spawns/motion/diets) for diffs
```

### Specialized Subsystem Generators

| Script | Purpose | Key flags |
| :--- | :--- | :--- |
| `scripts/port_settings.py` | Extract Forge/NeoForge config defaults & saved slot bounds | `<jar> [--port mods/<crate>] [--write \| --check \| --scenario <file>]` |
| `scripts/port_layouts.py` | Extract menu grid dimensions & icon atlas `(u, v, w, h)` | `<jar> --port mods/<crate> [--write \| --check]` |
| `scripts/port_state_models.py` | Bind exact release blockstate selectors to models | `<jar> (--select '<ns>:*' \| --port mods/<crate>) [--write \| --check]` |
| `scripts/port_item_maps.py` | Compile NeoForge compostable & furnace fuel data maps | `<jar> --port mods/<crate> [--write] [--scenario <file>]` |
| `scripts/port_books.py` | Extract guide book navigation metadata & text checks | `<archive> --port mods/<crate> [--write \| --check \| --pack \| --scenario <file> --item <id> --research <item> <field>]` |
| `scripts/port_ores.py` | Import underground ore biome modifiers & placement filters | `<jar> --port mods/<crate> [--against <old>] [--select <glob>] [--placement-filter <id>] [--write \| --check] [--json]` |
| `scripts/port_structures.py` | Trace Jigsaw structure dependency graphs & stage NBT templates | `<jar> [--port mods/<crate>] [--select <glob>] [--against <old> \| --against-report <json>] [--report <json>] [--check <.mmc> \| --stage <zip>] [--json]` |
| `scripts/port_family.py` | Maintain related block variant tables (`include!`) & repeated scenarios | `<jar> --rules <json> --port mods/<crate> --table <rs> [--against <old>] [--template <txt> --scenario <out>] [--check \| --write]` |

## 5. Data, Recipe, Tag & Recovery Helpers

| Script | Purpose | Key flags |
| :--- | :--- | :--- |
| `scripts/port_jar.py` | Compare/sync `data/` files, extend tags, and generate workstation scenarios | `<jar> [--against <old>] [--methods] [--port mods/<crate>] [--select <glob>] [--extend-tags] [--compat-tags <cur> <res>] [--check \| --write] [--craft \| --stonecut \| --smith \| --cook \| --pot \| --board \| --basin \| --grind \| --fan \| --mechanical \| --depot \| --wear <out.txt>] [--polymorph] [--retry-failed <log>]` |
| `scripts/port_filters.py` | Sync host-filtered conditional recipes (`--include`, `--recipe-type`) | `<jar> --port mods/<crate> [--against <old>] [--include <path>] [--recipe-type <id>] [--check \| --write]` |
| `scripts/port_ingredients.py` | Restore tag ingredient choices in existing recipes from loader tags | `<jar> --loader <loader.jar> --port mods/<crate> [--select <glob>] [--namespace-alias REL=PORT] [--json] [--write]` |
| `scripts/port_unlock_batch.py` | Plan, import, and exercise plain recipe unlock advancements | `<manifest> [--with-package <name>] [--scenario <out.txt>] [--json] [--write \| --check]` |
| `scripts/port_recovery.py` | Generate forced-crash transaction conservation scenarios from a fixture | `<fixture> --out <dir-or-file> [--write]` |

## 6. Art Staging, Live Server Probes & Client Verification

### `scripts/port_art.py`
Trace model/texture dependencies, stage local-only `-AssetPack` ZIPs under `cache/`, or audit a
served server resource pack ZIP.

```sh
python scripts/port_art.py cache/mod.jar --port mods/demo --out cache/demo-art.zip
python scripts/port_art.py cache/mod.jar --port mods/demo --screens --out cache/demo-gui.zip
python scripts/port_art.py --port mods/demo --served path/to/resource-pack-HASH.zip
python scripts/port_art.py --port mods/demo --registered cache/moddedmc/native-models.json --package target/mods/demo.mmc --client-jar cache/client-26.3.jar --available
```

### `scripts/port_batch.py` Live Verification Modes
```sh
# Live native probes against installed .mmc packages
python scripts/port_batch.py cache/releases.json --verify-items target/mods
python scripts/port_batch.py cache/releases.json --verify-mobs target/mods
python scripts/port_batch.py cache/releases.json --verify-blocks target/mods
python scripts/port_batch.py cache/releases.json --verify-tags target/mods
python scripts/port_batch.py cache/releases.json --verify-filters target/mods
python scripts/port_batch.py cache/releases.json --verify-recipes target/mods

# Gameplay scenarios (omit MODS path to auto-build workspace crates via pack-mod.ps1)
python scripts/port_batch.py cache/releases.json --verify-actions --scenario "*" --list-scenarios --json
python scripts/port_batch.py cache/releases.json --verify-actions target/mods --pack-boot --with-package curios --no-cache
python scripts/port_batch.py cache/mod.jar --port-dir mods/demo --verify-actions target/mods --entities --diets --motion --movement --breeding

# Models, GeckoLib rigs, and dynamic signs trial
python scripts/port_batch.py cache/releases.json --verify-art target/mods --client-jar cache/client-26.3.jar --art-baseline cache/port-trials/art-PREV/results.json

# Isolated 26.3 client suite
python scripts/port_batch.py cache/releases.json --verify-client --scenario "demo*" --list-scenarios
python scripts/port_batch.py cache/releases.json --verify-client target/mods --scenario "demo*" --release-art

# Inspect saved results and retry only unresolved cases
python scripts/port_batch.py --results cache/port-trials/actions-EXAMPLE/results.json --json
python scripts/port_batch.py cache/releases.json --verify-actions --scenario "*" --retry-from cache/port-trials/actions-EXAMPLE/results.json
```
