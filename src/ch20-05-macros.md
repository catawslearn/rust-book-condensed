## Macros

_Macro_ refers to a family of features: **declarative macros** with
`macro_rules!`, and three kinds of **procedural macros**:

- Custom `#[derive]` macros that specify code added with the `derive` attribute
  used on structs and enums
- Attribute-like macros that define custom attributes usable on any item
- Function-like macros that look like function calls but operate on the tokens
  specified as their argument

Unlike the C/C++ preprocessor, Rust macros work on **token trees**, not text.
Their output must parse as valid Rust, and `macro_rules!` macros are
**hygienic**: local variables a macro introduces can’t collide with the
caller’s.

### The Difference Between Macros and Functions

Macros are code that writes code, i.e. **metaprogramming**. `derive` (Appendix
C) generates trait implementations, and `println!` and `vec!` **expand** into
more code than you wrote. Like functions, they reduce the code you write and
maintain, but they can do more:

- **Variable numbers of parameters.** A function signature fixes the number and
  types of its parameters; `println!("hello")` and `println!("hello {}", name)`
  both work.
- **Expansion happens before the compiler interprets the code**, so a macro can,
  for example, implement a trait on a type. A function can’t: it is called at
  runtime, and traits must be implemented at compile time.

Downsides:

- Macro definitions are more complex than function definitions, because they
  are Rust code that writes Rust code. That indirection makes them harder to
  read, understand, and maintain.
- **Macros must be defined or brought into scope _before_ they are called in a
  file**, whereas functions can be defined anywhere and called anywhere.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

### Declarative Macros for General Metaprogramming

Declarative macros, also called “macros by example,” “`macro_rules!` macros,”
or just “macros,” are the most widely used kind. They work like a `match`: the
value is the **literal Rust source code passed to the macro**, the patterns are
compared with the **structure** of that code, and the code associated with the
matching pattern **replaces** the code passed in. All of this happens during
compilation. They are defined with `macro_rules!`. Consider `vec!`:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

It could just as well make a vector of two integers or five string slices. A
function couldn’t, because the number and type of the values aren’t known up
front. Slightly simplified:

<Listing number="20-35" file-name="src/lib.rs" caption="A simplified version of the `vec!` macro definition">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> Note: The real `vec!` in the standard library also pre-allocates the right
> amount of memory up front. That optimization is left out here for simplicity.

- **`#[macro_export]`** makes the macro available whenever its crate is brought
  into scope. Without it, the macro can’t be brought into scope.
- `macro_rules!` is followed by the name **without** `!` (here `vec`), then
  curly brackets for the body.
- The body is like a `match` with one arm: the pattern `( $( $x:expr ),* )`,
  then `=>` and the code emitted if it matches. Being the only pattern, it is
  the only valid way to match; anything else is an error. More complex macros
  have several arms.

Macro pattern syntax differs from Chapter 19’s, because it matches Rust **code
structure**, not values. The pieces of Listing 20-35 (full syntax in the [Rust
Reference][ref]):

- Outer parentheses enclose the whole pattern.
- `$` declares a **macro variable** holding the Rust code that matches, making
  it clearly distinct from a regular variable.
- `$( ... )` captures values that match the pattern inside it, for use in the
  replacement code.
- `$x:expr` matches **any Rust expression** and names it `$x`.
- The `,` after `$()` means a literal comma separator must appear between
  instances of the code matching `$()`.
- `*` means **zero or more** of whatever precedes it.

`vec![1, 2, 3]` matches `$x` three times, with `1`, `2`, and `3`. In the arm’s
body, `$( temp_vec.push($x); )*` is generated once per match of `$()`, zero or
more times, with `$x` replaced by each expression. The call expands to:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

That macro takes any number of arguments of any type and generates code that
builds a vector of them. To learn more about writing macros, see the online
documentation or resources such as [“The Little Book of Rust Macros”][tlborm],
started by Daniel Keep and continued by Lukas Wirth.

### Procedural Macros for Generating Code from Attributes

