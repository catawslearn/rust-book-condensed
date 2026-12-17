## Packages and Crates

A _crate_ is the smallest unit the compiler considers at a time. Even a single
file passed to `rustc` is a crate (see [“Rust Program Basics”][basics]<!-- ignore
-->). A crate contains modules, which may be defined in other files compiled
with it. Unlike C++, the compilation unit is the **whole crate**, not each file.

- _Binary crates_ compile to an executable (a CLI tool, a server, …) and must
  have a `main` function.
- _Library crates_ have no `main` and produce no executable. They provide shared
  functionality, like `rand` in [Chapter 2][rand]<!-- ignore -->. In common
  usage, “crate” means a library crate, the same as “library”.

The _crate root_ is the source file the compiler starts from. It forms the
crate’s root module (see [“Control Scope and Privacy with Modules”][modules]<!--
ignore -->).

A _package_ is a bundle of one or more crates, described by a _Cargo.toml_ that
says how to build them. For example, the Cargo package contains the `cargo`
binary crate plus a library crate the binary depends on, which other projects
can also use. Rules:

- A package can have **any number of binary crates** but **at most one library
  crate**.
- It must contain **at least one crate**.

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

_Cargo.toml_ doesn’t mention _src/main.rs_. Cargo uses conventions and passes
the crate roots to `rustc`:

- _src/main.rs_ is the root of a binary crate with the package’s name.
- _src/lib.rs_ is the root of a library crate with the package’s name.
- Having both means two crates, a binary and a library, both named after the
  package.
- Each file in _src/bin/_ is a separate binary crate.

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
