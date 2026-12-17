## Data Types

Rust is _statically typed_: every variable’s type is known at compile time. The
compiler usually infers it. When several types are possible, as with `parse` in
[“Comparing the Guess to the Secret
Number”][comparing-the-guess-to-the-secret-number]<!-- ignore -->, you must
annotate:

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

Without `: u32`:

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

There are two groups of types: scalar and compound.

### Scalar Types

A _scalar_ type holds a single value. There are four: integers, floating-point
numbers, Booleans, and characters.

#### Integer Types

<span class="caption">Table 3-1: Integer Types in Rust</span>

| Length  | Signed  | Unsigned |
| ------- | ------- | -------- |
| 8-bit   | `i8`    | `u8`     |
| 16-bit  | `i16`   | `u16`    |
| 32-bit  | `i32`   | `u32`    |
| 64-bit  | `i64`   | `u64`    |
| 128-bit | `i128`  | `u128`   |
| Architecture-dependent | `isize` | `usize`  |

- Signed types use [two’s complement][twos-complement]<!-- ignore -->. Range:
  −(2<sup>n − 1</sup>) to 2<sup>n − 1</sup> − 1, so `i8` is −128 to 127.
  Unsigned range: 0 to 2<sup>n</sup> − 1, so `u8` is 0 to 255.
- `isize` and `usize` are pointer-sized: 64 bits on 64-bit targets, 32 bits on
  32-bit targets (like `ptrdiff_t` and `size_t`).
- A literal that could be several numeric types accepts a type suffix: `57u8`.
  `_` is a visual separator: `1_000` equals `1000`.

<span class="caption">Table 3-2: Integer Literals in Rust</span>

| Number literals  | Example       |
| ---------------- | ------------- |
| Decimal          | `98_222`      |
| Hex              | `0xff`        |
| Octal            | `0o77`        |
| Binary           | `0b1111_0000` |
| Byte (`u8` only) | `b'A'`        |

Integers default to `i32`. Use `isize` or `usize` mainly for indexing
collections.

> ##### Integer Overflow
>
> Overflow (for example, setting a `u8` to 256) is **not undefined behavior**
> as it is for signed integers in C++:
>
> - Debug builds check for overflow and _panic_ at runtime. A panic means the
>   program exits with an error; see [“Unrecoverable Errors with
>   `panic!`”][unrecoverable-errors-with-panic]<!-- ignore -->.
> - Release builds (`--release`) skip the check and perform _two’s complement
>   wrapping_: for `u8`, 256 becomes 0 and 257 becomes 1. There is no panic,
>   but relying on wrapping is considered a bug.
>
> To handle overflow explicitly, primitive numeric types have method families:
>
> - `wrapping_*` (for example `wrapping_add`): wrap in every build mode.
> - `checked_*`: return `None` on overflow.
> - `overflowing_*`: return the value plus a `bool` that says whether it
>   overflowed.
> - `saturating_*`: clamp to the type’s minimum or maximum.

#### Floating-Point Types

`f32` and `f64` (IEEE-754, always signed). The default is `f64`: on modern CPUs
it’s about as fast as `f32` and more precise.

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

#### Numeric Operations

`+`, `-`, `*`, `/`, and `%` work on all number types. Integer division truncates
toward zero.

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

All operators are listed in [Appendix B][appendix_b]<!-- ignore -->.

#### The Boolean Type

`bool`, with values `true` and `false`. It is one byte. Booleans are mostly
used in conditionals such as `if` (see [“Control Flow”][control-flow]<!--
ignore -->).

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

#### The Character Type

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

`char` literals use single quotes; string literals use double quotes. A `char`
is **4 bytes** and holds a Unicode scalar value: `U+0000` to `U+D7FF` and
`U+E000` to `U+10FFFF`. That covers accented letters, CJK characters, emoji, and
zero-width spaces. It is not a C++ byte-sized `char` or a Kotlin UTF-16 `Char`.
A Unicode scalar value doesn’t always match what a human would call a
“character”; see [“Storing UTF-8 Encoded Text with Strings”][strings]<!--
ignore -->.

### Compound Types

_Compound types_ group several values into one type. The two primitive ones are
tuples and arrays.

#### The Tuple Type

A _tuple_ has a fixed length and elements that can have different types (like
`std::tuple`). The type annotations here are optional:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

`tup` binds the whole tuple. A pattern in `let` _destructures_ it into separate
variables (like C++ structured bindings); this prints `6.4`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

You can also access an element with `.` and its index, starting at 0:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

The empty tuple is called _unit_. Both the value and its type are written `()`.
It means an empty value or an empty return type, like `void` or Kotlin `Unit`.
Expressions that return nothing else implicitly return `()`.

#### The Array Type

An _array_ has elements of one type and a **fixed length**. It is like
`std::array<T, N>`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

Arrays live on the stack (see [Chapter 4][stack-and-heap]<!-- ignore -->) and
always have exactly N elements. The growable, heap-allocated alternative is
the standard library’s _vector_ (`Vec<T>`, like `std::vector`). When unsure,
use a vector ([Chapter 8][vectors]<!-- ignore -->). Arrays suit data whose size
never changes, such as the 12 months:

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

The type is written `[element_type; length]`:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

`[value; length]` repeats one value, so this equals `[3, 3, 3, 3, 3]`:

```rust
let a = [3; 5];
```

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### Array Element Access

An array is one chunk of memory of known, fixed size that can live on the
stack. Index it with `[]`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

#### Invalid Array Element Access

This compiles. The index comes from user input:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

Inputs 0 to 4 print an element. Entering `10` gives:

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Indexing is **bounds-checked at runtime**: an index ≥ len panics immediately
instead of reading invalid memory (the UB of C++ `operator[]`), so the last
`println!` never runs. The check has to happen at runtime because the compiler
can’t know the input. Chapter 9 shows how to write code that neither panics nor
accesses invalid memory.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html#the-stack-and-the-heap
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[appendix_b]: appendix-02-operators.md
