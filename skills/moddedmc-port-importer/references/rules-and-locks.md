# Policy Rules (`*-rules.json`) & Lock Files

`moddedMC-rust` separates **reviewed porting decisions** (checked-in JSON policies) from **generated
Rust code** (`src/release_*.rs`). Locks ensure that generated files stay reproducible across mod
updates without ever overwriting handwritten Rust.

## Lock Architecture: Two Distinct Lock Files

| Lock file | Owner script | Used for | Rule |
| :--- | :--- | :--- | :--- |
| `release-lock.json` | `port_sync.py` (`port_pack.py` / `port_suite.py --projects`) | Whole generated crates (recipes, simple content) | Refuses to adopt handwritten ports under `mods/` |
| `module-lock.json` | `port_modules.py` (`port_batch.py --modules`) | Selected `src/release_*.rs` modules inside handwritten ports under `mods/<crate>/` | Owns ONLY the adopted module paths; never touches `src/lib.rs`, `Cargo.toml`, handwritten modules, assets, or fixtures |

### `module-lock.json` Schema (Format 1)

```json
{
  "format": 1,
  "package": "alexs-mobs",
  "mods": ["alexsmobs"],
  "sha256": "<sha256-of-release-jar>",
  "modules": {
    "goal": {
      "path": "src/release_goals.rs",
      "sha256": "<sha256-of-generated-rs>",
      "rules": {
        "goal-adapters.json": "<sha256>",
        "goal-rules.json": "<sha256>"
      }
    }
  }
}
```

## The 12 Registered Module Families (+ `colors`)

Verified from `scripts/port_modules.py`:

| Family key | Generated output file | Policy file(s) hashed in lock |
| :--- | :--- | :--- |
| `goal` | `src/release_goals.rs` | `goal-rules.json`, `goal-adapters.json` |
| `spawn` | `src/release_spawns.rs` | `spawn-rules.json` |
| `sound` | `src/release_sounds.rs` | `sound-rules.json` |
| `motion` | `src/release_motion.rs` | `motion-rules.json` |
| `book` | `src/release_book.rs` | `book-rules.json` |
| `maps` | `src/release_item_maps.rs` | `maps-rules.json` |
| `settings` | `src/release_settings.rs` | `settings-rules.json` |
| `layouts` | `src/release_layouts.rs` | `layouts-rules.json` |
| `models` | `src/release_models.rs` | `models-rules.json` |
| `entity` | `src/release_entities.rs` | `entity-rules.json` |
| `egg` | `src/release_eggs.rs` | `egg-rules.json`, `entity-rules.json` |
| `diet` | `src/release_diets.rs` | `diet-rules.json` |
| `colors` | `release-egg-colors.json` | (none; checked whenever `egg` or `entity` refreshes) |

## Verified Policy Schemas (From Real Ports in `mods/`)

