# Release Highlights: Rust 1.86 → 1.100

Scope: a per-release digest of language, library, Cargo, platform, and tooling changes from April 2025 to December 2026. Use this to audit a codebase or skill pack written against a 1.85-era baseline. Everything here is stable unless explicitly marked nightly/unstable. Source: upstream `RELEASES.md`, `blog.rust-lang.org`, and the Cargo book, verified 2026-12-07.

## Quick Version Map

| Version | Date | Headline |
|---|---|---|
| 1.86.0 | 2025-04-03 | trait upcasting, safe `#[target_feature]`, `get_disjoint_mut` |
| 1.87.0 | 2025-05-15 | `asm_goto`, precise capturing in traits, `Vec::extract_if` |
| 1.88.0 | 2025-06-26 | let chains (2024), naked functions, `cfg(true/false)` |
| 1.89.0 | 2025-08-07 | `repr128`, file locks, `Result::flatten`, generic arg inference |
| 1.90.0 | 2025-09-18 | rust-lld default on x86_64 Linux, multi-package publish |
| 1.91.0 | 2025-10-30 | `strict_*` arithmetic, build-dir, temp-scope fixes |
| 1.92.0 | 2025-12-11 | `RwLockWriteGuard::downgrade`, zeroed pointers |
| 1.93.0 | 2026-01-22 | `Vec/String::into_raw_parts`, `as_array`, `fmt::from_fn` |
| 1.94.0 | 2026-03-05 | `array_windows`, `LazyLock::get`, Cargo config include |
| 1.95.0 | 2026-04-16 | `if let` guards, `cfg_select!`, `Atomic*::update`, `Vec::push_mut` |
| 1.96.0 | 2026-05-28 | std `assert_matches!`, `core::range`, Cargo CVEs |
| 1.97.0 | 2026-07-09 | `build.warnings`, v0 mangling default, `lockfile-path` |
| 1.98.0 | 2026-08-20 | `substr_range`, `Path::is_empty`, stricter `repr(transparent)` |
| 1.99.0 | 2026-10-01 | C-variadic definitions, `Vec::into_parts`, `from_utf8_lossy_owned` |
| 1.100.0 | 2026-11-12 | **never type**, **Allocator API**, `DropGuard`, Cargo lints/cooldowns |
| 1.100.1 | 2026-11-27 | iterator-inference regression fix |

## 1.86.0 (2025-04-03)

