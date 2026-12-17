## Advanced Traits

Details of traits beyond [“Defining Shared Behavior with
Traits”][traits]<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### Defining Traits with Associated Types

An _associated type_ ties a type placeholder to a trait so that the trait’s
method signatures can use it. Each implementor specifies the concrete type for
its implementation. The trait can thus use types it doesn’t know until it is
implemented. This is like a C++ trait member `typedef`, e.g.
`iterator_traits<It>::value_type`. Associated types are used less than the
features in the rest of the book but more than most others in this chapter.
`Iterator` is the standard example:

<Listing number="20-13" caption="The definition of the `Iterator` trait that has an associated type `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

`Item` is a placeholder, and `next` returns `Option<Self::Item>`. Implementors
choose the concrete `Item`. This looks similar to generics, which also let a
function work without naming specific types. To see the difference, here is an
implementation on `Counter` with `Item = u32`:

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

So why not define `Iterator` with a generic parameter?

<Listing number="20-14" caption="A hypothetical definition of the `Iterator` trait using generics">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

- **Generic parameter**: the types must be annotated in each implementation,
  and the trait can be implemented for a type **many times** with different
  type arguments (`Iterator<String> for Counter`, and so on). Every call to
  `next` on `Counter` would then need a type annotation to choose the
  implementation.
- **Associated type**: a trait can be implemented on a type **only once**.
  There is one `impl Iterator for Counter`, so `Item` is chosen once, and calls
  to `next` don’t need to say they want `u32`s.
- Associated types are **part of the trait’s contract**: implementors must
  supply one. Give them names that describe how the type is used, and document
  them in the API docs.

Rule of thumb: use an associated type when the type is determined by the
implementor, and a generic parameter when one type can sensibly implement the
trait several ways.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### Using Default Generic Parameters and Operator Overloading

A generic type parameter can have a **default concrete type**, written
`<PlaceholderType=ConcreteType>`, so implementors don’t have to specify one if
the default works. This is very useful for **operator overloading**, which
customizes an operator such as `+` in particular situations.

Rust doesn’t let you create new operators or overload arbitrary ones. You can
overload only the operations listed in `std::ops`, by implementing the
corresponding traits. (C++ `operator+` becomes `impl Add`.) Here `+` is
overloaded for `Point` by implementing `Add`:

<Listing number="20-15" file-name="src/main.rs" caption="Implementing the `Add` trait to overload the `+` operator for `Point` instances">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

`add` adds the `x`s and the `y`s to make a new `Point`. The associated type
`Output` is the type `add` returns. The `Add` definition, with its default:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

`Rhs=Self` is a **default type parameter**. `Rhs` (“right-hand side”) is the
type of `add`’s `rhs` parameter, and if an implementation doesn’t specify it,
it defaults to `Self`, the implementing type. `Point` used the default because
it adds two `Point`s.

Customizing `Rhs`: `Millimeters` and `Meters` hold values in different units.
Wrapping an existing type thinly in another struct like this is the **newtype
pattern** (see [“Implementing External Traits with the Newtype
Pattern”][newtype]<!-- ignore -->). Adding meters to millimeters should convert
correctly:

<Listing number="20-16" file-name="src/lib.rs" caption="Implementing the `Add` trait on `Millimeters` to add `Millimeters` and `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

`impl Add<Meters>` sets `Rhs` instead of using the default `Self`.

Default type parameters are used in two main ways:

1. To extend a type without breaking existing code
2. To allow customization in specific cases most users won’t need

`Add` is an example of (2): you usually add two values of the same type, and
the default saves that boilerplate while still allowing more. (1) is the
reverse: adding a type parameter **with a default** to an existing trait
extends it without breaking existing implementations.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### Disambiguating Between Identically Named Methods

Two traits can have methods with the same name, a type can implement both, and
the type can also have its own inherent method with that name. Then you must
say which one you mean. Here `Pilot` and `Wizard` both have `fly`, both are
implemented on `Human`, and `Human` has its own `fly`, each doing something
different:

<Listing number="20-17" file-name="src/main.rs" caption="Two traits are defined to have a `fly` method and are implemented on the `Human` type, and a `fly` method is implemented on `Human` directly.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

By default, `person.fly()` calls the method **implemented directly on the type**:

<Listing number="20-18" file-name="src/main.rs" caption="Calling `fly` on an instance of `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

It prints `*waving arms furiously*`. To call a trait’s version, put the trait
name in front:

