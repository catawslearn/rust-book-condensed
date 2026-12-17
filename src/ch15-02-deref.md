<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

## Treating Smart Pointers Like Regular References

Implementing `Deref` customizes the _dereference operator_ `*` (not
multiplication or the glob operator). Then code written for references also
works with smart pointers. This section covers `*` on references, a custom
`Box`-like type that `*` doesn’t work on at first, `Deref` to fix that, and
_deref coercion_.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

### Following the Reference to the Value

A reference is a pointer, which you can think of as an arrow to a value stored
elsewhere. `*` follows it:

<Listing number="15-6" file-name="src/main.rs" caption="Using the dereference operator to follow a reference to an `i32` value">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

`y = &x`. Asserting on the value requires `*y`, which follows the reference
(hence _dereference_) to the integer. `assert_eq!(5, y);` fails:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

A number and a reference to a number are different types and can’t be compared.
Unlike C++ references, Rust references are not transparent aliases. They must be
dereferenced explicitly, except where auto-deref applies (method calls, `.`
field access, and the coercions below).

### Using `Box<T>` Like a Reference

<Listing number="15-7" file-name="src/main.rs" caption="Using the dereference operator on a `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

`y` is now a box pointing to a **copy** of `x`, not a reference to `x`, and `*y`
works the same way. What makes that possible is shown next with a custom box.

### Defining Our Own Smart Pointer

> Note: Unlike the real `Box<T>`, `MyBox<T>` doesn’t store its data on the
> heap. The example is about `Deref`, so pointer-like behavior matters, not
> where the data lives.

`Box<T>` is ultimately a tuple struct with one element, so `MyBox<T>` is
defined the same way, with a matching `new`:

<Listing number="15-8" file-name="src/main.rs" caption="Defining a `MyBox<T>` type">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

`MyBox<T>(T)` is generic over `T` so it can hold any type, and `MyBox::new(x)`
wraps `x`. Using it in place of `Box`:

<Listing number="15-9" file-name="src/main.rs" caption="Attempting to use `MyBox<T>` in the same way we used references and `Box<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

`MyBox` can’t be dereferenced until it implements `Deref`.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

### Implementing the `Deref` Trait

As in [“Implementing a Trait on a Type”][impl-trait]<!-- ignore -->, implement
the required methods. `Deref` has one, `deref`, which borrows `self` and
returns a reference to the inner data:

<Listing number="15-10" file-name="src/main.rs" caption="Implementing `Deref` on `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

- `type Target = T;` is an associated type, a slightly different way of
  declaring a generic parameter (Chapter 20).
- `&self.0` returns a reference to the first field of the tuple struct (see
  [“Creating Different Types with Tuple Structs”][tuple-structs]<!-- ignore
  -->). Listing 15-9 now compiles and its assertions pass.

Without `Deref`, the compiler can dereference only `&` references. With it, the
compiler can call `deref` on any implementing type to get a reference it knows
how to dereference. `*y` in Listing 15-9 actually runs:

```rust,ignore
*(y.deref())
```

- Rust rewrites `*` as a call to `deref` followed by a plain dereference, so
  you don’t have to think about whether to call `deref`. Code works the same
  with a reference or a `Deref` type.
- `deref` returns a **reference**, and the outer `*` is still needed, because
  of ownership. Returning the value itself would move it out of `self`, and
  usually you don’t want to take ownership of the inner value when using `*`.
- The rewrite happens **once** per `*` in the code and doesn’t recurse
  infinitely. The result here is an `i32`, matching the `5` in `assert_eq!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

### Using Deref Coercion in Functions and Methods

_Deref coercion_ converts a reference to a type that implements `Deref` into a
reference to another type. For example, `&String` becomes `&str`, because
`String` implements `Deref` returning `&str`.

- It applies to **arguments of functions and methods**, and only for types that
  implement `Deref`.
- It happens automatically when the argument’s reference type doesn’t match the
  parameter type. A chain of `deref` calls converts the provided type into the
  needed one.
- It exists so callers need fewer explicit `&` and `*`, and so more code works
  with both references and smart pointers.

It is a narrow, Deref-only form of implicit conversion. Rust has no user-defined
implicit conversions like C++ converting constructors.

<Listing number="15-11" file-name="src/main.rs" caption="A `hello` function that has the parameter `name` of type `&str`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

`hello("Rust")` works directly. With deref coercion, so does `&MyBox<String>`:

<Listing number="15-12" file-name="src/main.rs" caption="Calling `hello` with a reference to a `MyBox<String>` value, which works because of deref coercion">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

`&MyBox<String>` becomes `&String` through our `deref`. The standard library
implements `Deref` for `String` returning a string slice (see the `Deref` API
docs), so a second `deref` gives `&str`, matching `hello`’s signature. Without
deref coercion you would write:

<Listing number="15-13" file-name="src/main.rs" caption="The code we would have to write if Rust didn’t have deref coercion">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

`(*m)` gives the `String`, and `&...[..]` takes a slice of the whole string.
All those symbols make the code harder to read, write, and understand. The
number of `deref` calls needed is worked out **at compile time**, so deref
coercion has no runtime cost.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

### Handling Deref Coercion with Mutable References

`DerefMut` overrides `*` on mutable references, as `Deref` does on immutable
ones. Rust performs deref coercion in three cases:

1. From `&T` to `&U` when `T: Deref<Target=U>`
2. From `&mut T` to `&mut U` when `T: DerefMut<Target=U>`
3. From `&mut T` to `&U` when `T: Deref<Target=U>`

- Cases 1 and 2 are the same coercion for shared and mutable references.
- Case 3: a mutable reference can coerce to an immutable one, but **never the
  reverse**. A `&mut` is guaranteed to be the only reference to the data, so
  turning one `&mut` into one `&` can’t break the borrowing rules. Turning a `&`
  into a `&mut` would require that `&` to be the only reference, which the
  borrowing rules don’t guarantee.

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
