# Generic Types, Traits, and Lifetimes

_Generics_ are abstract stand-ins for concrete types or other properties. You
can describe how they behave and relate without knowing what will replace them.
You have already used `Option<T>`, `Vec<T>`, `HashMap<K, V>`, and `Result<T, E>`.
This chapter covers:

- Generic functions, structs, enums, and methods.
- _Traits_: shared behavior. Combined with generics, they constrain a type
  parameter to types that have certain behavior.
- _Lifetimes_: a kind of generic that tells the compiler how references relate,
  so it can verify borrows in more situations.

Compared with what you know: generics compile like C++ templates
(monomorphized, zero cost), but a generic body is **type-checked once, against
the declared bounds**, like C++20 concepts, not at instantiation. Unlike Kotlin,
there is no type erasure.

## Removing Duplication by Extracting a Function

First, plain function extraction, which generics then apply to types. Finding
the largest number in a list:

<Listing number="10-1" file-name="src/main.rs" caption="Finding the largest number in a list of numbers">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

`largest` holds a reference to the first element and is replaced whenever a
larger element is found. The result is 100. Doing this for two lists by
duplicating the code is tedious and error-prone, since every change must be
made twice:

<Listing number="10-2" file-name="src/main.rs" caption="Code to find the largest number in *two* lists of numbers">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Extracted into a function over any `&[i32]`:

<Listing number="10-3" file-name="src/main.rs" caption="Abstracted code to find the largest number in two lists">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

The steps:

1. Identify duplicate code.
1. Extract the duplicate code into the body of the function, and specify the
   inputs and return values of that code in the function signature.
1. Update the two instances of duplicated code to call the function instead.

Generics apply the same steps to types. Next: one function for both `&[i32]` and
`&[char]`.
