# clap CLI Design, Output, Config, and Testing

Scope: clap 4.6 derive commands, validation, config precedence, env, completions, exit codes, stdout vs stderr, color/TTY detection, progress bars, prompts, and CLI testing.

## Command design

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "mytool", version, about, propagate_version = true)]
struct Cli {
    /// Increase verbosity (-v, -vv)
    #[arg(short, long, action = clap::ArgAction::Count, global = true)]
    verbose: u8,

    #[command(subcommand)]
    command: Command,
}

#[derive(Subcommand)]
enum Command {
    /// Fetch a resource
    Get {
        /// Resource id
        id: u64,
        /// Output format
        #[arg(long, value_enum, default_value_t = Format::Text)]
        format: Format,
    },
}
```

- Subcommands for distinct verbs; global flags (`-v`, `--config`) marked `global = true`.
- Use `value_enum` with `clap::ValueEnum` instead of hand-parsing strings.
- `about`/`long_about` and per-arg doc comments become `--help`; treat as user-facing docs.
- `propagate_version = true` keeps `-V` consistent across subcommands.
- Required vs optional: ask for what you need; provide `default_value_t` only when the default is genuinely safe.
- Avoid positional arguments when flags are clearer; more than two positionals is a smell.

## Validation

- Validate in the parser when it is about shape (ranges, formats) and in the service when it needs IO/context.
- Custom parser: `#[arg(value_parser = parse_duration)]` returning `Result<T, String>` or a typed error.
- Cross-field validation: build a `Config` via `TryFrom<Cli>` after parsing; report all errors at once where possible.
- Do not silently clamp invalid input; fail with a clear message and exit 2.

```rust
fn parse_duration(s: &str) -> Result<std::time::Duration, String> {
    humantime::parse_duration(s).map_err(|e| e.to_string())
}
```

## Config precedence

Fixed order, tested once:

```
defaults  <  config file  <  environment  <  CLI flags
```

```rust
#[derive(Debug, serde::Deserialize)]
struct FileConfig { /* optional fields */ }

fn resolve(cli: Cli) -> anyhow::Result<Config> {
    let file = load_file(cli.config.as_deref())?;   // lowest above defaults
    let cfg = merge(file, std::env::vars())?;        // env overrides file
    merge(cfg, cli.into_flags())                      // flags win
}
```

- Environment variables: prefix (`MYTOOL_*`), document each, support `MYTOOL_LOG`.
- `--config <path>` plus an XDG default (`~/.config/mytool/config.toml`) via `dirs`.
- Never load a `.env` in production; `dotenvy` is a dev-only convenience.
- Print the effective config (`--print-config`) with secrets redacted for debugging.
- Fail fast with file/key context; no partially-applied config.

## Output discipline

| Stream | Content |
|---|---|
| stdout | data only (text/JSON/CSV), never prose status |
| stderr | logs, progress, prompts, warnings |
| exit code | outcome |

- `--json` should be stable, versioned, and documented; use `serde_json` with `#[serde(rename_all = "camelCase")]` if that is the house style.
- Newline-delimited JSON for streaming/records; a single array/document for batch — pick one per command and document it.
- Tables: align for humans, but disable padding/ANSI for machines.
- Do not print "Done!" to stdout when the command produces data.

## Color and TTY

- Detect once: `std::io::stdout().is_terminal()` / `stderr().is_terminal()`.
- Honor `NO_COLOR` (any value) and `CLICOLOR=0`; honor `CLICOLOR_FORCE` sparingly.
- clap can color help automatically; `anstyle`/`anstream` handle detection.
- `--color auto|always|never` flag overrides detection.
- In tests and CI, force `never` to keep output stable.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | generic runtime failure |
| 2 | usage error (clap) |
| 3+ | documented domain failures (optional, for scripts) |

- Return `std::process::ExitCode` from `main` (or `anyhow` + a wrapper) instead of `std::process::exit` scattered through code.
- Print the error chain to stderr; print nothing to stdout on failure.
- Distinguish "not found" from "invalid input" when scripts branch on it.

