# Programming a Guessing Game

This project gives a quick tour of `let`, `match`, methods, associated
functions, and external crates. Later chapters cover each in depth. The program
picks a random integer from 1 to 100, reads guesses, answers “too low” or “too
high”, and exits on a correct guess.

## Setting Up a New Project

```console
$ cargo new guessing_game
$ cd guessing_game
```

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

`cargo run` compiles and runs in one step, which makes it handy for quick
iteration:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

All the code goes in _src/main.rs_.

## Processing a Guess

<Listing number="2-1" file-name="src/main.rs" caption="Code that gets a guess from the user and prints it">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Every program automatically has a set of standard-library items in scope,
called the _prelude_ ([list][prelude]). It works like Kotlin’s default imports.
Anything outside it must be brought into scope with `use`, here the `io` module
of the standard library `std`.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

### Storing Values with Variables

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

`let` creates a variable (binds a value to a name):

```rust,ignore
let apples = 5;
```

Variables are **immutable by default**, like Kotlin `val`. `mut` makes them
mutable, like `var` (see [“Variables and
Mutability”][variables-and-mutability]<!-- ignore -->):

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> Note: `//` starts a comment that runs to the end of the line. See [Chapter
> 3][comments]<!-- ignore -->.

[`String`][string]<!-- ignore --> is the standard library’s growable,
UTF-8-encoded string type. `String::new` is an _associated function_ of
`String`: a function implemented on the type itself, like a C++ static member
function or a Kotlin companion-object function. `new` is the conventional name
for a constructor-like function. So `guess` is a mutable binding to a new,
empty `String`.

### Receiving User Input

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Without `use std::io;` you could write `std::io::stdin()`. It returns a
[`std::io::Stdin`][iostdin]<!-- ignore -->, a handle to the terminal’s standard
input. [`read_line`][read_line]<!-- ignore --> **appends** the input line to
the string (it doesn’t overwrite it), so it needs a mutable string.

`&` makes a _reference_: access to the data without copying it. References are
**immutable by default** too, so you write `&mut guess`, not `&guess`. Unlike
C++, the reference is explicit at the call site. Chapter 4 covers references
fully.

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Handling Potential Failure with `Result`

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

This is the same as the single line below. Splitting long `.method()` chains
over several lines is the usual style:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

`read_line` also returns a [`Result`][result]<!-- ignore -->. `Result` is an
[_enumeration_][enums]<!-- ignore --> (_enum_): a type whose value is one of
several _variants_. Rust enums are tagged unions, closer to a Kotlin sealed
class than to a C++ `enum`; see [Chapter 6][enums]<!-- ignore -->. `Result`
encodes success or failure:

- `Ok(value)`: success, holding the result.
- `Err(error)`: failure, holding information about why it failed.

[`expect`][expect]<!-- ignore --> returns the value inside `Ok`. For
`read_line`, that is the number of bytes read. On `Err`, `expect` crashes the
program (a _panic_) and prints your message. Here an `Err` would come from the
operating system.

If you ignore the `Result`, the program compiles but you get an
unused-`Result` warning (`Result` is `#[must_use]`):

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

The proper fix is real error handling ([Chapter 9][recover]<!-- ignore -->).
Crashing with `expect` is fine for this game.

### Printing Values with `println!` Placeholders

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

`{}` is a placeholder. You can put a variable name inside it (`{x}`). For an
expression, use an empty `{}` and pass the expressions as extra arguments,
which fill the empty placeholders in order:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

This prints `x = 5 and y + 2 = 12`.

### Testing the First Part

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

## Generating a Secret Number

The standard library has no random number generator. The Rust team provides
the [`rand` crate][randcrate].

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Increasing Functionality with a Crate

A crate is a collection of Rust source files. This project is a _binary crate_
(an executable). `rand` is a _library crate_: code meant for use by other
programs, which can’t run on its own. Add it under `[dependencies]` in
_Cargo.toml_, using exactly this version, or the examples may not work:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

A TOML section runs until the next header. Cargo uses [Semantic
Versioning][semver]<!-- ignore --> (_SemVer_). The specifier `0.10.1` is
shorthand for `^0.10.1`: any version ≥ 0.10.1 and < 0.11.0. These versions are
assumed API-compatible with 0.10.1, so you get the latest compatible patch
release. Versions 0.11.0 and above may have a different API.

<Listing number="2-2" caption="The output from running `cargo build` after adding the `rand` crate as a dependency">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

Your version numbers (all SemVer-compatible), lines, and their order may
differ by OS.

What happens:

- Cargo updates its copy of the _registry_, the index of
  [Crates.io][cratesio], where the ecosystem publishes open-source crates.
- It downloads the listed crates that are missing, plus their transitive
  dependencies.
- It compiles them, then your project.

Building again with no changes prints only `Finished`. Dependencies and code
are both up to date. After a trivial edit to _src/main.rs_, only your crate is
rebuilt:

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Ensuring Reproducible Builds

On the first build, Cargo resolves dependency versions that satisfy
_Cargo.toml_ and writes them to _Cargo.lock_. Later builds use the locked
versions instead of resolving again. So you stay on 0.10.1 even if 0.10.2 comes
out with a regression, until you upgrade explicitly. Builds are reproducible,
which is why _Cargo.lock_ is usually committed to source control.

#### Updating a Crate to Get a New Version

