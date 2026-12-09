# Embassy, no_std, Interrupts, and RTIC

Scope: `no_std` project setup, the embassy executor/time/HAL, spawn and tasks, timers, interrupt priorities, critical sections, async drivers, RTIC comparison, and low-power design.

## no_std setup

```toml
# Cargo.toml
[dependencies]
embassy-executor = { version = "0.10", features = ["arch-cortex-m", "executor-thread"] }
embassy-time = { version = "0.5", features = ["tick-hz-32_768"] }
embassy-stm32 = { version = "0.6", features = ["stm32f407vg", "time-driver-any", "exti", "memory-x"] }
defmt = "1.2"
defmt-rtt = "1.3"
panic-probe = { version = "1", features = ["print-defmt"] }

[profile.dev]
debug = 2
[profile.release]
debug = 2
lto = true
opt-level = "s"
```

```toml
# rust-toolchain.toml
[toolchain]
channel = "stable"
targets = ["thumbv7em-none-eabihf"]
components = ["rust-src", "llvm-tools"]
```

```toml
# .cargo/config.toml
[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F407VGTx"
[build]
target = "thumbv7em-none-eabihf"
```

```rust
#![no_std]
#![no_main]
use defmt_rtt as _;
use panic_probe as _;
use embassy_executor::Spawner;
use embassy_time::{Duration, Timer};

#[embassy_executor::main]
async fn main(_spawner: Spawner) {
    let _p = embassy_stm32::init(Default::default());
    loop {
        defmt::info!("tick");
        Timer::after(Duration::from_secs(1)).await;
    }
}
```

- `panic_probe` and `defmt_rtt` must be linked (`use ... as _;`) so the handlers are included.
- `memory.x` (linker memory map) is required for most families; embassy HALs often provide `memory-x`.
- Release: `lto = true`, `opt-level = "s"` or `"z"`, `panic = "abort"` for size.

## Embassy model

- **Executor**: runs tasks cooperatively; `#[embassy_executor::main]` sets it up.
- **Tasks**: `#[embassy_executor::task]` functions become spawnable; tasks are `'static` and own their state.
- **Time**: `embassy_time::Timer::after`, `Ticker`; the time driver is chip-specific (`time-driver-any` picks one).
- **Spawn**: `spawner.spawn(task(args)?)`; `SpawnError` if the task pool is exhausted. Size pools via `#[embassy_executor::task(pool_size = N)]`.
- **Async drivers**: HAL peripherals implement async traits (UART, I2C, SPI, ADC, EXTI); `.await` suspends until the interrupt fires.
- **No blocking**: `Timer::after(...).await` yields; a busy loop starves other tasks.
- **Static allocation**: tasks get their state from statics; avoid heap in the executor.

```rust
#[embassy_executor::task]
async fn blinker(mut led: embassy_stm32::gpio::Output<'static>) {
    loop {
        led.toggle();
        embassy_time::Timer::after_millis(500).await;
    }
}

#[embassy_executor::main]
async fn main(spawner: Spawner) {
    let p = embassy_stm32::init(Default::default());
    let led = embassy_stm32::gpio::Output::new(p.PE5, embassy_stm32::gpio::Level::Low,
        embassy_stm32::gpio::Speed::Low);
    spawner.spawn(blinker(led)).unwrap();
}
```

## Interrupts and priorities

- `#[embassy_executor::task]` tasks run on the executor's priority; hardware interrupts can preempt them.
- Use `#[interrupt]` (embassy/HAL) or bind EXTI for external events; keep handlers minimal and signal tasks.
- Shared state across interrupt and task contexts: `critical_section::Mutex<RefCell<T>>` or atomics.
- `critical_section` must be implemented: `cortex-m` provides it (disable interrupts); for multi-core, use a hardware spinlock impl.
- Document priority assumptions; a higher-priority interrupt can preempt a lower one, and locks must not deadlock across them.
- Avoid long critical sections; copy data out and process at task level.

```rust
use core::cell::RefCell;
use critical_section::Mutex;
use portable_atomic::AtomicU32;

static COUNTER: AtomicU32 = AtomicU32::new(0);
static STATE: Mutex<RefCell<Option<State>>> = Mutex::new(RefCell::new(None));
```

- `embassy_sync` provides async-aware primitives: `Signal`, `Channel`, `Mutex`, `Watch`, `Notification`.
- Prefer `Channel`/`Signal` over sharing `RefCell` where possible.

## Async drivers

- Write generic drivers over `embedded-hal-async` traits (`I2c`, `Spi`, `Uart`, `Digital`); use `embedded-hal` 1.0 blocking traits for simple cases.
- Timeouts: wrap with `embassy_time::with_timeout`.
- Error handling: HAL errors are typed; map to your driver error enum; retry transient bus errors with a bound.
- DMA: async HALs often use DMA under the hood; ensure buffers live long enough and are cache-coherent (or invalidate/flush on Cortex-M7).

## RTIC 2 (alternative)

- Compile-time task priorities and resource sharing; no async executor.
- `#[rtic::app(device = ..., peripherals = true)]` defines shared resources; access is checked at compile time.
- Good for hard real-time and minimal footprint; less ergonomic for lots of concurrent IO.
- `cortex-m-rtic` 1.1.x is the RTIC 2 binding for Cortex-M.

| Aspect | Embassy | RTIC 2 |
|---|---|---|
| Model | async/await, cooperative | interrupt priorities, preemptive |
| Sharing | `embassy_sync`, critical sections | compile-checked resources |
| Real-time | good with care | strong, priority-based |
| Footprint | moderate | small |
| Ecosystem | large (HALs, net, USB) | focused |

Choose one; mixing executors leads to priority inversion and confusing bugs.

## Low power

- Embassy time + WFI: the executor sleeps between tasks; do not busy-wait.
- Disable unused peripherals/clocks; configure GPIOs to low-power states.
- Use `embassy-time` low-power tick sources where supported; align wakeups to reduce energy.
- Watchdog: feed it from a task that proves liveness; a hung task should reset the device.
- Measure current in each mode; "sleep" that still polls burns battery.

## Anti-Patterns

- Blocking (busy loop, `spin`) inside an embassy task.
- `unwrap()` on `spawn` without sizing pools.
- Long critical sections or blocking in interrupt handlers.
- Mixing embassy and RTIC.
- Dynamic `alloc` in hot paths or unbounded queues.
- Ignoring DMA buffer lifetime/cache coherency.
- Forgetting `use defmt_rtt as _;`/`panic_probe as _;` (no logs/panic output).
- Shipping without a watchdog.

## Checklist

- [ ] Runtime chosen (embassy/RTIC/bare) and used exclusively.
- [ ] Target, chip feature, and runner pinned.
- [ ] `memory.x`/linker configured; `cargo size` checked.
- [ ] Panic handler and defmt RTT linked.
- [ ] Tasks are `'static`, pooled, and non-blocking.
- [ ] Shared state uses critical sections/atomics/`embassy_sync` with documented priorities.
- [ ] Async drivers use `embedded-hal-async` + timeouts.
- [ ] DMA buffer lifetimes and cache coherency handled.
- [ ] Low-power/wakeup and watchdog configured.
- [ ] Flash/RAM budgets enforced in CI.
