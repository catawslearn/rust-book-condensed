## Defining and Instantiating Structs

Like tuples (see [“The Tuple Type”][tuples]<!-- ignore -->), structs hold
several related values of possibly different types. Unlike tuples, each piece is
named, so you don’t depend on order to set or read values. The named pieces
are called _fields_.

<Listing number="5-1" file-name="src/main.rs" caption="A `User` struct definition">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

To create an _instance_, give the struct name and _`key: value`_ pairs in
braces. The fields can be in any order:

<Listing number="5-2" file-name="src/main.rs" caption="Creating an instance of the `User` struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Dot notation reads a field (`user1.email`), or assigns to it if the instance is
mutable:

<Listing number="5-3" file-name="src/main.rs" caption="Changing the value in the `email` field of a `User` instance">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Mutability applies to the **whole instance**. You can’t mark individual fields
`mut`. A struct expression can be the last expression of a function, which
returns the instance implicitly:

<Listing number="5-4" file-name="src/main.rs" caption="A `build_user` function that takes an email and username and returns a `User` instance">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Using the Field Init Shorthand

When a variable has the same name as a field, write `email` instead of
`email: email`:

<Listing number="5-5" file-name="src/main.rs" caption="A `build_user` function that uses field init shorthand because the `username` and `email` parameters have the same name as struct fields">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Creating Instances with Struct Update Syntax

To create an instance that reuses most of another’s values, the long way is:

<Listing number="5-6" file-name="src/main.rs" caption="Creating a new `User` instance using all but one of the values from `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

With struct update syntax, `..user1` fills every field not set explicitly from
`user1`. It is similar to Kotlin’s `data class` `copy(email = …)`, but it
**moves**:

<Listing number="5-7" file-name="src/main.rs" caption="Using struct update syntax to set a new `email` value for a `User` instance but to use the rest of the values from `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

- The explicitly set fields can be in any order, but `..user1` must come last.
- It behaves like `=`: each field is moved or copied (see [“Variables and Data
  Interacting with Move”][move]<!-- ignore -->). Here `user1.username` (a
  `String`) is moved into `user2`, so `user1` as a whole can no longer be used.
  `user1.email` was not moved, so it can still be used.
- If `user2` had been given new `String`s for both `email` and `username`, only
  `active` and `sign_in_count` would come from `user1`. Those are `Copy` (see
  [“Stack-Only Data: Copy”][copy]<!-- ignore -->), so `user1` would remain
  fully valid.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Creating Different Types with Tuple Structs

_Tuple structs_ look like tuples with no field names. The struct name gives
the tuple a distinct type, which helps when naming each field would be verbose
or redundant:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

`Color` and `Point` are different types even though both are three `i32`s: a
function taking a `Color` won’t accept a `Point`. These are nominal types, not
aliases, which makes them handy as “newtypes”. Like tuples, you access fields
with `.` and an index (`origin.0`) and can destructure them, but destructuring
must name the type: `let Point(x, y, z) = origin;`.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Defining Unit-Like Structs

A struct with no fields is a _unit-like struct_, because it behaves like `()`
(see [“The Tuple Type”][tuples]<!-- ignore -->). It’s useful for implementing a
trait (Chapter 10) on a type that needs no data, much like a Kotlin `object`.
Declare it with `struct Name;` and create it with just `Name`, with no braces or
parentheses:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

For example, you could later implement behavior where every `AlwaysEqual` equals
every instance of any other type, to get a known result in tests. No data is
needed for that.

> ### Ownership of Struct Data
>
> `User` uses the owned `String` rather than `&str` on purpose: each instance
> owns all its data, so the data is valid as long as the struct is.
>
> A struct _can_ store references to data owned elsewhere, but only with
> _lifetimes_ (Chapter 10), which guarantee that the referenced data outlives
> the struct. Without lifetime annotations, it doesn’t compile:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> Chapter 10 shows how to fix this. Until then, use owned types like `String`
> in structs.

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
