---
name: senior-rust-embedded
description: 'Rust embedded pack (2026): embedded-hal 1.0, embassy-executor 0.10 /
  embassy-time 0.5 / embassy-stm32 0.6 / embassy-nrf 0.11 / embassy-rp 0.10, RTIC
  2.4, defmt 1.2, probe-rs 0.32, critical-section 1.2, portable-atomic 1.15, and esp-hal
  1.3. Covers no_std, async firmware, HAL traits, interrupts, memory/alloc, logging,
  flashing, and embedded CI. Use when writing or reviewing firmware, HAL drivers,
  or constrained-target Rust.'
---

# Rust Embedded

Reference pack for `no_std` firmware: HAL traits, async executors, interrupts, memory, logging, flashing, and CI. Depth lives in `references/`.

## Baseline (2026)

- **embedded-hal 1.0.0**: stable blocking/async traits for GPIO, I2C, SPI, UART, delay, PWM.
- **embassy-executor 0.10**, **embassy-time 0.5**, **embassy-stm32 0.6**, **embassy-nrf 0.11**, **embassy-rp 0.10**: async firmware with timers, networking, USB.
- **RTIC 2.4** (cortex-m-rtic 1.1.4) for interrupt-driven real-time apps with compile-time priority.
- **defmt 1.2** + `defmt-rtt` 1.3, `panic-probe` 1.0; **probe-rs 0.32** for flashing/RTT.
- `critical-section` 1.2, `portable-atomic` 1.15, `cortex-m-rt` 0.7, `embedded-alloc` 0.7; **esp-hal 1.3** for ESP32.
- Floors, not promises: verify the exact patch and the PAC/HAL pairing for your chip upstream.

## Non-Negotiable Core Rules

1. **Pick the runtime once:** embassy (async) or RTIC (interrupt priorities) or bare `cortex-m-rt`. Do not mix executors in one firmware. See `./references/01-embassy-async.md`.
2. **`no_std` discipline.** No `std`-only crates; gate `alloc` behind need; provide a `#[panic_handler]` and a global allocator only if using `alloc`.
3. **Async on bare metal is cooperative.** No blocking in tasks; long CPU work yields or moves to a lower-priority executor. Interrupt handlers stay short.
4. **Interrupt safety is explicit.** Shared state uses `critical_section::Mutex` or atomics; document priority assumptions. See `./references/01-embassy-async.md`.
5. **Budget flash and RAM.** Check the linker/`cargo size` output in CI; avoid `format!` and heap where possible; prefer `defmt` over `println`.
6. **HAL traits for portability.** Write drivers against `embedded-hal` 1.0, not concrete peripherals, so they run on any chip.
7. **Determinism over comfort.** Fixed-size buffers, bounded queues, no unbounded allocation, watchdog-friendly loops.
8. **Flashing over SWD with probe-rs**, never guess chips; pin the chip target and the runner.

## Decision Tables

### Framework

| Need | Use |
|---|---|
| Async, many concurrent tasks | embassy |
| Hard real-time priorities, minimal async | RTIC 2 |
| Simple bare-metal, full control | `cortex-m-rt` + PAC |
| ESP32 family | `esp-hal` + `esp-hal-embassy` |

### Chip support

| Family | Crates |
|---|---|
| STM32 | `embassy-stm32` (+ PAC/HAL) |
| nRF52/53 | `embassy-nrf` |
| RP2040 | `embassy-rp` |
| ESP32 | `esp-hal` 1.3 |
| Generic Cortex-M | `cortex-m` + `embedded-hal` |

### Logging

| Need | Use |
|---|---|
| Fast structured logs over RTT | `defmt` + `defmt-rtt` |
| Panic output | `panic-probe` (defmt) |
| UART text logs | `embedded-io` + a formatting writer |
| Production telemetry | protocol over UART/USB/radio |

### Memory

| Need | Use |
|---|---|
| No heap | static buffers, heapless |
| Small dynamic | `embedded-alloc` (careful) |
| Large buffers | `static` + `DMA`, `portable-atomic` |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-embassy-async.md` | no_std setup, embassy executor/time/HAL, tasks and spawn, timers, interrupts and priorities, critical sections, async drivers, RTIC comparison, power management | Writing async firmware, adding tasks/timers, handling interrupts, choosing embassy vs RTIC |
| `./references/02-hal-debugging.md` | embedded-hal 1.0 traits, driver design, defmt/probe-rs, RTT, panic handling, memory budgets, DMA, CI (build/flash/size), testing on host | Writing HAL drivers, setting up logging/debug, measuring flash/RAM, building embedded CI |

## Load Order

- Async firmware/interrupts/RTIC: `./references/01-embassy-async.md`.
- Drivers/debug/flashing/CI: `./references/02-hal-debugging.md`.
- Cross-cutting (memory, power): both.
- Load only what the task needs.

## Review Workflow

1. Choose chip, runtime, and target triple; pin them in `rust-toolchain.toml`.
2. Set `memory.x`, linker args, and runner.
3. Build the task/interrupt graph and shared-state model.
4. Write drivers against `embedded-hal` traits.
5. Add `defmt` logging and a panic handler.
6. Measure flash/RAM and check the watchdog.
7. Build in CI and flash with probe-rs on hardware.

## Port

- **Port id** — `skill://senior/rust-embedded` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes** 1. `skill({ name: "rust-embedded" })`; Claude Code reads `<skills-dir>/rust-embedded/SKILL.md`. 2. Orchestrator: read `SKILL.md` then needed refs. 3. Not installed: degrade gracefully.
- **Consumer contract** — `metadata.consumers` lists allowed agents; reference as `load skill senior-rust-embedded (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
