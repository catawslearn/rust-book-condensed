## Characteristics of Object-Oriented Languages

There is no consensus on what makes a language object oriented. Rust draws on
many paradigms, including OOP (and functional programming, Chapter 13).
Arguably, OOP languages share objects, encapsulation, and inheritance. Here is
how Rust handles each.

### Objects Contain Data and Behavior

The Gang of Four book (_Design Patterns: Elements of Reusable Object-Oriented
Software_, by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides,
Addison-Wesley, 1994), a catalog of OO design patterns, defines it:

> Object-oriented programs are made up of objects. An **object** packages both
> data and the procedures that operate on that data. The procedures are
> typically called **methods** or **operations**.

By that definition Rust is object oriented. Structs and enums hold data, and
`impl` blocks give them methods. They aren’t _called_ objects, but they provide
the same functionality.

### Encapsulation That Hides Implementation Details

_Encapsulation_ means code using an object can’t access its implementation
details. It interacts only through the public API and can’t reach into the
internals to change data or behavior directly. The internals can then be
refactored without changing the code that uses the object. In Rust, `pub`
controls this (Chapter 7), and everything is private by default. Example: a
collection that caches the average of its `i32` values, so it doesn’t have to be
computed on demand:

<Listing number="18-1" file-name="src/lib.rs" caption="An `AveragedCollection` struct that maintains a list of integers and the average of the items in the collection">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

The struct is `pub` and its fields are private. That matters because the average
must be updated whenever the list changes:

<Listing number="18-2" file-name="src/lib.rs" caption="Implementations of the public methods `add`, `remove`, and `average` on `AveragedCollection`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

- `add`, `remove`, and `average` are the only ways to access or modify the data.
  `add` and `remove` call the private `update_average` to keep `average` in
  sync.
- With `list` private, external code can’t change it directly and leave
  `average` out of sync. `average()` gives read-only access to the cached
  value.
- The representation can change later, for example to a `HashSet<i32>` instead
  of a `Vec<i32>`. As long as the public method signatures stay the same,
  callers don’t change. If `list` were public, they would probably have to,
  since `HashSet<i32>` and `Vec<i32>` have different methods for adding and
  removing items.

If encapsulation is required for OOP, Rust has it: choosing what is `pub` hides
implementation details.

### Inheritance as a Type System and as Code Sharing

_Inheritance_ lets an object take on another object’s definition, gaining the
parent’s data and behavior without redefining them. If OOP requires it, Rust
isn’t object oriented: **a struct can’t inherit a parent struct’s fields and
method implementations** (short of using a macro). Rust offers other tools
depending on why you would reach for inheritance:

1. **Code reuse.** Default trait method implementations (Listing 10-14) give
   every implementor `summarize` without extra code, like a method inherited
   from a parent class. Implementors can override the default, like a child
   class overriding a parent’s method. Data fields aren’t inherited; use
   composition for those.
2. **Type-system substitutability**: using a child type wherever the parent is
   expected. This is _polymorphism_, substituting multiple objects for each
   other at runtime when they share certain characteristics.

> ### Polymorphism
>
> To many people polymorphism means inheritance, but it is more general: code
> that works with data of multiple types. With inheritance, those types are
> generally subclasses.
>
> Rust instead uses generics to abstract over types and trait bounds to
> constrain what they must provide. This is sometimes called _bounded
> parametric polymorphism_.

Rust makes different trade-offs by not offering inheritance:

- Inheritance often shares more code than necessary. Subclasses get **all** of
  the parent’s characteristics whether they should or not, which makes designs
  less flexible.
- Methods can end up callable on subclasses where they make no sense or cause
  errors.
- Some languages allow only _single inheritance_ (a subclass inherits from one
  class), restricting designs further.

For runtime polymorphism, Rust uses **trait objects** instead, which are
covered next.
