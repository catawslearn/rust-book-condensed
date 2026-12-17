## Defining an Enum

A struct groups fields. An enum says a value is _one of_ a set of variants, for
example a shape that is a `Rectangle`, `Circle`, or `Triangle`. Example: an IP
address is either V4 or V6, never both, and code that handles any IP address
should treat both as the same type:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

### Enum Values

Variants are namespaced under the enum with `::`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Both values have the same type, `IpAddrKind`, so a function can take either:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

To store the address itself, you could bundle the kind with the data in a
struct:

<Listing number="6-1" caption="Storing the data and `IpAddrKind` variant of an IP address using a `struct`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

</Listing>

It’s more concise to put the data directly in each variant:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Each variant name is also a **constructor function**: `IpAddr::V4` is a
function that takes a `String` and returns an `IpAddr`, generated automatically
by the enum definition.

Variants can also hold **different types and amounts of data**, which one
struct can’t do. Here V4 is four `u8`s and V6 is a `String`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

The standard library has [its own `IpAddr`][IpAddr]<!-- ignore -->. It has the
same variants, each wrapping a different struct:

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

A variant can hold any data: strings, numbers, structs, even another enum.
Defining your own `IpAddr` doesn’t clash with the standard one, because the
standard one isn’t in scope unless you bring it in (Chapter 7).

<Listing number="6-2" caption="A `Message` enum whose variants each store different amounts and types of values">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

- `Quit`: no data (unit-like)
- `Move`: named fields, like a struct
- `Write`: a single `String` (tuple-like)
- `ChangeColor`: three `i32` values

These hold the same data as the following four structs. But the structs are four
different types, while `Message` is one type, so a single function can accept
any message:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Enums can have methods in `impl` blocks, just like structs. Inside `call`,
`self` is `m`, the value `Message::Write(String::from("hello"))`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### The `Option` Enum

`Option` encodes “a value or nothing”. Take the first item of a list: a
non-empty list gives a value, an empty one gives nothing. Putting this in the
type system lets the compiler check that both cases are handled.

Rust has **no null**. _Null_ is a value that means “no value”, and in languages
with null every variable can be null or not-null. Tony Hoare, its inventor,
called it his billion-dollar mistake (“Null References: The Billion Dollar
Mistake”, 2009):

> I call it my billion-dollar mistake. At that time, I was designing the first
> comprehensive type system for references in an object-oriented language. My
> goal was to ensure that all use of references should be absolutely safe, with
> checking performed automatically by the compiler. But I couldn’t resist the
> temptation to put in a null reference, simply because it was so easy to
> implement. This has led to innumerable errors, vulnerabilities, and system
> crashes, which have probably caused a billion dollars of pain and damage in
> the last forty years.

The concept is useful (a value that is currently invalid or absent). The
problem is the implementation: using a null as if it were non-null is an
error, and that is easy to do when anything can be null. Rust expresses
absence with an ordinary enum, [defined in the standard library][option]<!--
ignore -->:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

`Option<T>` and its variants `Some` and `None` are in the prelude, so you use
them without the `Option::` prefix. It is still a regular enum. `<T>` is a
generic type parameter (Chapter 10): `Some` holds one value of any type, and
each concrete `T` makes `Option<T>` a different type.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

`some_number` is `Option<i32>` and `some_char` is `Option<char>`, a different
type. Both are inferred from the value inside `Some`. A bare `None` gives
nothing to infer from, so `absent_number` must be annotated `Option<i32>`.

Why this beats null: **`Option<T>` and `T` are different types**, so you can’t
use an `Option<T>` as if it definitely holds a value:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

Rust doesn’t know how to add an `i8` and an `Option<i8>`. You must convert the
`Option<T>` to a `T` first, handling `None`. This is the same idea as Kotlin’s
`T` vs. `T?`, except that `Option` is a library enum, not special syntax:

- Nullability is opt-in: a value can be absent only if its type is
  `Option<T>`.
- Every non-`Option` value can safely be assumed present. There are no null
  checks.
- Using an `Option` requires explicit handling of `None`. This kills the most
  common null bug: assuming something isn’t null when it is.

To get the `T` out, `Option<T>` has many methods ([docs][docs]<!-- ignore
-->), which are well worth learning. The general tool is `match`: it runs
different code per variant, and the `Some` arm can use the inner value.

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html
