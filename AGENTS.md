# TTYD64 port contributor rules

The rules for working on the TTYD64 port in this repository are in [CLAUDE.md](CLAUDE.md). They apply to every contributor, human or model, including Codex. The full project rules are in [ttyd64-port AGENTS.md](https://github.com/willypete10ag/ttyd64-port/blob/main/AGENTS.md), current state is in [ttyd64-port STATUS.md](https://github.com/willypete10ag/ttyd64-port/blob/main/STATUS.md), and the decisions behind them are in [ADR 0009](https://github.com/willypete10ag/ttyd64-port/blob/main/docs/decisions/0009-claude-led-workflow.md) and [ADR 0007](https://github.com/willypete10ag/ttyd64-port/blob/main/docs/decisions/0007-per-save-ttyd64-mode.md).

In short:

- Port work goes in PRs into `ttyd64/main`. Never merge into `develop` and never push upstream.
- Every TTYD64 behavior is gated by the saved file mode (`ttyd64_mode_enabled()`). Vanilla behavior never changes, and saves stay compatible.
- Every PR needs green CI (Linux, Windows, macOS, clang-format and the ttyd64 CTests), ROM-free tests for the rules and data it touches, and a description that cites the TTYD64 source file and line.
- Claude implements and may merge its own PR into `ttyd64/main` once CI is green and the review has no unresolved blocking comments. Codex reviews PR diffs and does not push to a branch Claude is working on. Will approves milestone scope and playtests at milestone ends.
- ROM-based checks (GDB fixtures, playtests) happen only at milestones on Will's PC. New fixtures and `results/` folders are not required per PR.

The earlier version of this file, with the B01-era scope limits and per-PR evidence rules, is superseded. It is preserved in Git history at commit `7f661e7` ([view](https://github.com/willypete10ag/PaperBoat/blob/7f661e7609589d0af8cb3895184057fdad833ed6/AGENTS.md)).