**Procedural macros** act more like functions (they are a type of procedure).
They take code as input, operate on it, and produce code as output, instead of
matching patterns and substituting as declarative macros do. The three kinds,
custom `derive`, attribute-like, and function-like, all work similarly.

**Their definitions must live in their own crate with a special crate type**,
for complex technical reasons that may be removed in the future. The general
form, where `some_attribute` stands for the specific kind of macro:

<Listing number="20-36" file-name="src/lib.rs" caption="An example of defining a procedural macro">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

- The function takes a **`TokenStream`** and returns a `TokenStream`.
  `TokenStream`, from the `proc_macro` crate included with Rust, represents a
  sequence of tokens. The source code the macro operates on is the input, and
  the code it produces is the output. This is the core of the macro.
- The attribute on the function says which kind of procedural macro it is. One
  crate can hold several kinds.

Custom `derive` first, then the small differences in the other two.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

### Custom `derive` Macros

Goal: a crate `hello_macro` defines a trait `HelloMacro` with an associated
function `hello_macro`. Users don’t implement it per type. Instead they write
`#[derive(HelloMacro)]` and get a default implementation that prints `Hello,
Macro! My name is TypeName!`, where `TypeName` is the name of the type. Users
will write:

<Listing number="20-37" file-name="src/main.rs" caption="The code a user of our crate will be able to write when using our procedural macro">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

It will print `Hello, Macro! My name is Pancakes!`. First, a library crate:

```console
$ cargo new hello_macro --lib
```

The trait and its associated function:

<Listing file-name="src/lib.rs" number="20-38" caption="A simple trait that we will use with the `derive` macro">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

A user could already implement it by hand:

<Listing number="20-39" file-name="src/main.rs" caption="How it would look if users wrote a manual implementation of the `HelloMacro` trait">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

But that means an `impl` block for every type, which the macro should spare
them. And the trait can’t have a default `hello_macro` that prints the type’s
name: **Rust has no reflection**, so it can’t look up a type’s name at runtime.
A macro that generates code at compile time is needed.

Procedural macros must currently live in their own crate (this may change). The
convention for crate `foo` is a custom-derive crate named **`foo_derive`**.
Create it inside the `hello_macro` project:

```console
$ cargo new hello_macro_derive --lib
```

- The two crates are tightly coupled, hence the nested directory. Changing the
  trait in `hello_macro` means changing the macro in `hello_macro_derive` too.
- They must be **published separately**, and users add both as dependencies
  and bring both into scope.
- Alternatively, `hello_macro` could depend on `hello_macro_derive` and
  re-export the macro. The structure used here lets people use `hello_macro`
  without the `derive` functionality.

Declare `hello_macro_derive` a proc-macro crate and add the `syn` and `quote`
dependencies in its _Cargo.toml_:

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

Its _src/lib.rs_, which won’t compile until `impl_hello_macro` is defined:

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="Code that most procedural macro crates will require in order to process Rust code">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

- The code is split for convenience. `hello_macro_derive` **parses** the
  `TokenStream`, and `impl_hello_macro` **transforms the syntax tree**. The
  outer function looks the same in almost every proc-macro crate; the inner one
  depends on the macro’s purpose.
- **`proc_macro`** comes with Rust, so it isn’t listed in _Cargo.toml_. It is
  the compiler’s API for reading and manipulating Rust code from your code.
- **[`syn`][syn]<!-- ignore -->** parses Rust code from a string into a data
  structure you can work on. **[`quote`][quote]<!-- ignore -->** turns `syn`
  data structures back into Rust code. Writing a full Rust parser yourself is
  no simple task.
- `#[proc_macro_derive(HelloMacro)]` makes this function run when a user writes
  `#[derive(HelloMacro)]` on a type. By the convention most procedural macros
  follow, the name matches the trait.
- `syn::parse` turns the `TokenStream` into a **`DeriveInput`** representing
  the parsed code. The relevant parts for `struct Pancakes;`:

<Listing number="20-41" caption="The `DeriveInput` instance we get when parsing the code that has the macro’s attribute in Listing 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

