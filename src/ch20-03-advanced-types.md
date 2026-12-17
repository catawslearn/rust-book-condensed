## Advanced Types

Newtypes as types, type aliases (similar to newtypes but with slightly different
semantics), the `!` type, and dynamically sized types.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

### Type Safety and Abstraction with the Newtype Pattern

This assumes [“Implementing External Traits with the Newtype
Pattern”][newtype]<!-- ignore -->. Newtypes are also useful for:

- **Statically keeping values from being confused, and indicating units.**
  `Millimeters` and `Meters` in Listing 20-16 wrap `u32`. A function taking
  `Millimeters` won’t compile if called with `Meters` or a plain `u32`. (This
  is a strong typedef, which C++ lacks natively, or a Kotlin `value class`.)
- **Abstracting implementation details**: the new type can expose a public API
  different from the private inner type’s.
- **Hiding internal implementation**: a `People` type could wrap a
  `HashMap<i32, String>` mapping IDs to names. Users only see the public API,
  such as a method to add a name, and needn’t know names get `i32` IDs
  internally. This is a lightweight form of encapsulation (see [“Encapsulation
  that Hides Implementation
  Details”][encapsulation-that-hides-implementation-details]<!-- ignore -->).

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

### Type Synonyms and Type Aliases

`type` declares a **type alias**, another name for an existing type (like C++
`using X = Y;` or Kotlin `typealias`):

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

`Kilometers` is a **synonym** for `i32`, not a separate new type like
`Millimeters`/`Meters`. Its values are treated exactly as `i32`:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

So the two can be added together, and `Kilometers` can be passed where `i32`
is expected. You lose the newtype’s type checking: mixing up `Kilometers` and
`i32` produces no compiler error.

The main use is **reducing repetition**. A long type like

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

is tedious and error-prone to write in every signature and annotation:

<Listing number="20-25" caption="Using a long type in many places">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

<Listing number="20-26" caption="Introducing a type alias, `Thunk`, to reduce repetition">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

That is much easier to read and write. A meaningful name also communicates
intent: a _thunk_ is code to be evaluated later, which suits a stored closure.

Aliases are also common with `Result<T, E>`. I/O operations in `std::io` often
return a `Result` to handle failure, and `std::io::Error` represents all
possible I/O errors. Many `std::io` functions return `Result<T, E>` with `E`
being `std::io::Error`, for example in the `Write` trait:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

So `std::io` declares:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

`std::io::Result<T>` is a `Result<T, E>` with `E` filled in as
`std::io::Error`, and the `Write` signatures become:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

It makes code easier to write **and** gives a consistent interface across
`std::io`. Since it is just an alias for `Result<T, E>`, all `Result` methods
and `?` work with it.

### The Never Type That Never Returns

`!` is the **never type**, called the _empty type_ in type theory because it
has no values. It stands in for the return type of a function that never
returns:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

Read it as “`bar` returns never.” Such functions are **diverging functions**.
No value of type `!` can be created, so `bar` can never return (like C++
`[[noreturn]]` or Kotlin’s `Nothing`). What use is a type with no values?
Consider the guessing game’s Listing 2-5:

<Listing number="20-27" caption="A `match` with an arm that ends in `continue`">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

`match` arms must all have the same type (see [“The `match` Control Flow
Construct”][the-match-control-flow-construct]<!-- ignore -->), so this fails:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

`guess` would have to be both an integer and a string, but Rust requires it to
have exactly one type. So how could Listing 20-27 have one arm return `u32`
while another ends in `continue`?

- **`continue` has type `!`.** When working out `guess`’s type, Rust sees one
  arm of type `u32` and one of type `!`. Since `!` can never have a value, the
  type of `guess` is `u32`.
- Formally, **expressions of type `!` can be coerced into any other type**.
  `continue` produces no value; it moves control back to the top of the loop,
  so in the `Err` case `guess` is never assigned.

**`panic!` has type `!`** too. `Option<T>::unwrap`:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

`val` has type `T` and `panic!` has type `!`, so the `match` has type `T`. This
works because `panic!` produces no value; it ends the program, so in the `None`
case `unwrap` returns nothing.

**A `loop` with no `break`** also has type `!`:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

It never ends, so the expression’s value is `!`. With a `break`, it wouldn’t
be, because the loop would end at the `break`.

### Dynamically Sized Types and the `Sized` Trait

Rust must know certain details of every type, such as how much space a value
takes. That makes **dynamically sized types** (_DSTs_, or _unsized types_)
confusing at first: they let code work with values whose size is known only at
runtime.

**`str` itself (not `&str`) is a DST.** For example, the length of text a user
enters isn’t known until runtime. So you can’t create a variable of type `str`
or take an argument of type `str`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

Rust must know how much memory to allocate for any value of a type, and **all
values of a type must use the same amount of memory**. These two `str`s would
need the same size, but `s1` needs 12 bytes and `s2` needs 15. So no variable
can hold a DST.

The answer is `&str`. A slice (see [“String Slices”][string-slices]<!-- ignore
-->) stores the starting position and the length. A `&T` is a single value, the
address of the `T`. A `&str` is **two** values, the `str`’s address and its
length, so its size is known at compile time: twice the size of a `usize`,
however long the string it refers to.

- That is how DSTs are used in general: **an extra bit of metadata stores the
  size of the dynamic information**, making a fat pointer.
- **The golden rule**: values of a DST must always be **behind a pointer of
  some kind**.
- `str` works with any pointer: `&str`, `Box<str>`, `Rc<str>`.
- **Traits are DSTs too**, referred to by the trait’s name. That is why trait
  objects must be behind a pointer, such as `&dyn Trait` or `Box<dyn Trait>`
  (`Rc<dyn Trait>` works too; see [“Using Trait Objects to Abstract over Shared
  Behavior”][using-trait-objects-to-abstract-over-shared-behavior]<!-- ignore
  -->). `[T]` slices are the other common DST.

The **`Sized`** trait marks types whose size is known at compile time, and it
is implemented automatically for all of them. Rust also adds an **implicit
`Sized` bound to every generic type parameter**. This:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

is treated as:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

So by default generic functions work only on types with a known size at compile
time. Relax that with:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

- `T: ?Sized` means “`T` may or may not be `Sized`,” overriding the default.
  The `?Trait` syntax with this meaning exists **only for `Sized`**.
- The parameter changed from `T` to **`&T`**: since `T` might be unsized, it
  must be used behind some kind of pointer, here a reference.

Next: functions and closures.

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-03-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
