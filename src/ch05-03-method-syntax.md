## Methods

Methods are functions defined in the context of a struct, an enum ([Chapter
6][enums]<!-- ignore -->), or a trait object ([Chapter 18][trait-objects]<!--
ignore -->). Their first parameter is always `self`, the instance they are
called on. Unlike C++ `this` or Kotlin’s implicit receiver, `self` is explicit.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### Method Syntax

<Listing number="5-13" file-name="src/main.rs" caption="Defining an `area` method on the `Rectangle` struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

- Everything in an `impl Rectangle { … }` (implementation) block is associated
  with `Rectangle`. Methods live in `impl` blocks, separate from the data
  definition.
- `&self` is short for `self: &Self`. Inside an `impl`, `Self` is an alias for
  the implementing type.
- The receiver works like any other parameter:
  - `&self` borrows immutably (like a C++ `const` member function).
  - `&mut self` borrows mutably.
  - `self` takes ownership. This is rare, and typically used when the method
    transforms `self` into something else and the caller must not use the
    original afterwards. It is similar to a C++ `&&`-qualified member function,
    but enforced.
- Call it with method syntax: `rect1.area()`.

Why methods rather than functions: method-call syntax, no need to repeat the
type of `self`, and organization. All of a type’s capabilities sit in its
`impl` blocks.

A method may share a name with a field:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

`rect1.width()` is the method and `rect1.width` is the field. A method that only
returns the field of the same name is a _getter_. Rust does **not** generate
getters, unlike Kotlin properties. Getters let you keep a field private and
expose read-only access through a public method (see [Chapter 7][public]<!--
ignore -->).

> ### Where’s the `->` Operator?
>
> In C and C++, `object->something()` means `(*object).something()`. Rust has
> no `->`. Instead it has _automatic referencing and dereferencing_, one of the
> few places Rust does this implicitly. In `object.something()`, Rust inserts
> `&`, `&mut`, or `*` as needed to match the method’s receiver. These are the
> same:
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
> (&p1).distance(&p2);
> ```
>
> This works because the receiver type says exactly whether a method reads
> (`&self`), mutates (`&mut self`), or consumes (`self`). Implicit borrowing of
> method receivers is a big part of what makes ownership ergonomic in practice.

### Methods with More Parameters

Goal: `rect1.can_hold(&rect2)` returns `true` if `rect2` fits completely inside
`self`:

<Listing number="5-14" file-name="src/main.rs" caption="Using the as-yet-unwritten `can_hold` method">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

Expected output (`rect3` is wider than `rect1`):

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

The parameter is `&Rectangle`. It only reads `rect2`, and `main` keeps
ownership. Extra parameters go after `self` and work like normal function
parameters:

<Listing number="5-15" file-name="src/main.rs" caption="Implementing the `can_hold` method on `Rectangle` that takes another `Rectangle` instance as a parameter">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

### Associated Functions

Every function in an `impl` block is an _associated function_. Those without
`self` are not methods; they’re like C++ static member functions or Kotlin
companion-object functions (for example `String::from`). They are often
constructors. The name `new` is a convention, not a language feature, and Rust
has no constructors as such. Here is `square`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

`Self` in the return type and the body is an alias for the type after `impl`,
here `Rectangle`. Call it with `::`: `let sq = Rectangle::square(3);`. The same
`::` syntax is used for module namespaces ([Chapter 7][modules]<!-- ignore
-->).

### Multiple `impl` Blocks

A type can have any number of `impl` blocks. This is equivalent to Listing 5-15:

<Listing number="5-16" caption="Rewriting Listing 5-15 using multiple `impl` blocks">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

There is no reason to split them here. Multiple blocks become useful with
generics and traits (Chapter 10).

## Summary

Structs give named, related data a domain type. `impl` blocks hold associated
functions, and methods are associated functions that take `self` to define
instance behavior. Enums are the other tool for custom types.

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
