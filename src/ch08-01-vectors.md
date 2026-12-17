## Storing Lists of Values with Vectors

`Vec<T>` stores values of **one type** contiguously in memory. Examples: lines of
a file, prices in a shopping cart.

### Creating a New Vector

<Listing number="8-1" caption="Creating a new, empty vector to hold values of type `i32`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

An empty vector needs a type annotation, because there are no elements to infer
`T` from. `Vec<T>` is generic (Chapter 10) and the element type goes in angle
brackets. Usually you start with values and let the type be inferred, using the
`vec!` macro. Here `T` is `i32`, the default integer type (see [“Data
Types”][data-types]<!-- ignore -->):

<Listing number="8-2" caption="Creating a new vector containing values">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

### Updating a Vector

`push` appends. The vector must be `mut`. The element type is inferred from the
pushed values:

<Listing number="8-3" caption="Using the `push` method to add values to a vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

### Reading Elements of Vectors

There are two ways to read an element (types annotated for clarity):

<Listing number="8-4" caption="Using indexing syntax and using the `get` method to access an item in a vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

- `&v[2]` gives a reference to the third element (indices start at 0).
- `v.get(2)` returns an `Option<&T>`, to be handled with `match` or similar.

They differ when the index is out of range:

<Listing number="8-5" caption="Attempting to access the element at index 100 in a vector containing five elements">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

- `[]` **panics**. Use it when an out-of-range index should crash the program
  (like `.at()`, but with a panic instead of an exception).
- `get` returns **`None`**. Use it when out-of-range access can happen normally,
  for example with an index typed by a user. You can then tell them how many
  items there are and ask again instead of crashing on a typo.

The borrow checker keeps references into a vector valid. This fails because it
holds an immutable reference to the first element, then pushes, then uses the
reference again:

<Listing number="8-6" caption="Attempting to add an element to a vector while holding a reference to an item">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

Why should pushing at the end matter to a reference to the first element?
Because `push` may need to reallocate and copy the elements to new memory,
leaving `first` pointing to freed memory. This is the classic C++
`std::vector` iterator- and reference-invalidation bug, rejected at compile
time.

> Note: For implementation details of `Vec<T>`, see [“The
> Rustonomicon”][nomicon].

### Iterating Over the Values in a Vector

Immutable references to each element:

<Listing number="8-7" caption="Printing each element in a vector by iterating over the elements using a `for` loop">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

Mutable references, adding 50 to each element:

<Listing number="8-8" caption="Iterating over mutable references to elements in a vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

`*i += 50`: you must dereference with `*` to modify the value behind a `&mut`
(see [“Following the Reference to the Value”][deref]<!-- ignore -->).

Iteration is safe because the `for` loop holds a reference to the whole vector.
Inserting or removing elements in the loop body is a compile error, like the
one in Listing 8-6.

### Using an Enum to Store Multiple Types

To store values of different types, wrap them in an enum, since all variants
share the enum’s type. Example: a spreadsheet row with integer, float, and
string cells:

<Listing number="8-9" caption="Defining an enum to store values of different types in one vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Rust must know the element types at compile time, to know how much heap memory
each element needs, and the allowed types must be explicit so operations on the
elements can’t fail on an unexpected type. `match` then guarantees every case
is handled. If the set of types isn’t known when you write the program, use a
trait object instead (Chapter 18). (Enum is like `std::variant`; trait object is
like a vector of base-class pointers.)

See [the API documentation][vec-api]<!-- ignore --> for the many other methods,
for example `pop`, which removes and returns the last element.

### Dropping a Vector Drops Its Elements

<Listing number="8-10" caption="Showing where the vector and its elements are dropped">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

When a vector goes out of scope, it and all its elements are dropped. The borrow
checker ensures references to its contents are only used while the vector is
valid.

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator
