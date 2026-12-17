## Advanced Functions and Closures

Function pointers and returning closures.

### Function Pointers

Regular functions can be passed to functions too, which is handy when you
already have a function and don’t want to write a new closure. Functions coerce
to the type **`fn`** (lowercase _f_), the **function pointer** type. Don’t
confuse it with the `Fn` closure trait. The syntax is like that for closures.
`do_twice` takes a pointer to any function from `i32` to `i32` plus an `i32`
`arg`, calls `f` twice with `arg`, and adds the results. `main` passes
`add_one` and `5`:

<Listing number="20-28" file-name="src/main.rs" caption="Using the `fn` type to accept a function pointer as an argument">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

It prints `The answer is: 12`. `f: fn(i32) -> i32` can be called in the body,
and `main` passes the function name `add_one` directly.

- **`fn` is a type, not a trait**, so it is used directly as the parameter
  type, with no generic parameter bounded by an `Fn` trait. It is like a C
  function pointer, and it can’t carry captured state.
- **Function pointers implement all three closure traits** (`Fn`, `FnMut`,
  `FnOnce`), so a function pointer can always be passed where a closure is
  expected. Prefer writing functions with a generic type and a closure-trait
  bound, so they accept both functions and closures.
- **Accept only `fn`** when interfacing with external code that has no
  closures: C functions can take functions as arguments, but C has no closures.

Either a closure or a named function works with `Iterator::map`. Converting
numbers to strings with a closure:

<Listing number="20-29" caption="Using a closure with the `map` method to convert numbers to strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

Or with a named function:

<Listing number="20-30" caption="Using the `String::to_string` function with the `map` method to convert numbers to strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

This needs the fully qualified syntax from [“Advanced
Traits”][advanced-traits]<!-- ignore --> because several functions are named
`to_string`. This one is `ToString::to_string`, which the standard library
implements for every `Display` type.

**Enum variant names are also initializer functions** (see [“Enum
Values”][enum-values]<!-- ignore -->). They can be used as function pointers
that implement the closure traits, and so passed to methods that take closures:

<Listing number="20-31" caption="Using an enum initializer with the `map` method to create a `Status` instance from numbers">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

Each `u32` in the range becomes a `Status::Value` through that variant’s
initializer function. The closure and named-function styles **compile to the
same code**, so use whichever is clearer.

### Returning Closures

Closures are represented by traits, so **you can’t return one directly**.
Usually, when returning a trait, you can return the concrete type that
implements it instead. Closures, however, have no concrete type you can name and
return. And `fn` can’t be the return type if the closure captures any values
from its scope, for example. The usual answer is **`impl Trait`** (Chapter 10),
which works for any function type using `Fn`, `FnOnce`, or `FnMut`:

<Listing number="20-32" caption="Returning a closure from a function using the `impl Trait` syntax">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

But **each closure is its own distinct type** (see [“Inferring and Annotating
Closure Types”][closure-types]<!-- ignore -->). Working with several functions
that share a signature but differ in implementation requires a trait object:

<Listing file-name="src/main.rs" number="20-33" caption="Creating a `Vec<T>` of closures defined by functions that return `impl Fn` types">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

`returns_closure` and `returns_initialized_closure` both return
`impl Fn(i32) -> i32`, but the closures they return are different, even though
they implement the same type:

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

Every returned `impl Trait` is a unique **opaque type**. You can’t see into what
Rust builds, nor guess the generated type and write it yourself. So two
functions whose closures both implement `Fn(i32) -> i32` still return distinct
opaque types, just as distinct async blocks get distinct concrete types even
with the same output type (see [“The `Pin` Type and the `Unpin`
Trait”][future-types]<!-- ignore -->). The fix, as before, is a trait object:

<Listing number="20-34" caption="Creating a `Vec<T>` of closures defined by functions that return `Box<dyn Fn>` so that they have the same type">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

This compiles. More on trait objects: [“Using Trait Objects To Abstract over
Shared Behavior”][trait-objects]<!-- ignore -->. Next: macros.

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