```rust
fn main() -> std::process::ExitCode {
    match run() {
        Ok(()) => std::process::ExitCode::SUCCESS,
        Err(e) => { eprintln!("error: {e:#}"); std::process::ExitCode::FAILURE }
    }
}
```

## Completions

```rust
use clap::CommandFactory;
use clap_complete::{generate, Shell};

fn print_completions(shell: Shell, cmd: &mut clap::Command) {
    generate(shell, cmd, cmd.get_name().to_string(), &mut std::io::stdout());
}
```

- Generate on demand (`completions <shell>`) or ship files in packages.
- Keep the binary name stable; completions embed it.
- Re-run after changing subcommands/flags.

## Progress and prompts

### indicatif

- Only when stderr is a TTY; otherwise log occasional lines or nothing.
- `ProgressBar::new(len)` for known totals, `ProgressBar::new_spinner()` for unknown.
- `enable_steady_tick` keeps the spinner alive; call `finish_and_clear`/`finish_with_message`.
- Do not share one bar across threads without `Arc` or use `MultiProgress`.

```rust
use indicatif::{ProgressBar, ProgressStyle};
let pb = ProgressBar::new(total);
pb.set_style(ProgressStyle::with_template("{bar:40} {pos}/{len} {msg}")?);
for item in items { process(item); pb.inc(1); }
pb.finish_and_clear();
```

### dialoguer

- Only when `stdin` is a TTY; otherwise require flags or fail with guidance.
- Provide a non-interactive path (`--yes`, `--name`, `--force`) for automation.
- `Confirm`, `Input`, `Select`, `MultiSelect`; validate with `Input::validate_with`.
- Never prompt inside a loop of machine-driven operations.

## Logging

- `tracing` + `tracing-subscriber` to **stderr** (`with_writer(std::io::stderr)`).
- `-v/-q` map to `EnvFilter` levels; `RUST_LOG` overrides for debugging.
- JSON logs only with `--log-format json`; default human format for a CLI.
- Do not mix stdout data with log lines.

## Testing

- `assert_cmd` + `predicates` for end-to-end CLI behavior (args, stdout, stderr, exit code).
- `trycmd`/`snapbox` for `--help` and docs snapshots; keep them updated intentionally.
- Parse tests: `Cli::try_parse_from(["mytool", "get", "42"])`.
- Force `NO_COLOR=1` and a fixed locale in tests.
- Test non-TTY behavior by piping; assert no prompts and no ANSI.
- Test config precedence with temp files and env (serialize env access or use a subprocess).

```rust
#[test]
fn get_requires_id() {
    assert_cmd::Command::cargo_bin("mytool").unwrap()
        .args(["get"]).assert().failure().code(2);
}
```

## Packaging

- `cargo install --path .` / `cargo dist` for multi-platform release binaries.
- Set `[[bin]]` name, `rust-version`, and `repository`/`license` in `Cargo.toml`.
- Ship man pages/completions where the platform expects them.
- Keep startup fast: avoid heavy work before parsing; `--help` should be instant.

## Anti-Patterns

- Status/prose on stdout, breaking pipes.
- Prompts or spinners when not a TTY; scripts hang.
- ANSI codes when `NO_COLOR` is set or output is piped.
- Ad-hoc `process::exit(1)` deep in code with no context.
- Config precedence that differs per command.
- Unstable JSON shape between releases.
- `unwrap()` on user input; panics leak as code 101.
- Heavy initialization before `--help`.

## Checklist

- [ ] Command surface, flags, and exit codes documented.
- [ ] `--help` is accurate and tested.
- [ ] Validation errors are clear and exit 2.
- [ ] Config precedence fixed and tested; env prefix documented.
- [ ] stdout is data only; logs/progress on stderr.
- [ ] `NO_COLOR`/TTY detection and `--color` implemented.
- [ ] `--json`/`--format` stable for scripts.
- [ ] Prompts have non-interactive alternatives.
- [ ] Completions generated and shipped.
- [ ] `assert_cmd`/`trycmd` coverage for the happy path and usage errors.
