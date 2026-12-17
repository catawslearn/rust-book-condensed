## Appendix D: Useful Development Tools

Tools from the Rust project for automatic formatting, quickly applying warning
fixes, linting, and IDE integration.

### Automatic Formatting with `rustfmt`

`rustfmt` reformats code to the community style, like clang-format or ktlint.
Many collaborative projects use it to end arguments about style: everyone
formats with the tool. It is included by default, so you have `rustfmt` and
`cargo-fmt`. They relate like `rustc` and `cargo`: `rustfmt` gives
finer-grained control, and `cargo-fmt` understands Cargo project conventions.
To format a Cargo project:

```console
$ cargo fmt
```

This reformats all the Rust code in the current crate. It should change only the
style, not the semantics. See [its documentation][rustfmt].

### Fix Your Code with `rustfix`

`rustfix`, included with Rust, automatically fixes compiler warnings that have a
clear fix that is probably what you want. For example:

<span class="filename">Filename: src/main.rs</span>

```rust
fn main() {
    let mut x = 42;
    println!("{x}");
}
```

`x` is declared `mut` but never mutated:

```console
$ cargo build
   Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: variable does not need to be mutable
 --> src/main.rs:2:9
  |
2 |     let mut x = 0;
  |         ----^
  |         |
  |         help: remove this `mut`
  |
  = note: `#[warn(unused_mut)]` on by default
```

`cargo fix` applies the suggestion to remove `mut`:

```console
$ cargo fix
    Checking myprogram v0.1.0 (file:///projects/myprogram)
      Fixing src/main.rs (1 fix)
    Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

_src/main.rs_ now reads:

<span class="filename">Filename: src/main.rs</span>

```rust
fn main() {
    let x = 42;
    println!("{x}");
}
```

`x` is immutable and the warning is gone. `cargo fix` also migrates code
between Rust editions ([Appendix E][editions]<!-- ignore -->).

### More Lints with Clippy

Clippy, included with standard Rust installations, is a collection of lints that
catch common mistakes and improve your code (comparable to clang-tidy). On any
Cargo project:

```console
$ cargo clippy
```

For example, a program using an approximation of a mathematical constant such
as pi:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

```text
error: approximate value of `f{32, 64}::consts::PI` found
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |             ^^^^^^
  |
  = note: `#[deny(clippy::approx_constant)]` on by default
  = help: consider using the constant directly
  = help: for further information visit https://rust-lang.github.io/rust-clippy/master/index.html#approx_constant
```

Rust already defines a more precise `PI` constant, and the program is more
correct using it. This version produces no Clippy errors or warnings:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

See [its documentation][clippy].

### IDE Integration Using `rust-analyzer`

The community recommends [`rust-analyzer`][rust-analyzer]<!-- ignore --> for
IDE integration. It is a set of compiler-centric utilities that speak the
[Language Server Protocol][lsp]<!-- ignore -->, a specification for IDEs and
programming languages to communicate (like clangd for C++). Various clients use
it, such as [the Rust analyzer plug-in for Visual Studio Code][vscode]. Follow
the installation instructions on the `rust-analyzer` [home
page][rust-analyzer]<!-- ignore -->, then install language server support in
your IDE to get autocompletion, jump to definition, inline errors, and more.

[rustfmt]: https://github.com/rust-lang/rustfmt
[editions]: appendix-05-editions.md
[clippy]: https://github.com/rust-lang/rust-clippy
[rust-analyzer]: https://rust-analyzer.github.io
[lsp]: http://langserver.org/
[vscode]: https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer
