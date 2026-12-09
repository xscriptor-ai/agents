# embedded-hal Drivers, defmt/probe-rs, Budgets, and CI

Scope: `embedded-hal` 1.0 trait design, portable drivers, `defmt` logging, probe-rs/RTT flashing and debugging, panic handling, flash/RAM budgets, DMA, host testing, and embedded CI.

## embedded-hal 1.0 traits

| Trait | Purpose |
|---|---|
| `digital::OutputPin`, `InputPin` | GPIO |
| `i2c::I2c` / `i2c::I2cDevice` | I2C bus / device |
| `spi::SpiBus` / `spi::SpiDevice` | SPI bus / chip-select device |
| `serial::Write`/`Read` | UART (see `embedded-io`) |
| `delay::DelayNs` | delays (nanoseconds) |
| `pwm::SetDutyCycle` | PWM |
| `adc::OneShot` | ADC reads |
| `embedded-hal-async` variants | async versions of the above |
| `embedded-io` / `embedded-io-async` | byte streams (`Read`/`Write`) |

- Write drivers against the **bus/device traits**, not concrete peripherals.
- Use `SpiDevice` with an `OutputPin` CS and `DelayNs`; `SpiBus` requires manual CS.
- `DelayNs` explicitly replaces the old millisecond delay; use `embedded_hal::delay::DelayNs`.

```rust
use embedded_hal::{i2c::I2c, delay::DelayNs};

pub struct Sensor<I2C> { i2c: I2C, addr: u8 }
impl<I2C: I2c> Sensor<I2C> {
    pub fn new(i2c: I2C, addr: u8) -> Self { Self { i2c, addr } }
    pub fn read(&mut self, buf: &mut [u8]) -> Result<(), I2C::Error> {
        self.i2c.write_read(self.addr, &[0x00], buf)
    }
}
```

- Errors are associated types; keep them generic or map to a driver error.
- Provide `try_*` constructors that probe the device and validate WHO_AM_I.
- Document timing requirements (bus speed, delays, setup/hold).

## defmt

```rust
defmt::info!("temp={=u16} raw={=u32}", temp, raw);
defmt::warn!("i2c error: {=?}", err);
```

- `defmt` compresses log strings at build time; the host decodes them. Use `{=type}` for hints.
- Logs go over RTT (or a chosen transport); keep the format small.
- `defmt` requires `defmt-rtt` linked via `use defmt_rtt as _;` and a matching decoder in probe-rs.
- Avoid logging inside tight loops or from high-rate interrupts; you will overflow RTT.
- `defmt` is not `core::fmt`; format strings differ (`{=u8}`, `{=str}`, `{=[u8]:x}`).

## probe-rs

```bash
# flash and run, with RTT logs
probe-rs run --chip STM32F407VGTx target/thumbv7em-none-eabihf/release/firmware

# list probes/chips
probe-rs list
probe-rs chip list | grep -i stm32f4

# attach/debug
probe-rs attach --chip nRF52840_xxAA
```

- Pin the chip name exactly; a wrong chip can flash incorrectly.
- `runner = "probe-rs run --chip ..."` in `.cargo/config.toml` makes `cargo run` flash.
- RTT (`defmt-rtt`) needs no UART and is fast; for boards without SWD/RTT use UART logs.
- `panic-probe` prints the panic message/location over RTT; ensure it's linked.
- `probe-run` is the legacy tool name; use `probe-rs run` on 2026 toolchains.

## Panic handling

- `panic-probe` (defmt) or `panic-halt` (halt) / custom `#[panic_handler]`.
- `#[panic_handler]` must not allocate or block; write the message and halt/reset.
- Enable a watchdog so a panic resets the device in production (or deliberately halt for debugging).
- Store panic info (reset cause, fault registers) in a retained RAM region if post-mortem debugging matters.

## Flash/RAM budgets

```bash
cargo build --release
cargo size --release -- -A     # section sizes
cargo bloat --release --crates # biggest contributors
```

- Set a size gate in CI: fail if `.text`/`.rodata`/`.bss` exceed the budget.
- Avoid `format!`/`String` (pulls in `core::fmt`, `alloc`); prefer `defmt` and fixed buffers.
- `opt-level = "z"`, `lto = true`, `panic = "abort"`, `codegen-units = 1` for size.
- Monitor stack usage (`cargo-call-stack` or manual analysis); large arrays on the stack overflow.
- Heapless data structures (`heapless::Vec`, `String`) for bounded collections.

## DMA and coherency

- DMA buffers must outlive the transfer (typically `'static` or held across `.await`).
- On Cortex-M7 with D-cache: flush before TX, invalidate after RX; use non-cacheable regions where supported.
- Alignment matters for some peripherals; check the reference manual.
- Do not touch a buffer while DMA is active; use ownership/borrowing to enforce it.

## Host testing

- Put drivers in a `no_std` crate that also compiles for the host; test with mock `I2c`/`Spi` implementations.
- Use `embedded-hal-mock` to script bus responses and assert transactions.
- Property/unit tests for packing, checksums, register math, and state machines.
- Hardware-in-the-loop (HIL) tests on a self-hosted runner for the final integration.

```rust
use embedded_hal_mock::eh1::i2c::{Mock as I2cMock, Transaction};
let expectations = [Transaction::write_read(0x48, vec![0x00], vec![0x12, 0x34])];
let mut i2c = I2cMock::new(&expectations);
let mut sensor = Sensor::new(i2c.clone(), 0x48);
sensor.read(&mut [0u8; 2]).unwrap();
i2c.done();
```

## CI

```yaml
# conceptual
- rustup target add thumbv7em-none-eabihf
- cargo build --release --target thumbv7em-none-eabihf
- cargo clippy --target thumbv7em-none-eabihf -- -D warnings
- cargo test -p drivers           # host tests
- cargo size --release -- -A      # gate on size
```

- Build the real target (not just host) in CI; `no_std` errors surface there.
- Clippy with the target triple avoids `std`-only false positives.
- Run driver unit tests on the host; flash/HIL on hardware runners or self-hosted.
- Cache `~/.cargo` and `target/` carefully; embedded builds are slow.
- Pin the toolchain; nightly-only features (if any) must be isolated and documented.

## Anti-Patterns

- Drivers tied to concrete HAL types instead of `embedded-hal` traits.
- Using the old `blocking::delay::DelayMs` API (use `DelayNs`).
- Logging from high-rate interrupts, overflowing RTT.
- No panic handler or unwatched device in the field.
- Unbounded heap use / `format!` inflating flash.
- Ignoring DMA cache coherency on M7.
- Flashing with the wrong chip name.
- Only building for the host in CI.

## Checklist

- [ ] Drivers generic over `embedded-hal` 1.0 traits; error types mapped.
- [ ] `defmt` + `defmt-rtt` + `panic-probe` linked; RTT verified.
- [ ] probe-rs runner and exact chip pinned.
- [ ] Watchdog and reset-cause handling in production.
- [ ] Flash/RAM/stack budgets measured and gated in CI.
- [ ] `opt-level`/`lto`/`panic`/`codegen-units` tuned for the target.
- [ ] DMA buffer lifetime and cache coherency handled.
- [ ] Driver unit tests on host with `embedded-hal-mock`.
- [ ] CI builds the embedded target and runs host tests.
- [ ] Toolchain and chip features pinned.
