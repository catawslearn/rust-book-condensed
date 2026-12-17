## Functions

`fn` declares a function. Function and variable names use _snake case_
(`another_function`).

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Definition order doesn’t matter: `another_function` is defined after `main`.
There are no forward declarations. A function only has to be defined in a scope
the caller can see.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

### Parameters

_Parameters_ are part of the signature. The concrete values passed in are
_arguments_, though people use the two words interchangeably.

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

Every parameter’s type **must** be annotated in the signature. This is
deliberate: with typed signatures, the compiler almost never needs annotations
elsewhere, and its error messages are better. (Unlike C++ `auto` parameters or
Kotlin default arguments, there is no inference here and there are no default
or named arguments.) Separate parameters with commas:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

### Statements and Expressions

Rust is expression-based. A function body is a series of statements, optionally
ending in an expression.

- _Statements_ perform an action and return no value.
- _Expressions_ evaluate to a value.

`let y = 6;` is a statement:

<Listing number="3-1" file-name="src/main.rs" caption="A `main` function declaration containing one statement">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Function definitions are statements too, but calling a function is an
expression. Since `let` returns nothing, this fails:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

In C and Ruby, assignment evaluates to the assigned value, so `x = y = 6` works.
Not in Rust.

Expressions include `5 + 6`, the `6` in `let y = 6;`, function calls, macro
calls, and blocks `{ … }`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

This block evaluates to `4`, which is bound to `y`:

```rust,ignore
{
    let x = 3;
    x + 1
}
```

`x + 1` has **no semicolon**. Expressions don’t end in semicolons. Adding a
semicolon turns an expression into a statement, so it no longer produces a
value.

### Functions with Return Values

The return type is declared after `->`. Return values aren’t named. The
function’s return value is the value of the final expression in its body.
`return value;` returns early, but most functions return the last expression
implicitly.

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

A body of just `5` is a valid function:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

`let x = five();` is the same as:

```rust
let x = 5;
```

This prints `The value of x is: 6`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Adding a semicolon after `x + 1` turns it into a statement:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

`mismatched types`: the body now evaluates to `()` (unit), because statements
have no value, but the signature promises `i32`. The compiler suggests removing
the semicolon.
