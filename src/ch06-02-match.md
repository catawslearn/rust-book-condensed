<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## The `match` Control Flow Construct

`match` compares a value against a series of patterns and runs the code of the
first one that matches. Patterns can be literals, variable names, wildcards,
and much more ([Chapter 19][ch19-00-patterns]<!-- ignore -->). Its power comes
from expressive patterns plus the compiler’s check that **every possible case
is handled**. Compared with C++ `switch`, it works on any type, never falls
through, and can destructure. It is Kotlin’s `when` with exhaustiveness
enforced everywhere.

<Listing number="6-3" caption="An enum and a `match` expression that has the variants of the enum as its patterns">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

- The scrutinee (`coin`) can be any type, unlike an `if` condition, which must
  be a `bool`.
- Each _arm_ is `pattern => expression`, and arms are separated by commas.
- Arms are tried in order. The first match runs, like a coin-sorting machine
  where each coin drops through the first hole it fits.
- The matching arm’s expression is the value of the whole `match`.

Short arms need no braces. A multi-line arm needs `{}`, and then the trailing
comma is optional. This prints “Lucky penny!” every time and still returns the
block’s last value, `1`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Patterns That Bind to Values

Patterns can bind parts of the matched value to names, which is how you get
data out of enum variants. From 1999 to 2008, US quarters had a different design
for each of the 50 states, so `Quarter` now holds a `UsState`:

<Listing number="6-4" caption="A `Coin` enum in which the `Quarter` variant also holds a `UsState` value">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

`Coin::Quarter(state)` binds the inner `UsState` to `state`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

For `value_in_cents(Coin::Quarter(UsState::Alaska))`, no arm matches until
`Coin::Quarter(state)`, which binds `state = UsState::Alaska` for use in that
arm.

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### The `Option<T>` `match` Pattern

`Option<T>` is matched the same way. Add 1 to the value inside a `Some`, and
return `None` without doing anything if there is no value:

<Listing number="6-5" caption="A function that uses a `match` expression on an `Option<i32>`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

`plus_one(five)` gets `x = Some(5)`. It doesn’t match the first arm:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

It matches the second, with `i = 5`, giving `Some(6)`:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

`plus_one(None)` matches the first arm and returns `None`. Later arms aren’t
checked:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Matching on an enum, binding its data, and acting on it is one of the most
common idioms in Rust.

### Matches Are Exhaustive

The arms must cover every possibility. This misses `None`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

The compiler names the missing pattern. Matches are _exhaustive_. For
`Option<T>`, this makes it impossible to forget the `None` case: no
billion-dollar mistake.

### Catch-All Patterns and the `_` Placeholder

Special actions for a few values and a default for the rest. A dice game: 3
gives a hat, 7 loses a hat, anything else moves that many spaces. The roll is
hardcoded and the helper functions have no bodies:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

- The last arm’s pattern is a variable, `other`, which matches anything and
  binds it. That satisfies exhaustiveness without listing every `u8`.
- The catch-all must come **last**, since arms are tried in order. Rust warns
  about arms after a catch-all, because they could never run.

`_` matches anything **without binding**, so there is no unused-variable
warning. New rule: any roll other than 3 or 7 means rolling again:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

To do nothing in the other cases, use the unit value `()` (see [“The Tuple
Type”][tuples]<!-- ignore -->) as the arm’s expression:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

More on patterns in [Chapter 19][ch19-00-patterns]<!-- ignore -->.

[tuples]: ch03-02-data-types.html#the-tuple-type
[ch19-00-patterns]: ch19-00-patterns.html
