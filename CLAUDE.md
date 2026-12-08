# CLAUDE.md: TTYD64 port on PaperBoat

This file holds the stable rules for working on the TTYD64 port in this repository. Current state, open PRs and the next task are in [ttyd64-port STATUS.md](https://github.com/willypete10ag/ttyd64-port/blob/main/STATUS.md). The full contributor rules are in [ttyd64-port AGENTS.md](https://github.com/willypete10ag/ttyd64-port/blob/main/AGENTS.md). Where the older `AGENTS.md` in this repository conflicts with this file (per-PR evidence publication, owner approval for each merge), this file and ttyd64-port's [ADR 0009](https://github.com/willypete10ag/ttyd64-port/blob/main/docs/decisions/0009-claude-led-workflow.md) win.

## What this branch is

`ttyd64/main` is a fork-only integration branch. It is PaperBoat (the native PC port of Paper Mario) plus the TTYD64 mod's gameplay, behind a per-save mode. One build plays both modes: a new save file chooses Vanilla or TTYD64, and existing saves stay Vanilla.

- All port work goes in PRs into `ttyd64/main`, one PR per goal, roughly under 800 lines of gameplay code unless generated.
- Never merge into `develop`, never push upstream, and never open PRs against the upstream PaperBoat repository.
- Claude may merge its own PR into `ttyd64/main` when CI is green on every required check, the PR adds ROM-free tests for the rules and data it touches, and the review (Codex or ChatGPT) has no unresolved blocking comments.

## The TTYD64 source and how to cite it

The behavioral reference is [willypete10ag/ttyd64](https://github.com/willypete10ag/ttyd64), pinned at `b8d2058ea057b2dfc168f2d909a2a2ea0927ce17`. It is a Star Rod mod project, so its changes live in `globals/patch` (global patches), `battle/` (enemy and partner `.bpat` files), `map/src` and `map/patch` (map scripts), and data files such as `globals/Items.xml`, `globals/Moves.xml`, `globals/ItemTable.csv` and `battle/ActorTypes.xml`. Do not modify it.

The target is "plays like TTYD64." Take numbers, tables and scripts from the source. Cite the source file and line in a code comment and in the PR description, for example:

```c
// TTYD64 b8d2058e globals/patch/PartnersHP.patch:<line>: <what the ported code does>
```

Translate behavior into typed native code. Do not copy ROM-address hooks, and do not assume N64 offsets or Star Rod indices match native structs or IDs. New items, moves and messages get appended native IDs.

ROM-free copies of the source files that tests read are in `tests/reference/`, named `ttyd64-b8d2058-<file>`.

## Mode gating

Every TTYD64 behavior must check the saved file mode:

- `ttyd64_mode_enabled()` for the running file, declared in `include/ttyd64_mode.h`.
- Functions that take the mode explicitly, such as `ttyd64_mode_bp_cost(mode, moveID, vanillaCost)` and `ttyd64_mode_fp_cost`, for code that also runs on save previews.

Do not add process-wide toggles, CVars or debug flags as a substitute. Developer-only content (see `src/ttyd64_playtest.c`) must never appear in a normal save of either mode.

## Invariants

1. **Vanilla behavior never changes.** With the mode off, every code path must behave exactly as unmodified PaperBoat. Static vanilla tables stay vanilla; TTYD64 values come from mode-aware lookups.
2. **Saves stay compatible.** The mode and TTYD64-only state (such as partner HP) are optional versioned fields in the native `ship` JSON (`src/dx/versioning.c`, `src/ttyd64_mode_json.cpp`, `src/ttyd64_health_json.cpp`). Never change the layout of `PlayerData`, `PartnerData` or the legacy save prefix. Old, imported and malformed saves load as Vanilla. Never infer the mode from inventory, partner HP or flags.

## Where the port code lives

| File | What it holds |
| --- | --- |
| `include/ttyd64_mode.h`, `src/ttyd64_mode.c` | The running file's mode, mode-aware BP and FP costs, Double Dip menu costs, appended consumable list. |
| `src/ttyd64_mode_json.cpp`, `src/ttyd64_health_json.cpp` | Reading and writing the mode and partner HP in save JSON. |
| `include/ttyd64_partner_hp.h`, `src/ttyd64_partner_hp.c` | Partner HP for all eight partners: storage, world and battle readiness, healing, defeat state. |
| `include/ttyd64_partner_status.h`, `src/ttyd64_partner_status.c` | Partner status effects and per-partner battle data. |
| `include/ttyd64_actor_modifiers.h`, `src/ttyd64_actor_modifiers.c` | Timed attack and defense modifiers kept beside actors, without changing actor structs. |
| `include/ttyd64_rules.h`, `src/ttyd64_rules.c` | Pure rules: new statuses, badge and item rules, appended item ranges. Built into the test library. |
| `include/ttyd64_status_items.h`, `src/ttyd64_status_items.c`, `src/battle/move/item/ttyd64_status.c` | New status items and their battle scripts. |
| `include/ttyd64_assets.h`, `include/ttyd64_flags.h` | Appended message IDs and reserved save flags. |
| `src/ttyd64_playtest.c` | The developer playtest scenario. |
| `port/ttyd64/` | Published TTYD64 source artwork and messages, converted at build time by `tools/porting/build_badge_assets.py`. `ROSTER.md` maps partner callsites. |
| `tests/` | ROM-free tests: `ttyd64_logic_tests.cpp` and `check_source_rules.py`. |
| `tools/porting/` | Windows playtest launcher and the older GDB fixtures (ROM required). |

Gameplay hooks also live in existing native files, gated by the mode, for example `src/battle/partner/*.c`, `src/battle/states/`, `src/inventory.c`, `src/item_entity.c`, `src/entity/HeartBlock.c` and `src/pause/`. Search for `ttyd64_` to find them.

## Build and test

```bash
cmake --preset ninja-release
cmake --build build/ninja-release --parallel
ctest --test-dir build/ninja-release --output-on-failure -R 'ttyd64_(gameplay_logic|source_rules)'
```

CI (`.github/workflows/build.yml`) uses GCC 14 on Linux, ClangCL on Windows and the `ninja-release` preset on macOS, and runs the same CTest filter. `.github/workflows/clang-format.yml` needs clang-format 21 or newer. Format changed files before pushing.

The ROM-free tests need no game data. Running the game, the GDB fixtures in `tools/porting/` and Windows playtests need a ROM. Those checks happen only at milestones on Will's PC, so do not add new GDB fixtures or `results/` folders per PR.

## Pull requests

- Branch from the current `ttyd64/main`.
- The description cites the TTYD64 source files and lines, says what was tested and how, and lists known gaps.
- Keep unrelated changes, such as build fixes in shared headers, in their own PR.
- Never commit ROMs, extracted game assets, saves, binaries or credentials.

At the end of a thread, rewrite ttyd64-port `STATUS.md` and add a short handoff there. Do not add dated status sections to this file.