### 1. `book-rules.json`
```json
{
  "source": "alexsmobs:book/animal_dictionary",
  "id": "alexsmobs:dictionary",
  "layout": "entities",
  "unlisted": ["sea_bear"],
  "categories": []
}
```
Use `"layout": "entities"` for entity index guides (Alex's Mobs) or chapter links with research
categories (Alex's Caves). Only navigation metadata and digests enter Rust; English prose stays in
local `-AssetPack` or `-BookJar`.

### 2. `diet-rules.json`
```json
{
  "alexsmobs:anaconda": {
    "class": "com/github/alexthe666/alexsmobs/entity/EntityAnaconda",
    "use": ["food", "tempt"]
  }
}
```

### 3. `egg-rules.json`
Maps entity IDs to fallback vanilla spawn egg carriers:
```json
{
  "alexsmobs:moose": "minecraft:cow_spawn_egg",
  "alexsmobs:blue_jay": "minecraft:parrot_spawn_egg"
}
```

### 4. `entity-rules.json`
```json
{
  "alexscaves:teletor": {
    "class": "com/github/alexmodguy/alexscaves/server/entity/living/TeletorEntity",
    "carrier": "minecraft:vex",
    "eyes": 1.0945,
    "egg": "alexscaves:spawn_egg_teletor"
  }
}
```

### 5. `goal-rules.json` + `goal-adapters.json`
`goal-rules.json` binds each species to its Java class, vanilla carrier, and reviewed goals:
```json
{
  "alexsmobs:anaconda": {
    "class": "com/github/alexthe666/alexsmobs/entity/EntityAnaconda",
    "carrier": "minecraft:ocelot",
    "goals": [
      "com/github/alexthe666/alexsmobs/entity/ai/AnimalAIPanicBaby",
      "FollowParentGoal"
    ]
  }
}
```
`goal-adapters.json` binds shared custom Java goal classes (pinned by classfile SHA-256 and exact
JVM constructor descriptor with parameter ranges) to a reusable Rust goal struct:
```json
[
  {
    "bind": "com/github/alexthe666/alexsmobs/entity/ai/AnimalAIWanderRanged",
    "sha256": "<classfile-sha256>",
    "descriptor": "(Lnet/minecraft/world/entity/PathfinderMob;IDII)V",
    "ranges": [[1, 1200], [0.01, 4.0], [1, 64], [1, 32]],
    "rust": "crate::wander::Ranged",
    "controls": ["MOVE", "REDUCED_TICK"],
    "species": ["alexsmobs:anaconda", "alexsmobs:moose"]
  }
]
```

### 6. `layouts-rules.json`
Binds ordered menu size enums, fixed screens, and/or button icon sprite atlases (optional `watch`
lists classes whose layout math needs review on updates):
```json
{
  "grid": {
    "owner": "com/lothrazar/storagenetwork/api/gui/NetworkScreenSize",
    "columns": "columns",
    "rows": "lines",
    "variants": ["NORMAL", "LARGE", "EXPANDED"]
  },
  "sprites": {
    "owner": "com/lothrazar/storagenetwork/gui/components/ButtonRequest$TextureEnum",
    "u": "getX",
    "v": "getY",
    "atlas": "storagenetwork:textures/gui/cable.png",
    "variants": ["ALLOWLIST", "IGNORELIST", "SORT_AMT"],
    "regions": { "SORT_AMT": [16, 16] }
  }
}
```

### 7. `maps-rules.json`
```json
{
  "namespace": "farmersdelight",
  "tags": ["farmersdelight:cabinets/wooden"],
  "item_fuels": ["farmersdelight:canvas", "farmersdelight:straw", "farmersdelight:tree_bark"]
}
```

### 8. `models-rules.json`
Maps block IDs to the exact release blockstate selector strings to bind into `src/release_models.rs`:
```json
{
  "create_new_age:heater": [
    "blaze=none", "blaze=smouldering", "blaze=fading", "blaze=kindled", "blaze=seething"
  ]
}
```

### 9. `motion-rules.json`
Pins custom move controller classfile hashes and maps species to entity classes:
```json
{
  "controllers": {
    "com/github/alexthe666/alexsmobs/entity/ai/AquaticMoveController": {
      "sha256": "<classfile-sha256>",
      "default_yaw": 3.0
    }
  },
  "species": {
    "alexsmobs:blobfish": "com/github/alexthe666/alexsmobs/entity/EntityBlobfish"
  }
}
```

### 10. `settings-rules.json`
Use `values` for final scalar config fields or `initializers` for non-final fields (plus optional
repeated profile groups and `blocks` mappings):
```json
{
  "owner": "top/theillusivec4/curios/config/CuriosConfig$Server",
  "initializers": {
    "minimumColumns": ["usize", 1, 8],
    "maxSlotsPerPage": ["usize", 1, 48]
  }
}
```

### 11. `sound-rules.json`
```json
{
  "alexscaves:atlatitan": {
    "class": "com/github/alexmodguy/alexscaves/server/entity/living/AtlatitanEntity",
    "events": ["ambient", "death", "hurt"],
    "carrier": "minecraft:ravager"
  }
}
```

### 12. `spawn-rules.json`
```json
{
  "alexscaves:ferrouslime": { "from_release": true },
  "alexscaves:trilocaris": {
    "location": "in_water", "carrier_rules": false,
    "fluid_tag": "minecraft:water", "full_water": true,
    "below_sea_level": 0, "no_sky": true
  }
}
```

### `hook-checks.json` (Not in `module-lock.json`, Used by `--plan` & `--verify-actions`)
Links reviewed JVM hook methods (`owner` + method descriptor) to your handwritten Rust modules and
server/client test names (without `.txt` extensions). When a new JAR modifies a linked method,
field write, or call path, `--plan` and `--verify-actions` automatically target the linked tests.

## Safe Update & Regeneration Guardrails

`port_modules.py` fails closed on dangerous drift. Know which command to use for each case:

1. **First-time adoption of a reviewed module:**
   Run `--modules --port-dir mods/<crate> --adopt <family>` on the **exact release JAR** used to
   generate the file. Adoption requires byte-for-byte reproduction and never overwrites source files.
2. **Upstream mod release bump (same policy, new JAR):**
   Run `--modules --against cache/old.jar` (or manifest with `against`). The updater verifies it can
   reproduce the old lock on `old.jar`, stops if spawns were retired, map keys disappeared,
   capacities shrank, book access changed, or eggs were retargeted, and writes each file atomically
   with `module-lock.json` written last.
3. **Generator code improvement (same JAR, same rules):**
   Run `--modules --regenerate <family>` (preview, then `--write`). Only allowed on the recorded
   release with unchanged policy hashes.
4. **Intentional policy edit (same JAR, edited `*-rules.json`):**
   Regenerate the file via the subsystem script (`--write`), review the Rust diff and handwritten
   callers, then re-run `--modules --adopt <family> --write` on the recorded release.
