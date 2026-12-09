---
name: senior-rust-cli-tui
description: 'Rust CLI and TUI pack (2026): clap 4.6 derive, clap_complete, dialoguer,
  indicatif, crossterm 0.29, ratatui 0.30, and the terminal lifecycle. Covers argument
  design, exit codes, config precedence, progress and prompts, event loops, layout,
  widgets, rendering performance, accessibility, and testing. Use when building or
  reviewing command-line tools, interactive prompts, or full-screen terminal UIs.'
---

# Rust CLI and TUI

Reference pack for command-line tools and terminal UIs: argument parsing, output, prompts, progress, event loops, rendering, and testing. Depth lives in `references/`.

## Baseline (2026)

- **clap 4.6.x** (derive) + `clap_complete` 4.6 for shell completions; `clap-verbosity-flag` 3.
- **dialoguer 0.12** for interactive prompts; **indicatif 0.18** for progress bars/spinners.
- **crossterm 0.29** for terminal control and events; **ratatui 0.30.x** for widgets and layout (feature-gated backends, e.g. `termina`).
- `console` 0.16 underpins dialoguer/indicatif styling.
- Versions are floors or "verify upstream".

## Non-Negotiable Core Rules

1. **CLI is an API.** Stable flags, `--help` text, exit codes, and machine-readable output are contracts. Breaking them needs a major version.
2. **Exit codes are meaningful.** `0` success, `1` runtime failure, `2` usage error (clap's default), distinct codes for well-known failures where scripts depend on them.
3. **stdout is for data, stderr is for logs/UI.** Piping must work: JSON/CSV to stdout, progress and diagnostics to stderr or a TTY. See `./references/01-cli-clap.md`.
4. **Respect non-TTY.** Disable color, spinners, and prompts when stdout/stderr is not a terminal or `NO_COLOR`/`CLICOLOR=0` is set; never block a script waiting for input.
5. **Config precedence is fixed and documented:** defaults < config file < env < flags. See `./references/01-cli-clap.md`.
6. **TUI must restore the terminal.** Raw mode and alternate screen are always undone, including on panic; use a guard. See `./references/02-tui-ratatui.md`.
7. **Render from state, never mutate during draw.** The event loop updates a model; the draw pass is pure. This keeps rendering testable and avoids borrow fights.
8. **Do not spin.** Block on events with a timeout; redraw only on input, tick, or resize.

## Decision Tables

### CLI toolkit

| Need | Use |
|---|---|
| Argument parsing | `clap` derive |
| Shell completions | `clap_complete` (`generate`) |
| `-v/-q` counting | `clap-verbosity-flag` |
| Interactive prompts | `dialoguer` |
| Progress/spinner | `indicatif` |
| Color/detection | `anstream`/`anstyle` (clap) or `console` |
| Config file | `serde` + `toml`/`figment` |
| Logging | `tracing` + `tracing-subscriber` |

### TUI stack

| Need | Use |
|---|---|
| Widgets/layout | `ratatui` 0.30 |
| Terminal backend/events | `crossterm` 0.29 |
| Async events | `tokio` + `crossterm` `EventStream` |
| Text wrapping | `textwrap` / ratatui `Paragraph` |
| Syntax highlighting | `syntect`/`tree-sitter` (measure cost) |

### Output format

| Consumer | Format |
|---|---|
| Humans | tables/compact text, color only on TTY |
| Scripts | `--json`/`--format json`, one object per line or a single document (document which) |
| Pipelines | newline-delimited records; no ANSI |
| Logs | stderr, structured; never interleaved with data |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-cli-clap.md` | clap derive design, args/subcommands, validation, config precedence, env, completions, exit codes, stdout/stderr, color/TTY, progress, prompts, testing | Designing or reviewing a CLI, fixing output/piping, adding config or completions |
| `./references/02-tui-ratatui.md` | Terminal lifecycle, raw mode guard, event loop, crossterm events, ratatui layout/widgets, state vs draw, performance, resize, accessibility, snapshot testing | Building or debugging a TUI, fixing flicker/CPU, restoring the terminal on panic |

## Load Order

- CLI design/output/config: `./references/01-cli-clap.md`.
- TUI loop/layout/rendering: `./references/02-tui-ratatui.md`.
- Cross-cutting (testing, performance): both.
- Load only what the task needs.

## Review Workflow

1. Define the command surface and exit codes before code.
2. Declare the config precedence and machine-readable output.
3. Implement parsing/validation, then business logic behind a trait.
4. Wire progress/prompts only when interactive.
5. For TUIs, build the state model, then the event loop, then the draw pass.
6. Test parsing, output, and a render snapshot.
7. Verify non-TTY, `NO_COLOR`, `--help`, and panic restoration.

## Port

- **Port id** — `skill://senior/rust-cli-tui` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes** 1. `skill({ name: "rust-cli-tui" })`; Claude Code reads `<skills-dir>/rust-cli-tui/SKILL.md`. 2. Orchestrator: read `SKILL.md` then needed refs. 3. Not installed: degrade gracefully.
- **Consumer contract** — `metadata.consumers` lists allowed agents; reference as `load skill senior-rust-cli-tui (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