`cargo update` ignores _Cargo.lock_, picks the latest versions that still
satisfy _Cargo.toml_ (here ≥ 0.10.1 and < 0.11.0), and rewrites the lock file.
If `rand` released 0.10.2 and 0.999.0:

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

0.999.0 is ignored. To move to the 0.999._x_ series you must edit _Cargo.toml_
(don’t do this here; the rest of the chapter assumes 0.10):

```toml
[dependencies]
rand = "0.999.0"
```

The next `cargo build` updates the registry and re-resolves `rand` against the
new requirement. More on [Cargo][doccargo]<!-- ignore --> and [its
ecosystem][doccratesio]<!-- ignore --> in Chapter 14.

### Generating a Random Number

<Listing number="2-3" file-name="src/main.rs" caption="Adding code to generate a random number">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

- `use rand::prelude::*;` brings the crate’s most commonly used items into
  scope.
- `rand::rng()` returns a random number generator that is local to the current
  thread and seeded by the OS.
- `random_range` is defined by the `RngExt` trait, which the prelude brings
  into scope. A trait method can be called only when the trait is in scope.
- `1..=100` is an inclusive range: `start..=end` includes both ends.

> Note: `cargo doc --open` builds the documentation for all your dependencies
> locally and opens it in a browser. Use it to explore a crate’s API, for
> example by clicking `rand` in the sidebar.

The secret number is printed only for testing. It gets removed later.

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Warnings are safe to ignore here. If you get errors, check that _Cargo.toml_
has `rand = "0.10.1"`. Any `0.10` version works, but later series may change
the API.

## Comparing the Guess to the Secret Number

This doesn’t compile yet:

<Listing number="2-4" file-name="src/main.rs" caption="Handling the possible return values of comparing two numbers">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

- `std::cmp::Ordering` is an enum with variants `Less`, `Greater`, and `Equal`:
  the three possible outcomes of a comparison.
- `a.cmp(&b)` works on anything comparable. It takes a reference to the other
  value and returns an `Ordering`.
- A [`match`][match]<!-- ignore --> expression is made of _arms_. Each arm has
  a _pattern_ and the code to run when the value matches it. Arms are tried in
  order, and the first match wins; later arms are skipped. It’s like Kotlin
  `when`, but the compiler checks that all cases are covered, and patterns can
  destructure values. Details in Chapters 6 and 19.

For example, if the guess is 50 and the secret is 38, `cmp` returns
`Ordering::Greater`. The first arm (`Less`) doesn’t match, the second does, so
the program prints `Too big!` and the third arm is never checked.

The compile error:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

_Mismatched types_. Rust is statically and strongly typed, with type inference:
`guess` was inferred as `String`. `secret_number` is a number, and an
unconstrained integer defaults to `i32` (other options include `u32` and
`i64`). You can’t compare a `String` with a number, so convert the input:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

The line is:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

- **Shadowing**: a new `let guess` in the same scope hides the old `guess`.
  C++ and Kotlin reject redeclaring a name in the same scope. Rust allows it,
  and it’s the idiom for converting a value to a new type under the same name
  (instead of `guess_str` plus `guess`). See [Chapter 3][shadowing]<!-- ignore
  -->.
- `trim()` removes leading and trailing whitespace. Pressing
  <kbd>enter</kbd> leaves a newline in the input: `5\n`, or `5\r\n` on
  Windows. That must be removed before parsing.
- [`parse`][parse]<!-- ignore --> converts a string to another type. The
  annotation `let guess: u32` tells it the target type (`u32` is an unsigned
  32-bit integer, a good default for small positive numbers; see [integer
  types][integers]<!-- ignore -->). Inference also flows backwards: comparing
  with `guess` makes `secret_number` a `u32` too.
- `parse` returns a `Result` because it can fail (for example on `A👍%`).
  `expect` panics with the message on `Err` and returns the number on `Ok`, as
  in [“Handling Potential Failure with
  `Result`”](#handling-potential-failure-with-result)<!-- ignore -->.

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

The leading spaces were trimmed.

## Allowing Multiple Guesses with Looping

`loop` is an infinite loop:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Now the game never ends. <kbd>ctrl</kbd>-<kbd>C</kbd> works. So does any
non-number input, because `parse(...).expect(...)` panics (see [“Comparing the
Guess to the Secret Number”](#comparing-the-guess-to-the-secret-number)<!--
ignore -->):

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

### Quitting After a Correct Guess

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

`break` exits the loop. The loop is the last thing in `main`, so the program
ends too.

### Handling Invalid Input

Ignore a non-number instead of crashing, by replacing `expect` with a `match`
on the `Result`:

<Listing number="2-5" file-name="src/main.rs" caption="Ignoring a non-number guess and asking for another guess instead of crashing the program">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

- `Ok(num) => num`: the pattern destructures the `Ok` and binds the inner
  value to `num`. The `match` is an expression, so `num` becomes the value of
  the new `guess`.
- `Err(_) => continue`: `_` is a catch-all that matches any error payload.
  `continue` starts the next loop iteration, so every `parse` error is ignored.

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

The final version drops the line that prints the secret number:

<Listing number="2-6" file-name="src/main.rs" caption="Complete guessing game code">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

## Summary

Introduced: `let`, `match`, functions, and external crates. Next: Chapter 3
(variables, types, and functions in Rust), Chapter 4 (ownership), Chapter 5
(structs and methods), Chapter 6 (enums).

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