<Listing number="20-19" file-name="src/main.rs" caption="Specifying which trait’s `fly` method we want to call">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

`Pilot::fly(&person)` picks the implementation. `Human::fly(&person)` is
equivalent to `person.fly()`, just longer when there is nothing to
disambiguate.

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

Because `fly` takes `self`, if two _types_ implemented one _trait_, Rust could
pick the implementation from the type of `self`. **Associated functions that
aren’t methods have no `self`**, so when several types or traits define
non-method functions with the same name, Rust doesn’t always know which type you
mean unless you use **fully qualified syntax**. Example: an animal shelter names
every puppy Spot. `Dog` has an inherent associated function `baby_name`, and it
also implements the `Animal` trait, whose `baby_name` expresses that baby dogs
are called puppies:

<Listing number="20-20" file-name="src/main.rs" caption="A trait with an associated function and a type with an associated function of the same name that also implements the trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

`Dog::baby_name()` calls the inherent function:

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

The goal was `A baby dog is called a puppy`, from the `Animal` implementation.
The trait-prefix approach from Listing 20-19 doesn’t work here:

<Listing number="20-21" file-name="src/main.rs" caption="Attempting to call the `baby_name` function from the `Animal` trait, but Rust doesn’t know which implementation to use">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

`Animal::baby_name` has no `self`, and other types could implement `Animal`, so
Rust can’t tell which implementation is meant:

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

Fully qualified syntax, `<Dog as Animal>::baby_name()`, says to treat `Dog` as
an `Animal` for this call:

<Listing number="20-22" file-name="src/main.rs" caption="Using fully qualified syntax to specify that we want to call the `baby_name` function from the `Animal` trait as implemented on `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

In general:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Non-method associated functions have no `receiver`, only the other arguments.
Fully qualified syntax works for any function or method call, but you may omit
any part Rust can work out from the rest of the program. It is only needed when
several implementations share a name and Rust needs help choosing.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### Using Supertraits

A trait can require that implementors also implement another trait, so that its
own definition can use the other trait’s associated items. The required trait
is a **supertrait**. This resembles interface inheritance in Kotlin
(`interface A : B`), but it is only a requirement and no implementation is
inherited. Example: `OutlinePrint::outline_print` prints a value framed in
asterisks. For a `Point` whose `Display` gives `(x, y)`, with `x = 1` and
`y = 3`:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

The implementation needs `Display`, so declare `trait OutlinePrint: Display`.
This is like putting a trait bound on the trait:

<Listing number="20-23" file-name="src/main.rs" caption="Implementing the `OutlinePrint` trait that requires the functionality from `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

Because `Display` is required, `to_string`, which is automatically implemented
for every `Display` type, is available. Without `: Display`, the error would be
that no method named `to_string` was found for `&Self` in the current scope.
Implementing `OutlinePrint` for a `Point` that lacks `Display`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

The fix is to implement `Display` for `Point`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

Now `impl OutlinePrint for Point` compiles, and `outline_print` draws the
asterisk frame.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### Implementing External Traits with the Newtype Pattern

The **orphan rule** (see [“Implementing a Trait on a
Type”][implementing-a-trait-on-a-type]<!-- ignore -->) allows implementing a
trait on a type only if the trait, the type, or both are local to your crate.
The **newtype pattern** gets around it: a one-field tuple struct (see
[“Creating Different Types with Tuple Structs”][tuple-structs]<!-- ignore -->)
that thinly wraps the type. The wrapper is local, so the trait can be
implemented on it. The term _newtype_ comes from Haskell. There is **no runtime
cost**: the wrapper is elided at compile time.

Example: `Display` on `Vec<T>` is forbidden directly, since both are external.
Wrap it:

<Listing number="20-24" file-name="src/main.rs" caption="Creating a `Wrapper` type around `Vec<String>` to implement `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

`self.0` accesses the inner `Vec<T>`, item 0 of the tuple struct.

The downside: `Wrapper` is a new type and **lacks the inner value’s methods**.

- To treat it exactly like a `Vec<T>`, implement each method on `Wrapper` and
  delegate to `self.0`.
- To get every method of the inner type, implement **`Deref`** on `Wrapper` to
  return the inner value (see [“Treating Smart Pointers Like Regular
  References”][smart-pointer-deref]<!-- ignore -->).
- To restrict its behavior, implement only the methods you want, by hand.

Newtypes are useful even without traits, as the next section on advanced types
shows.

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
