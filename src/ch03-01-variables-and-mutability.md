## Variables and Mutability

Variables are immutable by default (see [“Storing Values with
Variables”][storing-values-with-variables]<!-- ignore -->). This doesn’t compile:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

The error is `` cannot assign twice to immutable variable `x` ``. The compiler
guarantees that a value declared immutable never changes, which rules out bugs
where one part of the code assumes a value is fixed and another part sometimes
changes it.

`mut` opts in to mutation. It also tells readers that the value will change:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Declaring Constants

_Constants_ (`const`) are similar to C++ `constexpr` variables and Kotlin
`const val`. They differ from immutable `let` bindings:

- `mut` is not allowed: constants are always immutable.
- The type _must_ be annotated (see [“Data Types”][data-types]<!-- ignore -->).
- They can be declared in any scope, including global scope.
- The value must be a constant expression, computable at compile time, not at
  runtime.
- Naming convention: `UPPER_SNAKE_CASE`.

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

The compiler evaluates a limited set of operations at compile time, so you can
write `60 * 60 * 3` instead of `10800`, which is easier to verify. See the [Rust
Reference on constant evaluation][const-eval] for what is allowed. A constant is
valid for the whole run of the program, within the scope where it’s declared.
Use constants to name hardcoded values (for example a max score, or the speed of
light) so there is one place to change them.

### Shadowing

A new `let` with an existing name declares a _new_ variable that _shadows_ the
old one. Uses of the name refer to the new variable until it is shadowed again
or its scope ends. (C++ and Kotlin forbid redeclaring a name in the same scope.
Rust allows it. See [Chapter 2][comparing-the-guess-to-the-secret-number]<!--
ignore -->.)

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

`x` is 5, then 6. Inside the inner block it is shadowed to 12. When the block
ends, the inner shadowing ends and `x` is 6 again:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

How shadowing differs from `mut`:

- Assigning without `let` is still a compile error. You can apply a few
  transformations and the variable stays immutable afterwards.
- Each `let` makes a new variable, so the **type can change**:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

This saves inventing names like `spaces_str` and `spaces_num`. With `mut`, the
type can’t change:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html
