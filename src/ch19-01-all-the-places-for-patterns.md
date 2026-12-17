## All the Places Patterns Can Be Used

Patterns appear in many places, often without being noticed. These are all the
places they are valid.

### `match` Arms

A `match` is the keyword `match`, a value, and one or more arms, each a pattern
and an expression to run if the value matches it:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

Example from Listing 6-5, matching an `Option<i32>` in `x`:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

The patterns are `None` and `Some(i)`, to the left of each arrow.

- `match` must be **exhaustive**: every possible value must be covered. A
  catch-all last arm guarantees this. For example, a variable name matches any
  value, so it can never fail and covers every remaining case.
- `_` also matches anything but **never binds**, so it is often the last arm,
  for ignoring any value not otherwise specified. Details in [“Ignoring Values
  in a Pattern”][ignoring-values-in-a-pattern]<!-- ignore -->.

### `let` Statements

Every `let` uses a pattern, even a plain one:

```rust
let x = 5;
```

Formally:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

A variable name is just a very simple pattern. Rust compares the expression
against the pattern and binds any names it finds. `x` means “bind whatever
matches here to `x`,” and since `x` is the whole pattern, that means “bind
everything to `x`, whatever the value is.” Destructuring makes the pattern
matching visible:

<Listing number="19-1" caption="Using a pattern to destructure a tuple and create three variables at once">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

`(1, 2, 3)` matches `(x, y, z)` because the element counts agree, so `1`, `2`,
and `3` are bound to `x`, `y`, and `z`. The tuple pattern nests three variable
patterns. (This is like C++ `auto [x, y, z] = ...`, except that it is a general
pattern that can nest.) If the counts differ, the overall type doesn’t match
and compilation fails:

<Listing number="19-2" caption="Incorrectly constructing a pattern whose variables don’t match the number of elements in the tuple">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

Fixes: ignore one or more values with `_` or `..` (see [“Ignoring Values in a
Pattern”][ignoring-values-in-a-pattern]<!-- ignore -->). If the pattern has too
many variables, remove some so the number of variables equals the number of
tuple elements.

### Conditional `if let` Expressions

`if let` is mainly a shorter way to write a `match` with one case of interest,
optionally with an `else` that runs when the pattern doesn’t match. It can also
be mixed with `else if` and `else if let`. That is more flexible than `match`,
which compares one value against its patterns: the conditions in an
`if let`/`else if`/`else if let` chain **needn’t relate to each other**. Here
the background color depends on several checks, using hardcoded variables that
a real program would get from user input:

<Listing number="19-3" file-name="src/main.rs" caption="Mixing `if let`, `else if`, `else if let`, and `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

- If the user specifies a favorite color, it is the background.
- Otherwise, if it is Tuesday, green.
- Otherwise, if the age string parses as a number, purple or orange depending
  on its value.
- Otherwise, blue.

With these values it prints `Using purple as the background color`.

- `if let` can introduce variables that **shadow** existing ones, just like
  `match` arms. `if let Ok(age) = age` creates a new `age` holding the value
  inside `Ok`. That new `age` isn’t valid until the block’s scope starts, so
  the book places `if age > 30` _inside_ the block and says the two can’t be
  combined as `if let Ok(age) = age && age > 30`. **Correction for current
  Rust**: since the 2024 edition (Rust 1.88), these _let chains_ are allowed,
  and a binding is in scope for later `&&` conditions, so that line does
  compile. In 2021 and earlier editions it is an error (“let chains are only
  allowed in Rust 2024 or later”), and you have to nest.
- Downside: **`if let` isn’t checked for exhaustiveness**, unlike `match`.
  Leaving out the final `else`, and so missing some cases, would produce no
  warning about the possible logic bug.

### `while let` Conditional Loops

`while let` loops as long as the pattern keeps matching. Here it receives
messages between threads, matching a `Result` instead of an `Option`:

<Listing number="19-4" caption="Using a `while let` loop to print values for as long as `rx.recv()` returns `Ok`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

It prints `1`, `2`, `3`. `recv` takes the first message off the receiver and
returns `Ok(value)` for each message while the sender exists, then `Err` once
the sender disconnects. Chapter 16 instead unwrapped the error directly or
iterated with `for`.

### `for` Loops

In `for x in y`, `x` is a pattern, so it can destructure:

<Listing number="19-5" caption="Using a pattern in a `for` loop to destructure a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

`enumerate` adapts the iterator to yield `(index, value)` tuples. The first,
`(0, 'a')`, matches `(index, value)`, binding `index = 0` and `value = 'a'`.

### Function Parameters

Function parameters are patterns too:

<Listing number="19-6" caption="A function signature using patterns in the parameters">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

`x` is a pattern, so as with `let`, a parameter can destructure a tuple:

<Listing number="19-7" file-name="src/main.rs" caption="A function with parameters that destructure a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

It prints `Current location: (3, 5)`: `&(3, 5)` matches `&(x, y)`, so `x = 3`
and `y = 5`. **Closure parameter lists** accept patterns the same way, since
closures are similar to functions (Chapter 13).

Patterns don’t work the same everywhere they can be used: some places require
**irrefutable** patterns, and others allow **refutable** ones. That is next.

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