- Language: trait objects can upcast to supertraits (`dyn Sub -> dyn Super`); safe functions may carry `#[target_feature]`; `missing_abi` warns by default; double-negation lint.
- Libraries: `slice::get_disjoint_mut`, `get_disjoint_unchecked_mut`; `{float}::next_up/next_down`; `NonNull::count_ones`; `Vec::pop_if`; `Once::wait`; `FromBytesWithNulError` became an enum.
- Compiler: `-O` now means `opt-level=3` (matching Cargo's default).
- Platform: new Tier-3 targets (QNX, Win7, amdgcn, Cygwin, m68k, NuttX); i686 Hurd baseline raised.
- Cargo/rustdoc: libtest `--logfile` deprecated; Windows removes read-only files with `remove_file`.

## 1.87.0 (2025-05-15)

- Language: `asm_goto`; precise capturing (`use<...>`) on RPIT in traits; open beginning ranges after unary operators.
- Libraries: anonymous pipe API (`std::io::pipe`); `Vec::extract_if`; `String::extend_from_within`; `OsStr::display`; `offset_from_unsigned`; `cast_signed`/`cast_unsigned`; unbounded shifts; `midpoint`; `str::from_utf8*`; `Vec::with_capacity` guarantees the requested allocation.
- Key safety change: most `std::arch` intrinsics that do not take pointers are now safe to call when the target features are enabled; expect new `unused_unsafe` warnings.
- Cargo: ANSI OSC 9;4 terminal progress; OpenSSL 3; `cargo package --exclude-lockfile`.
- Platform: `i586-pc-windows-msvc` removed; i686 targets require SSE2.
- LLVM 20.

## 1.88.0 (2025-06-26)

- Language: let chains in edition 2024; naked functions; `cfg(true)`/`cfg(false)`; `dangerous_implicit_autorefs` warns; `invalid_null_arguments` lint; `#[bench]` is a hard error.
- Libraries: `Cell::update`; `HashMap`/`HashSet::extract_if`; `hint::select_unpredictable`; `as_chunks` family; `ffi::c_str` module; proc-macro span line/column/file.
- Compiler: `-Cdwarf-version`.
- Cargo: automatic garbage collection for the registry cache; rustdoc `ignore-*` target attributes and `--test-runtool`.
- Platform: `i686-pc-windows-gnu` demoted to Tier 2.
- Tooling: libtest `--nocapture` deprecated in favor of `--no-capture`.

## 1.89.0 (2025-08-07)

- Language: `generic_arg_infer` (`_` in const-generic argument position); `mismatched_lifetime_syntaxes` lint; `dangerous_implicit_autorefs` becomes deny-by-default; `repr128`; AVX-512 target features; SHA-512/SM3/SM4 and LoongArch features.
- Libraries: `File::{lock, lock_shared, try_lock, try_lock_shared, unlock}`; `NonNull::from_ref/from_mut`; `OsString::leak`/`PathBuf::leak`; `Result::flatten`; Linux `quickack`; `NonZero<char>`.
- C ABI: `extern "C"` on `wasm32-unknown-unknown` now follows the standard wasm C ABI (rebuild C/C++ objects with matching flags).
- Cargo: `cargo fix`/`cargo clippy --fix` now use normal target selection; doctest cross-compilation support.
- Platform: `x86_64-apple-darwin` demotion process; `loongarch32-unknown-none` Tier 3.

## 1.90.0 (2025-09-18)

- Libraries: unsigned `checked/overflowing/saturating/wrapping_sub_signed`; `CStr`/`CString`/`Cow<CStr>` comparisons; `MSG_NOSIGNAL` for `UnixStream`; `proc_macro::Ident::new` supports `$crate`; `Thread::into_raw` alignment guarantee.
- Compiler/platform: **rust-lld is the default linker on `x86_64-unknown-linux-gnu`**; several Tier-3 musl targets link dynamically; `x86_64-apple-darwin` becomes Tier 2 with host tools.
- Cargo: multi-package publishing; `gix` for `cargo package`; `http.proxy-cainfo`.
- Behavior: `home_dir` uses the fallback when `HOME` is empty; unsupported `extern` ABIs rejected consistently.

## 1.91.0 (2025-10-30)

- Language: C-style variadic declarations for `sysv64`, `win64`, `efiapi`, `aapcs`; `dangling_pointers_from_locals` and `integer_to_ptr_transmutes` lints; `semicolon_in_expressions_from_macros` becomes deny-by-default.
- Libraries: `strict_add/sub/mul/div/rem/neg/shl/shr/pow`; `Path::file_prefix`; `AtomicPtr` fetch arithmetic/bitwise ops; `Duration::from_mins/from_hours`; `BTreeMap`/`BTreeSet::extract_if`; `str::ceil_char_boundary`/`floor_char_boundary`; `Pin<Box<T>>: Default`; carrying arithmetic.
- Panic messages now include the thread ID.
- Safety: `pin!`, `format_args!`, `write!`, `writeln!` temporaries in `if let` scrutinees now obey edition-2024 scope rules (applies to all editions).
- Cargo: `build.build-dir` stable; `--target host-tuple`; `cargo publish` no longer keeps `.crate` tarballs as final artifacts when `build-dir` is set.
- Platform: `aarch64-pc-windows-msvc` Tier 1; `aarch64-pc-windows-gnullvm` Tier 2.
- LLVM 21.

## 1.92.0 (2025-12-11)

- Language: `MaybeUninit` representation documented; `&raw` on union fields allowed in safe code; never-type lints deny-by-default; associated-type bounds can be repeated (except trait objects).
- Libraries: `NonZero::div_ceil`; `RwLockWriteGuard::downgrade`; `Box/Rc/Arc::new_zeroed` and slice variants; `BTreeMap::Entry::insert_entry`; `Location::file_as_c_str`; `Extend` for proc-macro token streams; `Result<(), Uninhabited>` no longer triggers `unused_must_use`.
- Cargo: "Optimizing Build Performance" chapter.
- Compatibility: backtraces with `panic=abort` on Linux now have unwind tables; `Pin` deref-mut prevention; temporary lifetime shortening future-incompat lint.
- LLVM 20 minimum.

## 1.93.0 (2026-01-22)

- Language: s390x vector features; C-style variadics for the `system` ABI; `asm_cfg`; `const_item_interior_mutations` and `function_casts_as_integer` lints.
- Libraries: `<[MaybeUninit<T>]>::assume_init_ref/mut/drop`; `String::into_raw_parts`; `Vec::into_raw_parts`; `[T]::as_array`; `VecDeque::pop_front_if`/`pop_back_if`; `Duration::from_nanos_u128`; `char::MAX_LEN_UTF8/UTF16`; `std::fmt::from_fn`.
- Compiler: `-Cjump-tables=bool`.
- Cargo: `CARGO_CFG_DEBUG_ASSERTIONS` from profile; `cargo tree` long formats; `cargo clean --workspace`.
- Platform: `riscv64a23-unknown-linux-gnu` Tier 2; musl 1.2.5; Emscripten wasm exception ABI.
- Compatibility: `#[test]` on invalid items is now an error; `offset_of!` type checking.

## 1.94.0 (2026-03-05)

- Language: impl items inherit `dead_code` from traits; RISC-V target features; `unused_visibilities` lint; Unicode 17.
- Libraries: `array_windows`; `slice::element_offset`; `LazyCell`/`LazyLock::{get,get_mut,force_mut}`; `TryFrom<char> for usize`; `Peekable::next_if_map`; AVX-512FP16 and NEON FP16 intrinsics; `EULER_GAMMA`/`GOLDEN_RATIO`.
- Cargo: config `include`; `pubtime` in the registry index; TOML 1.1; `CARGO_BIN_EXE_<crate>` at runtime.
- Compatibility: closure capture corrections around patterns; std macros imported via prelude (may introduce ambiguity with user `matches!`); deprecation lints deny-by-default; relative paths in diagnostics.
- Tooling: `annotate-snippets` error rendering.

## 1.95.0 (2026-04-16)

- Language: **`if let` guards on match arms**; path-segment keyword imports; PowerPC inline asm; const-eval padding consistency; `--remap-path-scope`.
- Libraries: `MaybeUninit<[T; N]>` conversions/views; `Cell<[T; N]>` array views; `bool: TryFrom<integer>`; `Atomic*::{update,try_update}`; **`cfg_select!`**; `core::range`; **`core::hint::cold_path`**; pointer `as_ref_unchecked`/`as_mut_unchecked`; `Vec::push_mut`/`insert_mut`; `VecDeque`/`LinkedList` mutable pushes; `Layout::dangling_ptr/repeat/extend_packed`; aarch64 `__jcvt`.
- Cargo/rustdoc: search ranking, hide-deprecated setting; JSON target specs destabilized (need `-Z unstable-options`).
- Compatibility: `Eq::assert_receiver_is_total_eq` deprecated; `ambiguous_glob_imported_traits` future-incompat; `mut ref` patterns gated.
- LLVM 22.

## 1.96.0 (2026-05-28)

- Language: `expr` metavariables in `cfg`; never types coerce in tuple expressions; `ManuallyDrop` const patterns fixed.
- Libraries: **`assert_matches!`/`debug_assert_matches!`**; `From<T>` for `AssertUnwindSafe`/`LazyCell`/`LazyLock`; `core::range` complete; iterate ranges of `NonZero` integers.
- Cargo: a dependency can specify both git and an alternate registry; `target.'cfg(..)'.rustdocflags`; CVE-2026-5222/5223 fixes.
- Compatibility: layout fixes for `repr(Int)` edge cases; `Pin` unsize coercion restriction; wasm no longer passes `--allow-undefined`; `reexport_test_harness_main` gated; private RPITIT types error.
- LLVM 21 minimum.

## 1.97.0 (2026-07-09)

- Language: `Result<T, Uninhabited>` must-use equivalence; `dead_code_pub_in_binary` lint; RISC-V target features; `cfg(target_has_atomic_primitive_alignment)`; trailing `self` imports.
- Libraries: integer `bit_width`/`highest_one`/`lowest_one`/`isolate_*`; `Default for RepeatN`; `Copy for FromBytesUntilNulError`.
- Cargo: **`[build] warnings`** (replaces `-Dwarnings` for local lints); `[resolver] lockfile-path`; `cargo clean` target-dir validation; `-m` for `--manifest-path`; crates-io no longer depends on curl.
- Rustdoc: `--emit`, `--remap-path-prefix`.
- Tooling: **v0 symbol mangling is now the default** — update debuggers/profilers if demangling breaks.
- Compatibility: `pin!` no longer deref-coerces (soundness fix); `std::char` constants deprecated; linker output warnings by default; enum layout encoding changed (no guarantee); Windows shutdown maps to `BrokenPipe`.

## 1.98.0 (2026-08-20)

- Language: `Cell<&mut T>` lifetime shortening during unsize coercion; `invalid_runtime_symbol_definitions` (deny) and `suspicious_runtime_symbol_definitions` (warn); `c_void_returns` lint.
- Libraries: `str::substr_range`; `[T]::subslice_range`; `fmt::NumBuffer`; float `algebraic_add/sub/mul/div/rem`; `String::from_utf16le/be` (+lossy); `strip_circumfix`; `Atomic<T>::from_mut`/`get_mut_slice`/`from_mut_slice`; `std::range::legacy`; `bool::ok_or`/`ok_or_else`; `Option/Result::map_or_default`; `Box::as_ptr/as_mut_ptr`; `Path::is_empty`; `PathBuf::into_string`; NEON dot-product intrinsics.
- Compatibility: **stricter `repr(transparent)`** (repr(C)/private/non_exhaustive fields not trivial); `derive(PartialOrd)` fast path when `Ord` is derived; lifetime-bound resolution changes; ambiguous glob imports; `repr(transparent)`/`transmute` size checks.
- Platform: `thumbv7a-none-eabi/eabihf`, `thumbv7r`, `thumbv8r-none-eabihf` Tier 2.
- Tooling: rustfmt discovers modules in `cfg_select!`.

## 1.99.0 (2026-10-01)

- Language: **C-variadic function definitions**; naked C-variadic functions; `#[my_macro] mod foo;`; `raw_borrows_via_references` lint; 128-bit integers in vector registers with x86 `asm!`; guaranteed `UnsafeCell` contents access.
- Libraries: `IntoIterator` for `Box<[T; N]>`; `VecDeque::retain_back`; `VaList`; `Box::into_non_null`/`from_non_null`; **`Vec::into_parts`/`from_parts`**; `size_of_val_raw`/`align_of_val_raw`; `Layout::for_value_raw`; `String::from_utf8_lossy_owned`; `fs::set_times`/`set_times_nofollow`; `LocalKey<Cell<T>>::update`.
- Cargo: new built-in `debug` profile (same as `dev` for now); edition-2024 members can override inherited `default-features`; incremental compilation disabled by default when `CI` is set.
- Rustdoc: smarter trait-impl filtering (20-40% faster); `unused_footnote_definition` lint.
- Compatibility: legacy integral modules (`std::i32::MAX`) fully deprecated; `no_mangle_generic_items` hard error; `Pin::new_unchecked` invariants changed slightly; `RangeInclusive` exhausted behavior changed.
- Platform: `riscv64-unknown-linux-musl` Tier 2 with host tools.
- LLVM 23.

## 1.100.0 (2026-11-12) — the big one

- Language:
  - **Never type `!` is stable**; `Infallible` becomes an alias of `!`; the never-type fallback changes from `()` to `!` on editions 2015/2018/2021 (2024 already used it).
  - `extern "custom"` for target-specific calling conventions.
  - `repr(align)` fields in `repr(packed)` become a deny-by-default lint.
  - Volatile accesses to non-AM memory may trap.
- Libraries:
  - **Custom allocators**: `Allocator`, `Global`, `System`, `Box::new_in`/`from_raw_in`/`into_raw_with_allocator`, `Vec::new_in`/`with_capacity_in`/`from_parts_in`, allocator-aware `Box`/`Vec`/`Rc`/`Arc` impls.
  - `core::mem::DropGuard` (closure on every exit path) and `conjure_zst`.
  - `Box::take`, `Box::map`, `Rc::map`, `Arc::map`.
  - `UnsafeCell::replace`, `as_ref_unchecked`, `as_mut_unchecked`.
  - `str`/`[T]`/`Path::trim_prefix` and `trim_suffix`; `Vec::from_fn`; `bool::toggle`; `Once: Default`; `PartialEq<Cow<[U]>>` for vectors/slices.
- Cargo:
  - **Cargo lints** in `[lints.cargo]`, including `unused_dependencies` (warn by default), `unused_workspace_dependencies`, `missing_lints_inheritance`.
  - **Min-publish-age dependency cooldowns**: `[registry] global-min-publish-age = "3 days"`; `incompatible-publish-age` resolver policy.
  - `cargo install` now uses the lockfile inside the `.crate` tarball by default; `--locked` is effectively a no-op. `cargo install sqlx-cli@0.9.1` is the reproducible form.
  - New build-dir layout with the build-configuration hash in the parent directory; tools must use JSON messages, not the directory layout.
  - `cargo publish`/package artifacts behavior clarified.
- Rustdoc: `invalid_markdown_table` lint.
- Compatibility:
  - Closures capture more precisely around `if let`.
  - Dyn-compatibility is checked in more places.
  - `box` patterns are no longer syntactically allowed.
  - `Infallible` alias changes nominal-type assumptions.
  - Some `Box` impls generalized to arbitrary allocators, causing inference errors.
  - Unicode 18.
- Platform: `i686-pc-windows-gnu` Tier 2 without host tools; `wasm32-wasip3` Tier 2; `powerpc64-sony-ps3` Tier 3.
- Compiler: `-Cprofile-sample-use` stable (AutoFDO); next trait solver enabled by default in orphanck.

## 1.100.1 (2026-11-27)

- Fixes a regression where some types were not inferred as implementing `Iterator` after the unstable const `Iterator` change. No API changes.

## Migration Implications (1.85 -> 1.100)

1. **Never type**: Expect rare inference changes from the `!` fallback; update old dependencies that trigger never-type lints. Use `Result<T, !>` for infallible errors and stop inventing dummy error variants. Re-check code that assumed `Infallible` was a distinct type.
2. **Edition 2024**: Verify `unsafe extern` blocks, `#[unsafe(...)]` attributes, `&raw` on `static mut`, RPIT capture (`use<...>`), and temporary-scope changes. `cargo fix --edition` handles mechanical parts.
3. **Closure capture**: 1.94 and 1.100 tightened capture precision around patterns and `if let`; code may need explicit `move` or local bindings.
4. **Mangling/linker**: v0 mangling (1.97) and rust-lld default (1.90) can break old profilers, debuggers, and scripts that parse linker output; test your tooling.
5. **Cargo**: `--locked` on `cargo install` is no longer meaningful; use pinned versions. New build-dir layout breaks scripts that scrape `target/`. Cargo lints can fail CI on unused deps; cooldowns change resolution timing.
6. **Traits**: `Eq::assert_receiver_is_total_eq` deprecation (1.95), stricter dyn compatibility (1.100), trait upcasting (1.86), and stricter `repr(transparent)` (1.98) are the main source-level risks.
7. **Safety/tooling**: `dangerous_implicit_autorefs` deny (1.89), `semicolon_in_expressions_from_macros` deny (1.91), and the wasm C ABI change (1.89) require code/build updates.
8. **Adopt now**: let chains, `if let` guards, `assert_matches!`, `cfg_select!`, `get_disjoint_mut`, `Vec::extract_if`, `Atomic*::update`, `File::lock`, `Result::flatten`, `LazyLock::{get,force_mut}`, `DropGuard`, and allocator-aware `Vec`/`Box` where measured.

## Checklist

- [ ] Toolchain pinned at a version that supports every feature the code uses.
- [ ] Never-type fallback and `Infallible` alias implications reviewed.
- [ ] Edition 2024 migration completed (`unsafe extern`, unsafe attributes, RPIT capture, temporary scopes).
- [ ] Cargo flags/scripts updated for v0 mangling, rust-lld, build-dir layout, and `cargo install` lockfile behavior.
- [ ] Cargo lints and dependency cooldowns configured.
- [ ] Trait/dyn-compatibility and `repr(transparent)` changes audited.
- [ ] Old dependencies re-checked against never-type and closure-capture changes.
- [ ] New std APIs used where they replace hand-rolled code (and removed dependencies updated).
