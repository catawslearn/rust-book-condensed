## Generic Data Types

Generics can be used in function signatures, structs, enums, and methods, at no
runtime cost.

### In Function Definitions

Two functions that differ only in their types:

<Listing number="10-4" file-name="src/main.rs" caption="Two functions that differ only in their names and in the types in their signatures">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

Type parameters are declared in `<>` between the function name and the
parameter list, before they are used. By convention their names are short and
UpperCamelCase, usually `T`:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

This reads “`largest` is generic over some type `T`”: it takes a slice of `T`
and returns a `&T`. It doesn’t compile yet:

<Listing number="10-5" file-name="src/main.rs" caption="The `largest` function using generic type parameters; this doesn’t compile yet">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

The body must work for **every possible `T`**, and not every type can be
compared with `>`. (In C++ this template would compile until you instantiate it
with a type that has no `operator>`.) The fix, as the help text says, is to
restrict `T` to types implementing the `std::cmp::PartialOrd` trait (see
Appendix C). `i32` and `char` both implement it. Traits come in the next
section.

### In Struct Definitions

<Listing number="10-6" file-name="src/main.rs" caption="A `Point<T>` struct that holds `x` and `y` values of type `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

Declare the parameter after the struct name, then use it in field types. With
one parameter, `x` and `y` must be the **same** type:

<Listing number="10-7" file-name="src/main.rs" caption="The fields `x` and `y` must be the same type because both have the same generic data type `T`.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

`x: 5` fixes `T` as an integer, so `4.0` is a mismatch:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

Use two parameters to allow different types:

<Listing number="10-8" file-name="src/main.rs" caption="A `Point<T, U>` generic over two types so that `x` and `y` can be values of different types">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

You can have any number of type parameters, but more than a few hurts
readability and suggests the code should be split up.

### In Enum Definitions

```rust
enum Option<T> {
    Some(T),
    None,
}
```

`Option<T>` is generic over `T`: `Some` holds a `T`, and `None` holds nothing.
It expresses an optional value of any type. Multiple parameters work too:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`Ok` holds a `T` and `Err` an `E`. In Listing 9-3 those were `std::fs::File` and
`std::io::Error`. Whenever several struct or enum definitions differ only in the
types they hold, use generics.

### In Method Definitions

<Listing number="10-9" file-name="src/main.rs" caption="Implementing a method named `x` on the `Point<T>` struct that will return a reference to the `x` field of type `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

`impl<T> Point<T>`: `T` must be declared after `impl`, so Rust knows that the
`T` in `Point<T>` is a generic parameter and not a concrete type. The name may
differ from the one in the struct definition, but using the same name is
conventional. Methods in such an `impl` exist for every `Point<T>`, whatever
`T` is.

An `impl` for a **concrete** type, with nothing declared after `impl`, adds
methods only to that instantiation. Unlike a C++ specialization, it doesn’t
replace the generic definition; it only adds methods:

<Listing number="10-10" file-name="src/main.rs" caption="An `impl` block that only applies to a struct with a particular concrete type for the generic type parameter `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

Only `Point<f32>` has `distance_from_origin`, the distance from (0.0, 0.0),
which uses operations available only on floating-point types.

Methods can have their own type parameters, separate from the struct’s:

<Listing number="10-11" file-name="src/main.rs" caption="A method that uses generic types that are different from its struct’s definition">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

`p1` is `Point<i32, f64>` (`5`, `10.4`) and `p2` is `Point<&str, char>`
(`"Hello"`, `c`). `p1.mixup(p2)` takes `x` from `self` and `y` from the
argument, giving `Point<i32, char>`, which prints `p3.x = 5, p3.y = c`. `X1` and
`Y1` are declared after `impl` because they belong to the struct. `X2` and `Y2`
are declared after `fn mixup` because only the method uses them.

### Performance of Code Using Generics

Generics cost nothing at runtime. Rust uses _monomorphization_: at compile time
it generates specialized code for each concrete type the generic code is used
with, the reverse of the steps used to write Listing 10-5. This is the same as
C++ template instantiation.

```rust
let integer = Some(5);
let float = Some(5.0);
```

The compiler sees `Option<i32>` and `Option<f64>` and expands the definition
into two, roughly like this (the real names differ):

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

The result runs exactly as if each definition had been written by hand.
