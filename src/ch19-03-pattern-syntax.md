## Pattern Syntax

All the syntax that is valid in patterns, and when to use each form.

### Matching Literals

Patterns can match literals directly (Chapter 6):

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

It prints `one`, since `x` is `1`. Use this to act on a particular concrete
value.

### Matching Named Variables

Named variables are irrefutable patterns that match any value. The catch: in
`match`, `if let`, and `while let`, which each start a new scope, **a variable
in a pattern shadows any outer variable with the same name**, as with all
variables. It does not compare against it, unlike Kotlin `when (x) { y -> }`,
which compares with `y`. Predict the output:

<Listing number="19-11" file-name="src/main.rs" caption="A `match` expression with an arm that introduces a new variable which shadows an existing variable `y`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

- The first arm doesn’t match `x`, so matching continues.
- The second arm, `Some(y)`, introduces a **new** `y` in the `match`’s scope,
  not the outer `y = 10`. It matches any value inside a `Some`, which `x` is, so
  `y` binds to `5` and the arm prints `Matched, y = 5`.
- If `x` were `None`, the `_` arm would run. That pattern introduces no `x`, so
  the `x` in its expression is the unshadowed outer one, and it would print
  `Default case, x = None`.
- When the `match` ends, so does the inner `y`’s scope. The last `println!`
  prints `at the end: x = Some(5), y = 10`.

