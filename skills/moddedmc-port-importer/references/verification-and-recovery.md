# Verification Suites & Failure Recovery Ladder

Static generation is only half the port. Every ported behavior must be verified against a live
native server and, for visual/UI/model behavior, an isolated Minecraft 26.3 client.

## 1. Live Server Probes & Gameplay Suites

### Preflight First (Zero Server Launch Cost)
Always preview scenario selection and dependency resolution before booting servers:

```sh
python scripts/port_batch.py cache/releases.json --verify-actions --scenario "*" --list-scenarios --json
python scripts/port_batch.py cache/releases.json --verify-actions target/mods --pack-boot --list-scenarios --json
```

`--list-scenarios --json` validates fixture declarations, `scripts/mod-dependencies.json` graphs,
missing providers, duplicate declarations, self-dependencies, and dependency cycles without running
Cargo or booting a server.

### Package Build Modes
- **Omit the `MODS` directory** after `--verify-actions` or `--verify-client`: builds each required
  workspace crate once into a fresh trial directory via `scripts/pack-mod.ps1`.
- **Pass `target/mods`** (or a prior trial's `mods/` directory): runs those exact pre-built `.mmc`
  packages directly without rebuilding.

### Targeted Live Probes
Use these against a trusted `.mmc` directory to catch registration, loot, tag, or recipe regressions
across an entire pack in one boot:

```sh
python scripts/port_batch.py cache/releases.json --verify-items target/mods
python scripts/port_batch.py cache/releases.json --verify-mobs target/mods
python scripts/port_batch.py cache/releases.json --verify-blocks target/mods
python scripts/port_batch.py cache/releases.json --verify-tags target/mods
python scripts/port_batch.py cache/releases.json --verify-filters target/mods
python scripts/port_batch.py cache/releases.json --verify-recipes target/mods
```

### Generated Creature & Pack-Boot Checks
```sh
# Multi-package startup + player restart persistence (3 marked emeralds survive stop/restart)
python scripts/port_batch.py cache/releases.json --verify-actions target/mods --pack-boot --with-package curios --no-cache

# Generated entity/AI checks (pick any combination; --select narrows to specific species)
python scripts/port_batch.py cache/mod.jar --port-dir mods/alexs-mobs --verify-actions target/mods \
  --entities --diets --motion --movement --breeding --select "alexsmobs:moose"
```

### Forced-Crash Conservation Checks (`port_recovery.py`)
For mods that move items, fluids, or energy across containers/blocks/entities, generate paired
pre-commit and post-commit crash recovery scenarios:

```sh
python scripts/port_recovery.py path/to/recovery-fixture.json --out cache/recovery --write
```

## 2. Art, Model, Rig, Sign & GUI Verification

### Full Installed-Package Art Trial (`--verify-art`)
Boots the native server to capture every registered block/item model before fallback substitution,
stages missing local art into disposable copies under `cache/port-trials/art-*/after/mods`, checks
GeckoLib `moddedmc/rigs` descriptors, and places dynamic signs/hanging signs in a fresh grid:

```sh
python scripts/port_batch.py cache/releases.json --verify-art target/mods \
  --with-package curios --client-jar cache/client-26.3.jar \
  --art-baseline cache/port-trials/art-PREVIOUS/results.json
```

Key checks inside `--verify-art`:
- **`--client-jar <26.3.jar>`**: Indexes stock client models/sprites without copying them; catches
  broken vanilla parent paths and missing compass frames after Minecraft updates.
- **`--art-baseline <prev/results.json>`**: Fails if any previously verified ID disappears, drops
  to stock-only, or loses a verified GeckoLib rig (`baseline.regressions`).
- **Animated rigs**: Inspect `rigs.clients` in `results.json` and run the generated
  `client-rigs-*.txt` scenes with `after/mods` and `MODDEDMC_TESTKIT_RIGS=1`.
- **Dynamic signs**: Run the emitted `client-signs-*.txt` scenes with `after/mods` and inspect
  captures for centered posts, complete boards, visible chains, and saved editor text.

### Served Resource-Pack Audit (`port_art.py --served`)
Verify that the actual resource-pack ZIP served to clients contains every declared model, texture,
and GUI screen without silent fallback substitutions:

```sh
python scripts/port_art.py --port mods/storagenetwork --screens --served path/to/server/cache/moddedmc/resource-pack-HASH.zip
```

## 3. Isolated 26.3 Client Suites (`--verify-client`)

Requires the client harness setup documented in `docs/CLIENT-HARNESS.md`.

```sh
# Always preview first (checks cross-mod setup commands like setblock/give/summon for missing --with-package)
python scripts/port_batch.py cache/create.json --verify-client target/mods --scenario "cei-*" --list-scenarios

# Run packaged-assets-only check (strict certification mode)
python scripts/port_batch.py cache/create.json --verify-client target/mods --scenario "cei-*"

# Run local inspection with release fallback art (does NOT certify packaged artwork)
python scripts/port_batch.py cache/create.json --verify-client target/mods --scenario "cei-*" --release-art
```

Use forward slashes for nested suites (e.g., `refinedstorage/*` or `refinedstorage/grid-search`).
Remember that `--release-art` is for local debugging only; it does not prove the shipped `.mmc`
packages contain the artwork.

## 4. Inspecting Results & Narrowing Retries

Never re-run an entire multi-mod batch blindly after a partial failure:

```sh
# 1. Read failures first without booting a server or rescanning JARs
python scripts/port_batch.py --results cache/port-trials/actions-EXAMPLE/results.json
python scripts/port_batch.py --results cache/port-trials/client-EXAMPLE/results.json --json

# 2. Retry only failed, blocked, and pending scenarios after fixing the cause
python scripts/port_batch.py cache/releases.json --verify-actions --scenario "*" \
  --retry-from cache/port-trials/actions-EXAMPLE/results.json
python scripts/port_batch.py cache/releases.json --verify-client --scenario "create-new-age-*" \
  --retry-from cache/port-trials/client-EXAMPLE/results.json
```

Note: `--retry-from` only filters locally selected fixtures and never inherits earlier passes as a
full certification. Once green, rerun the full selection cleanly without `--retry-from` (and with
`--no-cache` if validating a runtime or cache-sensitive fix).

## 5. Failure Recovery Ladder

Match the failure symptom to its exact root cause before retrying:

| Failure class | Symptom | Correct recovery step |
| :--- | :--- | :--- |
| **Environment / tool missing** | JDK < 25 error, missing `pack-dev` or `moddedmc-bot`, missing harness | Verify `python --version` (>= 3.11), `java -version` (>= 25), build `pack-dev` + `moddedmc-bot` (or pass `--bin-dir`), check `docs/CLIENT-HARNESS.md` |
| **Lock or policy mismatch** | `--modules` or `--plan` exits 1 with `policy or generator changed` or `local edits` | Diff on-disk `src/release_*.rs` against generator output; move handwritten tweaks out of the locked file, or re-adopt on the recorded release if policy changed intentionally |
| **Update safety stop** | `--modules --against` refuses due to retired spawn, retargeted egg, reduced capacity, or watched layout class | Inspect upstream diff (`--methods --json`); review save-migration impact, update `*-rules.json` deliberately, test, then re-adopt |
| **Blocked scenario (missing dep)** | Preflight blocks a scenario citing an unknown namespace in `setblock`/`give`/`summon` or `mods` line | Add the suggested `--with-package <name>` or include the dependency in the manifest; re-check with `--list-scenarios` |
| **Server scenario step failure** | Nonzero exit in `--verify-actions` | Run `--results <results.json>` and inspect `steps.json` (phase, line, preceding command, recent server replies); reproduce one case with `--scenario` or `--select`, fix Rust, then `--retry-from` |
| **Art / model / rig regression** | `--verify-art` flags `unresolved`, `lost`, `vanilla_only`, or `baseline.regressions` | Check `results.json` for missing parent/texture paths or 26.3 stock renames (`--client-jar`); fix model/rig descriptor or stage missing local art in `cache/` |
| **Client visual/render mismatch** | Client scenario fails or capture shows broken UV/missing frames | Inspect `reports/` logs and screenshots in `cache/port-trials/client-*/`; verify served pack via `port_art.py --served` and test without `--release-art` |
