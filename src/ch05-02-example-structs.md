## An Example Program Using Structs

A program (project _rectangles_) that computes a rectangle’s area from its
width and height in pixels, refactored step by step from separate variables to a
struct.

<Listing number="5-8" file-name="src/main.rs" caption="Calculating the area of a rectangle specified by separate width and height variables">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

It works, but nothing in the signature says the two parameters are related:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

### Refactoring with Tuples

Using a tuple (see [“The Tuple Type”][the-tuple-type]<!-- ignore -->):

<Listing number="5-9" file-name="src/main.rs" caption="Specifying the width and height of the rectangle with a tuple">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

There is one argument now, but the elements have no names. Readers must
remember that index `0` is width and `1` is height. That doesn’t matter for the
area, but it would when drawing, so it’s easy to introduce bugs.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### Refactoring with Structs

A struct names both the whole and the parts:

<Listing number="5-10" file-name="src/main.rs" caption="Defining a `Rectangle` struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

`area` takes `&Rectangle`, an immutable borrow, so `main` keeps ownership and
can still use `rect1`. Reading fields through a borrow doesn’t move them, which
is why functions often take struct borrows. The signature now says exactly what
it means.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### Adding Functionality with Derived Traits

Printing a struct with [`println!`][println]<!-- ignore --> and `{}` fails:

<Listing number="5-11" file-name="src/main.rs" caption="Attempting to print a `Rectangle` instance">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

`{}` uses the `Display` trait, which is formatting for end users (like
overloading `operator<<`, or Kotlin’s `toString()`). Primitives implement it
because there is only one sensible way to show them. For structs it’s ambiguous
(commas? braces? all fields?), so Rust doesn’t guess and structs get no
`Display` implementation. The error suggests:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

`{rect1:?}` selects the `Debug` format, which is developer-facing output. It
still fails:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

`Debug` printing must be opted into explicitly, with the outer attribute
`#[derive(Debug)]` on the struct:

<Listing number="5-12" file-name="src/main.rs" caption="Adding the attribute to derive the `Debug` trait and printing the `Rectangle` instance using debug formatting">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

`{:#?}` pretty-prints, which helps with larger structs:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

The [`dbg!` macro][dbg]<!-- ignore --> also prints in `Debug` format. It differs
from `println!`:

- It **takes ownership** of the expression (`println!` takes a reference) and
  **returns** the value, so it can wrap any subexpression.
- It prints the file and line number along with the expression and its value.

> Note: `dbg!` prints to standard error (`stderr`); `println!` prints to
> standard output (`stdout`). See [“Redirecting Errors to Standard Error” in
> Chapter 12][err]<!-- ignore -->.

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

`dbg!(30 * scale)` returns `60`, so `width` gets the same value it would without
the `dbg!`. `dbg!(&rect1)` takes a reference so that `rect1` isn’t moved into
the macro:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Line 10 shows `30 * scale = 60` (integer `Debug` output is just the value).
Line 14 shows `&rect1` in pretty `Debug` format.

Other derivable traits are listed in [Appendix C][app-c]<!-- ignore -->.
Implementing traits by hand and defining your own comes in Chapter 10. For
attributes other than `derive`, see [the “Attributes” section of the Rust
Reference][attributes].

`area` only works for rectangles, so it belongs on `Rectangle` as a method.

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html
