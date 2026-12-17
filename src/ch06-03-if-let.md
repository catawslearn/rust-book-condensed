## Concise Control Flow with `if let` and `let...else`

When only one variant matters, `match` needs a boilerplate `_ => ()` arm:

<Listing number="6-6" caption="A `match` that only cares about executing code when the value is `Some`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

`if let PATTERN = EXPR { … }` does the same thing:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

It is sugar for a `match` whose first arm is the pattern and whose other values
are ignored. `max` binds the value inside `Some`, and the block runs only on a
match. You get less code and indentation, but **you lose exhaustiveness
checking**, so choose based on whether that trade-off is acceptable. (It is a
pattern-matching version of Kotlin’s `x?.let { … }` or smart-cast `if`.)

An `else` block corresponds to the `_` arm. Counting non-quarter coins while
announcing quarters’ states (`Coin` from Listing 6-4), first with `match`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

and with `if let … else`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

## Staying on the “Happy Path” with `let...else`

A common shape: compute something if a value is present, otherwise return a
default. Add a method to `UsState` that checks its age:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

With `if let`, the real work ends up nested inside the body, which gets hard to
follow as it grows:

<Listing number="6-7" caption="Checking whether a state existed in 1900 by using conditionals nested inside an `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

Since `if let` is an expression, it can produce `state` or return early (a
`match` could do this too). But now one branch yields a value and the other
leaves the function, which is awkward:

<Listing number="6-8" caption="Using `if let` to produce a value or return early">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

`let PATTERN = EXPR else { … };` handles this. If the pattern matches, its
bindings go into the **enclosing** scope. If not, the `else` block runs, and it
**must diverge** (return from the function; `break`, `continue`, or `panic!`
also qualify). It is like Kotlin’s `val x = y ?: return`, generalized to any
pattern:

<Listing number="6-9" caption="Using `let...else` to clarify the flow through the function">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

The main body stays on the “happy path”, without two branches with very
different control flow.

## Summary

Enums define types whose values are one of a set of variants. `Option<T>` uses
the type system to prevent null errors. `match` (exhaustive), `if let`, and
`let...else` extract data from variants. Custom struct and enum types in your
API let the compiler guarantee that functions only get the values they expect.
Next: modules, for organizing and exposing an API.
