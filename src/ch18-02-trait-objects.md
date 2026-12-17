<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

## Using Trait Objects to Abstract over Shared Behavior

A vector holds one type. Listing 8-9 worked around that with the
`SpreadsheetCell` enum, whose variants held integers, floats, or text, so one
vector could represent a row of cells. That works when the set of types is
**fixed and known at compile time**. Sometimes library users need to **extend**
the set of types instead.

Example: a library crate `gui` iterates over a list of items and calls `draw` on
each one, a common GUI technique. It provides some types, such as `Button` and
`TextField`, and users add their own drawable types, perhaps an `Image` or a
`SelectBox`. The library can’t know every type in advance. It only needs to
store values of different types and call `draw` on each, without knowing what
`draw` does. With inheritance you would define a `Component` base class with a
virtual `draw`, have `Button`, `Image`, and `SelectBox` inherit and override it,
and treat everything as a `Component`. Rust has no inheritance, so it needs a
different structure.

### Defining a Trait for Common Behavior

Define a `Draw` trait and use a vector of **trait objects**.

- A _trait object_ points to an instance of a type implementing the trait
  **and** to a table for looking up that type’s trait methods at runtime. It is
  a **fat pointer** (data pointer plus vtable pointer), not a vptr stored inside
  the object as in C++.
- Syntax: some pointer (a reference or `Box<T>`), then `dyn`, then the trait:
  `&dyn Draw`, `Box<dyn Draw>`. Why it must be behind a pointer: [“Dynamically
  Sized Types and the `Sized` Trait”][dynamically-sized]<!-- ignore -->.
- It can be used in place of a generic or concrete type. The compiler checks
  that every value used there implements the trait, so the set of possible
  types needn’t be known at compile time.

Rust doesn’t call structs and enums “objects” because data (fields) and
behavior (`impl` blocks) are kept separate, whereas other languages often
combine them into one concept called an object. Trait objects differ from
objects in other languages too: **you can’t add data to a trait object**. Their
specific purpose is abstraction over shared behavior, so they are less general
than other languages’ objects.

<Listing number="18-3" file-name="src/lib.rs" caption="Definition of the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

`components: Vec<Box<dyn Draw>>` is a trait object type, standing in for any
type in a `Box` that implements `Draw`:

<Listing number="18-4" file-name="src/lib.rs" caption="Definition of the `Screen` struct with a `components` field holding a vector of trait objects that implement the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

<Listing number="18-5" file-name="src/lib.rs" caption="A `run` method on `Screen` that calls the `draw` method on each component">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

Compare a generic version. A type parameter is replaced by **one** concrete type
at a time, while trait objects allow **many** concrete types at runtime:

<Listing number="18-6" file-name="src/lib.rs" caption="An alternate implementation of the `Screen` struct and its `run` method using generics and trait bounds">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

Here a `Screen` holds all `Button`s or all `TextField`s. For **homogeneous**
collections, generics are preferable because they are monomorphized to the
concrete types at compile time. With trait objects, one `Screen` can hold both
a `Box<Button>` and a `Box<TextField>`. Runtime cost is discussed below.

### Implementing the Trait

A real GUI implementation is beyond this book, so `draw` bodies do nothing
useful. A `Button` might have `width`, `height`, and `label`:

<Listing number="18-7" file-name="src/lib.rs" caption="A `Button` struct that implements the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

Each component has its own fields (a `TextField` might add a `placeholder`) and
its own `draw` code. Types can also have methods outside the trait in separate
`impl` blocks, such as `Button`’s click handling, which doesn’t apply to
`TextField`. A user crate adds a `SelectBox` with `width`, `height`, and
`options`:

<Listing number="18-8" file-name="src/main.rs" caption="Another crate using `gui` and implementing the `Draw` trait on a `SelectBox` struct">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

The user’s `main` builds a `Screen`, boxes a `SelectBox` and a `Button` into
trait objects, and calls `run`, which calls `draw` on each:

<Listing number="18-9" file-name="src/main.rs" caption="Using trait objects to store values of different types that implement the same trait">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

`Screen` was written without knowing about `SelectBox`, yet it draws one,
because `SelectBox` implements `Draw` and therefore has a `draw` method.

Caring only about which messages a value responds to, not its concrete type,
resembles **duck typing** in dynamically typed languages: if it walks like a
duck and quacks like a duck, it must be a duck. `run` doesn’t check whether a
component is a `Button` or a `SelectBox`; it just calls `draw`. `Box<dyn Draw>`
says that `Screen` needs values it can call `draw` on. The advantage over real
duck typing is that there is **no runtime check** for whether a method exists
and no risk of calling a missing one: code using values that don’t implement the
trait doesn’t compile.

<Listing number="18-10" file-name="src/main.rs" caption="Attempting to use a type that doesn’t implement the trait object’s trait">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

`String` doesn’t implement `Draw`. Either a different type was meant, or `Draw`
should be implemented for `String` so `Screen` can call `draw` on it.

<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

### Performing Dynamic Dispatch

Monomorphization (see [“Performance of Code Using
Generics”][performance-of-code-using-generics]<!-- ignore -->) generates
nongeneric functions and methods for each concrete type used, which gives
**static dispatch**: the compiler knows at compile time which method is called.
With **dynamic dispatch** the compiler can’t tell, so it emits code that works
out which method to call at runtime.

Trait objects **require dynamic dispatch**. The compiler doesn’t know every type
that might be used, so at runtime Rust follows the pointers inside the trait
object to find the method, just like a C++ virtual call.

- The lookup has a runtime cost that static dispatch doesn’t have.
- Dynamic dispatch prevents the compiler from inlining the method’s code, which
  in turn rules out some optimizations.
- There are rules about where dynamic dispatch can be used, called **dyn
  compatibility** (formerly “object safety”). They are out of scope here; see
  [the reference][dyn-compatibility]<!-- ignore -->. For example, methods that
  return `Self` or have generic type parameters can’t be called through
  `dyn Trait`.

In return you get the flexibility shown in Listings 18-5 and 18-9. It is a
trade-off.

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
