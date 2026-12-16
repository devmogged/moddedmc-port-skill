# moddedmc-port-skill

An installable Agent Skill that teaches coding agents (Claude Code, Codex, Cursor, Gemini CLI, and other Agent Skills compatible tools) how to reverse-engineer Java Minecraft mod JARs and port them cleanly into native Rust crates for [`devmogged/moddedMC-rust`](https://github.com/devmogged/moddedMC-rust) using the repository's 93-script importer toolchain (`scripts/port_*.py`).

## Why This Skill Exists

`devmogged/moddedMC-rust` ships a substantial static-analysis, policy-driven Rust codegen, asset-staging, and live server/client verification suite across 22 CLI entrypoints and 4 read-only Java classfile/NBT readers. Without an agent skill, agents either ignore the importer and hand-port boilerplate slowly, or run commands blindly and conflate static file counts with verified gameplay.

Inspired by the staged evidence-first discipline of **Reverse Engineer Anything (REA)**, this skill turns `scripts/port_*.py` into a structured, fail-closed reverse-engineering and porting workflow:

1. **Target routing first**: Pick the exact CLI entrypoint from the supplied artifact (Modrinth pack/slug, local JAR, release update pair, specific subsystem, or installed `.mmc` packages) without wasted setup scans.
2. **Untrusted artifact discipline**: Read Java bytecode, JSON, and NBT strictly as data (empty classpath, zero Java execution), preserve SHA-256/SHA-512 release digests, and keep downloaded JARs and restricted art inside git-ignored `cache/`.
3. **Clean split between automation and hand-porting**: Automate the 12 lock-tracked module families, recipes, ores, structures, unlocks, and art staging; turn every refusal and unsupported Java hook into a concrete **Work Packet** for handwritten Rust.
4. **Live evidence over static optimism**: Prove real player actions on fresh native servers (`--verify-actions`) and isolated 26.3 clients (`--verify-client`, `--verify-art`), and use `--results` plus `--retry-from` instead of blind retries.

## Install

### One-command universal install (`npx skills`)

```bash
npx skills add devmogged/moddedmc-port-skill
```

To install globally across supported agents:

```bash
npx skills add devmogged/moddedmc-port-skill -g
```

### Manual install

Clone the repository and copy or symlink `skills/moddedmc-port-importer` into your agent's skills directory:

- **Claude Code**: `~/.claude/skills/moddedmc-port-importer` (or `.claude/skills/moddedmc-port-importer` in a checkout)
- **Codex / Open Agents**: `~/.agents/skills/moddedmc-port-importer` (or `.agents/skills/moddedmc-port-importer`)
- **Cursor**: `.cursor/skills/moddedmc-port-importer`
- **Gemini CLI**: `~/.gemini/skills/moddedmc-port-importer`

## Prerequisites

Run commands from a checkout of [`devmogged/moddedMC-rust`](https://github.com/devmogged/moddedMC-rust):

- **Python 3.11+** (standard library for core scans; Pillow only when compositing tiled GUI backgrounds via `screen-art.json`)
- **JDK 25+** for classfile/bytecode readers (`CompareMethods.java`, `ReadPortHooks.java`, `ReadRegistrations.java`, `ReadStructureRefs.java`)
- **Rust / Cargo + built `pack-dev` and `moddedmc-bot`** for live server verification (`--verify-actions`, `port_pack.py --verify`, `port_suite.py --verify`)
- **Isolated 26.3 client harness** (see `docs/CLIENT-HARNESS.md` in `moddedMC-rust`) for `--verify-client` and sign/rig visual checks

## Skill Layout

```text
skills/moddedmc-port-importer/
├── SKILL.md                                   # Core orchestrator, invariants, routing tree, staged workflow
└── references/
    ├── cli-routing.md                         # Verified command cookbook across all 22 scripts/port_*.py CLIs
    ├── rules-and-locks.md                     # Exact schemas for all 12 *-rules.json files, module-lock.json, release-lock.json
    ├── evidence-and-work-packets.md           # REA-style static evidence, hook mapping, refusal taxonomy, Work Packets
    └── verification-and-recovery.md           # Server probes, client harness, art/rig/sign checks, failure recovery ladder
```

## Example Prompts After Installing

- *"Port `create-ultimate-factory` from Modrinth into `moddedMC-rust` using the importer, then hand-port anything refused and verify it on a fresh server."*
- *"Compare `cache/old.jar` against `cache/new.jar` for `mods/storagenetwork`, update the lock-tracked modules cleanly, and list the handwritten hooks impacted by method changes."*
- *"Audit `mods/quark` for missing display models, animated rigs, and dynamic signs against the local JAR and 26.3 client JAR."*
- *"Inspect `cache/mod.jar` and build a Work Packet separating what `scripts/port_*.py` can generate from the custom Java hooks we need to implement in Rust."*

## License

Apache-2.0. See [LICENSE](LICENSE).
