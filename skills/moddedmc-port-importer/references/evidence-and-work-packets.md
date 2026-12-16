# Evidence Discipline & Hand-Port Work Packets

This reference applies Reverse Engineer Anything (REA) methodology directly to `moddedMC-rust`
porting: extract bounded static facts first, document every refusal and unknown explicitly, and hand
off an exact **Work Packet** for the Java behavior that must be written by hand in Rust.

## How the Static Readers Work (Zero Execution)

Four JDK 25+ programs under `scripts/` inspect JVM bytecode and NBT as pure data (empty classpath,
no class loading, no static initializers run):

- `ReadRegistrations.java`: Extracts straight-line item, block, entity, egg, food, crop, goal,
  sound, spawn, layout, and settings declarations.
- `ReadPortHooks.java`: Reads Mixin annotations (`@Inject`, `@Redirect`, `@ModifyArg`, etc., with
  `at`, `ordinal`, `priority`, `cancellable`), Forge/NeoForge/Fabric event listeners, Zeta
  `@PlayEvent`/`@LoadEvent` modules, and direct call targets.
- `CompareMethods.java`: Compares JVM method bodies and signatures between `--against` old and new
  JARs to pinpoint exact behavioral diffs.
- `ReadStructureRefs.java`: Performs bounded, read-only NBT inspection for Jigsaw templates, pools,
  and processors.

**Critical limit of static scans:** Reflection, dynamic dispatch, remapped names, indirect
registration, conditional Mixin plugins, and nested JARs can hide behavior. Always inspect
`warnings` and `nested_archives` in `--json` output and verify behavior live.

## Step 1: Run the Minimum High-Signal Static Scan

For a new mod or release update, run:

```sh
# Full machine-readable plan (registrations, candidate data, module audit, registry refs, hook impact)
python scripts/port_batch.py cache/new.jar --plan --port-dir mods/<crate> --json > cache/plan.json

# Ranked gameplay hooks mapped against scripts/port_hook_candidates.json
python scripts/port_batch.py cache/new.jar --hooks --port-dir mods/<crate> --limit 30 --json > cache/hooks.json

# On a release update, inspect exact changed method bodies
python scripts/port_batch.py cache/changed.json --methods --json > cache/methods.json
```

Read the JSON outputs selectively:
1. Check `warnings` and nested JAR counts first (shadowed/nested mods can hold core mechanics).
2. Compare **recognized declarations** vs. **skipped declarations / refusals** per subsystem.
3. Read `releases[].hooks` for candidate Rust ABI mappings vs. **unmapped targets**.
4. Check `registry_references` (advisory check of literal `minecraft:` game events, sounds,
   particles, attributes, and status effects against the current engine version).

## Step 2: Classify Refusals (Why the Importer Said No)

When a generator refuses an item, block, setting, goal, or layout, do not force-hack the JSON.
Classify the refusal into one of four buckets:

| Refusal type | Typical cause in Java mod | Right action |
| :--- | :--- | :--- |
| **Dynamic / computed constructor** | Conditional config default, runtime capacity formula, non-literal layout math | Keep out of `src/release_*.rs`; implement in handwritten Rust and add a server scenario |
| **Shared custom Java helper** | Custom AI goal reused across many species (e.g., custom wander/swim goal) | Inspect the classfile; if pure parameters + reusable logic, implement one Rust helper and bind via `goal-adapters.json` (pinned by classfile SHA-256) |
| **Multi-writer or ambiguous state** | Config field mutated by a second writer or helper method; ambiguous field name | Audit all writers via `--hooks` / bytecode; own the state machine in handwritten Rust |
| **Unsupported serializer / loader / custom mesh** | Custom recipe serializer, custom model loader, bespoke client renderer | Check if `api/src/` already supports the mechanic; otherwise record as an explicit gap or open an ABI/host change |

## Step 3: Build a Concrete Hand-Port Work Packet

Before writing handwritten Rust for any non-trivial mod, produce a compact Work Packet (in your
notes or PR description) with four sections:

1. **Automated & Locked Scope**
   - Exact JAR filename + SHA-256.
   - Data families imported (`recipes`, `tags`, `unlocks`, `ores`, `structures`).
   - Module families generated and adopted in `module-lock.json` (`settings`, `layouts`, `models`,
     `goal`, `spawn`, `sound`, `motion`, `entity`, `egg`, `diet`, `book`, `maps`).
2. **Handwritten Rust Scope (Ordered by Player Impact)**
   - Each unmapped or custom Java hook (`ClassName.method(Desc)`) -> target `api/src/` ABI hook
     (checking `scripts/port_hook_candidates.json` for event timing, cancellation, and return-value
     semantics) -> planned Rust file under `mods/<crate>/src/`.
   - Each custom block entity, container/menu interaction, energy/fluid/item network, projectile, or
     boss mechanic.
   - Each cross-mod integration (Curios, Create kinetics, Polymorph, Farmer's Delight).
3. **Required Verification Plan**
   - `hook-checks.json` mappings to add as each handwritten hook lands.
   - Server scenarios (`tests/scenarios/`) including reload/persistence and `port_recovery.py`
     forced-crash conservation checks for inventories or energy transfers.
   - Visual/client checks (`--verify-art`, `--verify-client`, `tests/client/`) for models, rigs,
     signs, and custom menus.
4. **Explicit Unknowns & Out-of-Scope Gaps**
   - Nested JARs not inspected, reflection-driven hooks, restricted upstream assets kept local in
     `cache/`, and client-only visual effects still pending companion/client work.

## Anti-Patterns to Avoid

- **Counting recognized registrations as "ported":** Generating `src/release_settings.rs` or
  `src/release_layouts.rs` does nothing until handwritten `src/lib.rs` wires those constants into
  real gameplay and a live scenario exercises them.
- **Hand-editing locked `src/release_*.rs` files:** Any local edit breaks `module-lock.json` on the
  next update. Put custom logic and performance tuning in handwritten Rust, or update the generator
  and run `--modules --regenerate <family> --write`.
- **Committing upstream art or prose into `mods/`:** Keep `-AssetPack` ZIPs, `-BookJar` inputs,
  and `cache/port-trials/` strictly local under `cache/`.
- **Ignoring Minecraft version upgrades when mod JARs are unchanged:** Always rerun `--plan` (for
  `registry_references` drift like renamed `minecraft:` sounds/effects) and `--verify-art
  --client-jar <new-client.jar>` after engine bumps.
