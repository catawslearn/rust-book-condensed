## Customizing Builds with Release Profiles

_Release profiles_ are predefined, customizable sets of compiler options, each
configured independently. They are similar to CMake build types (Debug and
Release), but declared in _Cargo.toml_. There are two main profiles:

- `dev`, used by `cargo build`, with defaults suited to development;
- `release`, used by `cargo build --release`, with defaults suited to release
  builds.

Their names appear in build output:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

Defaults apply when _Cargo.toml_ has no `[profile.*]` section. Adding one
overrides any subset of the defaults. The default `opt-level` values:

<span class="filename">Filename: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

`opt-level` ranges from 0 to 3, and more optimization means longer compiles.
During development you compile often, so `dev` defaults to `0`: faster builds,
slower code. A release is compiled once and run many times, so `release`
defaults to `3`, trading compile time for speed. To override a value:

<span class="filename">Filename: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

`cargo build` now uses the `dev` defaults plus `opt-level = 1`: more
optimization than the default, but less than a release build. For all options
and defaults, see [Cargo’s documentation](https://doc.rust-lang.org/cargo/reference/profiles.html).
