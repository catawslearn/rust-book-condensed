## Refutability: Whether a Pattern Might Fail to Match

- **Irrefutable** patterns match every possible value. Example: `x` in
  `let x = 5;`, which matches anything and so can’t fail.
- **Refutable** patterns can fail for some value. Example: `Some(x)` in
  `if let Some(x) = a_value`, which doesn’t match if `a_value` is `None`.

Where each is allowed:

- **Only irrefutable**: function parameters, `let` statements, `for` loops. If
  the value didn’t match, the program couldn’t do anything meaningful.
- **Refutable or irrefutable**: `if let`, `while let`, `let...else`. The
  compiler **warns** about an irrefutable pattern there, because these
  constructs exist to handle possible failure: a conditional’s whole purpose is
  to behave differently depending on success or failure.

Usually you needn’t think about this, but you need to recognize it in error
messages. The fix is to change either the pattern or the construct, depending
on what the code should do. A refutable pattern where an irrefutable one is
required:

<Listing number="19-8" caption="Attempting to use a refutable pattern with `let`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-08/src/main.rs:here}}
```

</Listing>

A `None` in `some_option_value` wouldn’t match `Some(x)`, so the pattern is
refutable. `let` requires an irrefutable pattern because there is nothing valid
to do with a `None`:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-08/output.txt}}
```

`Some(x)` doesn’t, and can’t, cover every valid value, so this is rightly an
error. The fix is to change the construct to **`let...else`**, whose block
handles the non-matching case:

<Listing number="19-9" caption="Using `let...else` and a block with refutable patterns instead of `let`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-09/src/main.rs:here}}
```

</Listing>

That gives the code a way out. In return, an irrefutable pattern there, such as
`x`, gets a warning:

<Listing number="19-10" caption="Attempting to use an irrefutable pattern with `let...else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-10/src/main.rs:here}}
```

</Listing>

The `else` can never run, so `let...else` makes no sense here:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-10/output.txt}}
```

Likewise, **match arms must use refutable patterns, except the last**, which
should match any remaining values with an irrefutable pattern. A one-arm `match`
with an irrefutable pattern is allowed but not very useful; a plain `let` is
simpler.

Next: all the syntax for building patterns.