It is a unit struct whose `ident` (_identifier_, i.e. the name) is `Pancakes`.
`DeriveInput` has many more fields for describing all sorts of Rust code; see
[the `syn` docs for `DeriveInput`][syn-docs].

- The derive macro also outputs a `TokenStream`, which is **added to** the
  user’s code. Compiling their crate gives them the extra functionality.
- `unwrap()` panics if `syn::parse` fails. A procedural macro **must panic on
  errors**, because `proc_macro_derive` functions return `TokenStream`, not
  `Result`, to fit the procedural macro API. In production code, give more
  specific error messages with `panic!` or `expect`.

Now generate the `HelloMacro` implementation for the annotated type:

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="Implementing the `HelloMacro` trait using the parsed Rust code">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

- `ast.ident` is an `Ident` holding the type’s name. For Listing 20-37, `name`
  prints as `"Pancakes"`, as Listing 20-41 shows.
- **`quote!`** defines the Rust code to return. The compiler expects something
  other than `quote!`’s direct result, so `.into()` consumes that intermediate
  representation and returns the required `TokenStream`.
- `quote!` has templating: `#name` is replaced by the value of the variable
  `name`. It also supports repetition similar to regular macros; see [the
  `quote` crate’s docs][quote-docs] for a thorough introduction.
- The generated `impl HelloMacro for #name` has one function, `hello_macro`,
  which prints `Hello, Macro! My name is` followed by the annotated type’s name.
- **`stringify!`**, built into Rust, turns an expression such as `1 + 2` into
  the string literal `"1 + 2"` **at compile time**. That is unlike `format!`
  and `println!`, which evaluate the expression and turn the result into a
  `String`. `#name` might be an expression that should be printed literally,
  so `stringify!` is used, and it also saves an allocation by producing a
  string literal at compile time.

`cargo build` should now succeed in both `hello_macro` and
`hello_macro_derive`. To try it, create a binary project with
`cargo new pancakes` in your _projects_ directory. Add both crates as
dependencies in `pancakes`’s _Cargo.toml_. If they were published to
[crates.io](https://crates.io/)<!-- ignore -->, they would be regular
dependencies; otherwise use `path` dependencies:

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

Put Listing 20-37 in _src/main.rs_ and run `cargo run`. It prints `Hello,
Macro! My name is Pancakes!`. The trait implementation came from the procedural
macro through `#[derive(HelloMacro)]`, and `pancakes` didn’t implement it.

### Attribute-Like Macros

Attribute-like macros are like custom `derive` macros, but they **create new
attributes** instead of generating code for `derive`. They are more flexible:
`derive` works only on structs and enums, while attributes can go on other
items too, such as functions. For example, a web framework’s `route` attribute
on functions:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

The framework defines `#[route]` as a procedural macro with this signature:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

There are **two** `TokenStream` parameters. The first holds the attribute’s
contents (`GET, "/"`). The second holds the item it is attached to (here
`fn index() {}` and the rest of the function body). Otherwise they work like
custom `derive` macros: a crate with the `proc-macro` crate type, and a
function that generates the code you want.

### Function-Like Macros

Function-like macros look like function calls. Like `macro_rules!` macros, they
are more flexible than functions; for example, they can take an unknown number
of arguments. But `macro_rules!` macros can only be defined with the match-like
syntax from [“Declarative Macros for General Metaprogramming”][decl]<!-- ignore
-->. Function-like macros take a `TokenStream` and manipulate it with arbitrary
Rust code, like the other two kinds of procedural macro. Example:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

It would parse the SQL and check that it is syntactically correct, which is far
more complex processing than `macro_rules!` can do. Its definition:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

This is like the custom `derive` signature: it receives the tokens inside the
parentheses and returns the generated code.

## Summary

These features are rarely needed but available in particular circumstances. You
should now recognize these complex topics and their syntax when they show up in
error message suggestions or in other people’s code. Use this chapter as a
reference. Next: one more project that puts the whole book into practice.

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
