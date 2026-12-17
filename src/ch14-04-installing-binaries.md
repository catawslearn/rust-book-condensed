<!-- Old headings. Do not remove or links may break. -->

<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

## Installing Binaries with `cargo install`

`cargo install` builds and installs binary crates locally. It is a convenient
way for Rust developers to install tools shared on
[crates.io](https://crates.io/)<!-- ignore -->, not a replacement for system
packages.

- Only packages with a _binary target_ can be installed: a runnable program
  built from _src/main.rs_ or another file specified as a binary. A library
  target isn’t runnable on its own and is meant to be included in other
  programs. A crate’s README usually says whether it is a library, has a binary
  target, or both.
- Binaries go into the installation root’s _bin_ folder, which is
  *$HOME/.cargo/bin* for a default _rustup.rs_ install. That directory must be
  in `$PATH`.
- It builds from source using the `release` profile.

For example, `ripgrep`, the Rust `grep` mentioned in Chapter 12:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (213.6 KB) in 0.40s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep v0.3.2
    Finished `release` profile [optimized + debuginfo] target(s) in 6.73s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

The second-to-last line gives the installed binary’s location and name, here
`rg`. With that directory in `$PATH`, run `rg --help` and start using it.