To compare against the outer `y` instead of shadowing it, use a match guard
(see [“Adding Conditionals with Match
Guards”](#adding-conditionals-with-match-guards)<!-- ignore -->).

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

### Matching Multiple Patterns

`|` is the pattern _or_ operator. The arm runs if the value matches any of the
alternatives:


```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

It prints `one or two`.

### Matching Ranges of Values with `..=`

`..=` matches an inclusive range:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

`1`, `2`, `3`, `4`, or `5` matches the first arm. That is shorter than
`1 | 2 | 3 | 4 | 5`, especially for something like 1 to 1,000. The compiler
checks at compile time that the range **isn’t empty**, and since `char` and
numeric types are the only ones where it can tell, **ranges are allowed only for
numeric and `char` values**:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

`'c'` falls in the first range, so it prints `early ASCII letter`.

### Destructuring to Break Apart Values

Patterns can destructure structs, enums, and tuples to use their parts.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

#### Structs

<Listing number="19-12" file-name="src/main.rs" caption="Destructuring a struct’s fields into separate variables">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

This creates `a` and `b` from `p.x` and `p.y`: **variable names needn’t match
field names**. Matching them is common, though, for clarity, and since
`let Point { x: x, y: y } = p;` is repetitive there is a **shorthand**: list
just the field name, and the variable gets the same name. Same behavior, with
variables `x` and `y`:

<Listing number="19-13" file-name="src/main.rs" caption="Destructuring struct fields using struct field shorthand">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

`x` and `y` now hold the values of `p`’s fields. Struct patterns can also mix
**literals**, testing some fields for particular values while binding others.
This sorts `Point`s into three cases: on the `x` axis (`y = 0`), on the `y` axis
(`x = 0`), or on neither:

<Listing number="19-14" file-name="src/main.rs" caption="Destructuring and matching literal values in one pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

- Arm 1 matches any point whose `y` field matches the literal `0`, and still
  binds `x` for the arm’s code.
- Arm 2 matches `x` equal to `0` and binds `y`.
- Arm 3 has no literals, so it matches any other `Point` and binds both fields.

Here `p` has `x = 0`, so arm 2 matches and it prints `On the y axis at 7`. A
`match` **stops at the first matching arm**, so `Point { x: 0, y: 0 }`, which
is on both axes, would print only `On the x axis at 0`.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

#### Enums

The pattern that destructures an enum variant **mirrors how that variant’s data
is defined**. Using the `Message` enum from Listing 6-2:

<Listing number="19-15" file-name="src/main.rs" caption="Destructuring enum variants that hold different kinds of values">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

It prints `Change color to red 0, green 160, and blue 255`. Try other values of
`msg` to run the other arms.

- **Variants without data** (`Message::Quit`) can’t be destructured further.
  The pattern is just the literal `Message::Quit`, with no variables.
- **Struct-like variants** (`Message::Move`) use a struct-like pattern: curly
  brackets after the variant name, listing the fields with variables. Here the
  shorthand from Listing 19-13 is used.
- **Tuple-like variants** (`Message::Write` with one element, and
  `Message::ChangeColor` with three) use a tuple-like pattern. The number of
  variables must equal the number of elements in the variant.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

#### Nested Structs and Enums

Patterns nest. Here `ChangeColor` supports both RGB and HSV colors:

<Listing number="19-16" caption="Matching on nested enums">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

The first arm matches `Message::ChangeColor` containing `Color::Rgb` and binds
the three inner `i32`s. The second matches `ChangeColor` containing
`Color::Hsv`. One `match` expresses conditions on two enums at once.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

#### Structs and Tuples

Destructuring patterns can be mixed and nested freely. Here structs and tuples
are nested inside a tuple, and all the primitive values are pulled out:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

This breaks complex types into their parts so you can use just the values you
need, separately.

### Ignoring Values in a Pattern

Ignoring values is useful, for example in a catch-all last `match` arm that
does nothing but accounts for every remaining value. The ways to do it:

- `_` for an entire value.
- `_` nested inside another pattern.
- A name starting with `_`.
- `..` for the remaining parts of a value.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

#### An Entire Value with `_`

`_` is a wildcard that matches any value without binding it. It works in **any**
pattern, including function parameters:

<Listing number="19-17" file-name="src/main.rs" caption="Using `_` in a function signature">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

The `3` is ignored completely, and it prints `This code only uses the y
parameter: 4`. Usually you would just remove an unneeded parameter. `_` is
useful when a signature is fixed, for example when implementing a trait whose
method has a parameter your body doesn’t need. It avoids the unused-parameter
warning that a name would trigger. (It is like leaving a C++ parameter unnamed.)

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

#### Parts of a Value with a Nested `_`

`_` inside a pattern tests only part of a value. Requirement: users may not
overwrite an existing customized setting, but may set it if it is currently
unset:

<Listing number="19-18" caption="Using an underscore within patterns that match `Some` variants when we don’t need to use the value inside the `Some`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

It prints `Can't overwrite an existing customized value`, then `setting is
Some(5)`. The first arm only needs to know that **both** are `Some`, not their
contents. In that case it explains why and leaves `setting_value` unchanged. In
every other case (either is `None`), the second arm’s `_` lets
`new_setting_value` become `setting_value`.

Several `_`s can ignore specific values. This ignores the 2nd and 4th elements
of a 5-tuple:

<Listing number="19-19" caption="Ignoring multiple parts of a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

It prints `Some numbers: 2, 8, 32`; `4` and `16` are ignored.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

#### An Unused Variable by Starting Its Name with `_`

An unused variable normally triggers a warning, since it could be a bug. While
prototyping or starting a project, a leading underscore suppresses it. Of the
two unused variables here, only one gets a warning:

<Listing number="19-20" file-name="src/main.rs" caption="Starting a variable name with an underscore to avoid getting unused variable warnings">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

There is a warning for `y` but not for `_x`.

The subtle difference: **`_x` still binds the value; `_` doesn’t bind at
all**. That matters for ownership:

<Listing number="19-21" caption="An unused variable starting with an underscore still binds the value, which might take ownership of the value.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

Error: `s` is moved into `_s`, so it can’t be used again. A bare `_` never binds,
so `s` isn’t moved and this compiles:

<Listing number="19-22" caption="Using an underscore does not bind the value.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

It works because `s` is never bound to anything, so it isn’t moved. (Similarly,
`let _ = expr;` drops a temporary immediately, while `let _guard = expr;` keeps
it alive to the end of scope. This matters for RAII guards such as
`MutexGuard`.)

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

#### Remaining Parts of a Value with `..`

`..` ignores every part of a value not matched explicitly elsewhere in the
pattern, so you don’t need an underscore for each. To use only `x` of a 3D
`Point`:

<Listing number="19-23" caption="Ignoring all fields of a `Point` except for `x` by using `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

That is quicker than `y: _, z: _`, especially for structs with many fields when
only one or two matter. `..` **expands to as many values as needed**, which
works with tuples too:

<Listing number="19-24" file-name="src/main.rs" caption="Matching only the first and last values in a tuple and ignoring all other values">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

`first` and `last` bind the ends, and `..` ignores everything in between. Its
use **must be unambiguous**:

<Listing number="19-25" file-name="src/main.rs" caption="An attempt to use `..` in an ambiguous way">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

Rust can’t tell how many values to skip before `second` and how many after. It
could mean ignore `2`, bind `second = 4`, and ignore `8`, `16`, `32`; or ignore
`2` and `4`, bind `second = 8`, and ignore `16` and `32`; and so on. The name
`second` means nothing special to Rust. **Only one `..` is allowed per
tuple pattern.**

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

### Adding Conditionals with Match Guards

A _match guard_ is an extra `if` condition after a `match` arm’s pattern, and it
must also hold for the arm to be chosen. Guards express ideas a pattern alone
can’t. They are **available only in `match`**, not in `if let` or `while let`.
(In the 2024 edition, a let chain such as `if let Some(x) = opt && x > 5` gives
the same effect there.) The condition can use variables bound by the pattern:

<Listing number="19-26" caption="Adding a match guard to a pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

It prints `The number 4 is even`: `Some(4)` matches `Some(x)`, and the guard
`x % 2 == 0` is true. With `Some(5)` the guard would be false (5 % 2 is 1), and
the next arm, which has no guard and so matches any `Some`, would match. A
pattern can’t express `x % 2 == 0`, so the guard adds expressiveness. The cost:
**the compiler doesn’t try to check exhaustiveness when match guard expressions
are involved**, meaning a guarded arm doesn’t count toward covering its pattern.

Match guards also fix the shadowing problem from Listing 19-11, where the
pattern created a new variable and so the outer one couldn’t be tested:

<Listing number="19-27" file-name="src/main.rs" caption="Using a match guard to test for equality with an outer variable">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

It prints `Default case, x = Some(5)`. The second arm’s pattern is `Some(n)`,
not `Some(y)`, so it introduces `n`, which shadows nothing because there is no
outer `n`. The guard `if n == y` **isn’t a pattern**, so it introduces no
variables, and its `y` is the outer `y`. The arm therefore matches values equal
to the outer `y`.

When `|` combines patterns, **the guard applies to all of them**. In this
example, `if y` applies to `4`, `5`, _and_ `6`, even though it might look like
it applies only to `6`:

<Listing number="19-28" caption="Combining multiple patterns with a match guard">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

The arm requires `x` to be `4`, `5`, or `6` _and_ `y` to be `true`. `x` is `4`,
so the pattern matches, but `y` is `false`, so the arm isn’t chosen. The second
arm matches and it prints `no`. The precedence is:

```text
(4 | 5 | 6) if y => ...
```

rather than this:

```text
4 | 5 | (6 if y) => ...
```

If the guard applied only to the last alternative, the first arm would have
matched and it would have printed `yes`.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

### Using `@` Bindings

`name @ pattern` **binds a value to a variable while also testing it against a
pattern**. Here a `Message::Hello` `id` is tested against `3..=7` and also bound
for use in the arm:

<Listing number="19-29" caption="Using `@` to bind to a value in a pattern while also testing it">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

It prints `Found an id in range: 5`.

- Arm 1 (`id @ 3..=7`) tests the range **and** captures the matched value in
  `id`.
- Arm 2 has only a range pattern, so its code has no variable holding the
  value. It could be 10, 11, or 12, and the code can’t tell which, because the
  `id` value wasn’t saved in a variable.
- Arm 3 uses the field shorthand, so `id` is available, but there is **no
  test**: any value matches.

`@` lets one pattern both test a value and save it in a variable.

## Summary

Patterns distinguish between different kinds of data. In `match`, Rust ensures
the patterns cover every possible value, or the program won’t compile. In `let`
and function parameters, they destructure values into parts bound to variables.
They can be as simple or complex as needed. Next, the penultimate chapter:
advanced aspects of a variety of Rust features.
