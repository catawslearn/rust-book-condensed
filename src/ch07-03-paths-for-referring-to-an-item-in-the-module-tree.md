## Paths for Referring to an Item in the Module Tree

A path names an item, like a filesystem path:

- An _absolute path_ is the full path starting from a crate root; for code
  from an external crate, the absolute path begins with the crate name, and for
  code from the current crate, it starts with the literal `crate`.
- A _relative path_ starts from the current module and uses `self`, `super`, or
  an identifier in the current module.

Segments are separated by `::`.

Two ways to call `add_to_waitlist` from `eat_at_restaurant`, which is in the
crate root and marked `pub` because it’s part of the library’s public API (see
[“Exposing Paths with the `pub` Keyword”][pub]<!-- ignore -->). The paths are
correct, but the code doesn’t compile yet:

<Listing number="7-3" file-name="src/lib.rs" caption="Calling the `add_to_waitlist` function using absolute and relative paths">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

</Listing>

- Absolute: `crate::front_of_house::hosting::add_to_waitlist`, like
  `/front_of_house/hosting/add_to_waitlist`.
- Relative: `front_of_house::hosting::add_to_waitlist`. It starts with a module
  defined at the same level as `eat_at_restaurant`.

Which to use depends on whether definitions and callers tend to move together.
If `front_of_house` and `eat_at_restaurant` both move into a module
`customer_experience`, the absolute path breaks and the relative one still
works. If only `eat_at_restaurant` moves into a module `dining`, it’s the
reverse. The book generally prefers absolute paths, since definitions and
callers usually move independently.

<Listing number="7-4" caption="Compiler errors from building the code in Listing 7-3">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

</Listing>

Module `hosting` is private. Privacy rules:

- **All items** (functions, methods, structs, enums, modules, constants) are
  **private to their parent modules by default**. To make something private,
  put it in a module.
- A parent can’t use the private items of its children, but a child **can use
  everything in its ancestors**. Child modules hide their implementation
  details but can see the context they’re defined in, the way restaurant office
  staff can see the whole restaurant while customers can’t see the office.
- Hiding implementation details is the default, so you know what you can change
  without breaking outer code. `pub` opts in to exposure.

### Exposing Paths with the `pub` Keyword

<Listing number="7-5" file-name="src/lib.rs" caption="Declaring the `hosting` module as `pub` to use it from `eat_at_restaurant`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs:here}}
```

</Listing>

<Listing number="7-6" caption="Compiler errors from building the code in Listing 7-5">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

</Listing>

`pub mod hosting` makes the **module** visible (to anyone who can reach
`front_of_house`), but **not its contents**. `pub` on a module only lets
ancestors refer to it. Each item inside needs its own `pub`. The privacy rules
apply to structs, enums, functions, and methods as well as modules.

<Listing number="7-7" file-name="src/lib.rs" caption="Adding the `pub` keyword to `mod hosting` and `fn add_to_waitlist` lets us call the function from `eat_at_restaurant`.">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs:here}}
```

</Listing>

Why both paths now work:

- Absolute path: `crate` is the root. `front_of_house` isn’t `pub`, but it is a
  **sibling** of `eat_at_restaurant` (both defined in the crate root), so it can
  be referred to. `hosting` is `pub` and its parent is accessible.
  `add_to_waitlist` is `pub` and its parent is accessible.
- Relative path: the same, except it starts at `front_of_house`, which is in the
  same module as `eat_at_restaurant`.

A shared library’s public API is its contract with users. For managing API
changes, see [the Rust API Guidelines][api-guidelines].

> #### Best Practices for Packages with a Binary and a Library
>
> When a package has both _src/main.rs_ and _src/lib.rs_ (both named after the
> package by default), keep the binary minimal: just enough to start the
> executable and call into the library. Then other projects can reuse most of
> the functionality.
>
> Define the module tree in _src/lib.rs_. The binary uses public items through
> paths starting with the package name, exactly like an external crate would,
> so it can only use the public API. Being your own client helps you design a
> good API. [Chapter 12][ch12]<!-- ignore --> uses this layout.

### Starting Relative Paths with `super`

`super::` starts a relative path in the parent module, like `..` in a
filesystem. Use it for items you know are in the parent, so that if the parent
and child later move together in the module tree, fewer paths need updating:

<Listing number="7-8" file-name="src/lib.rs" caption="Calling a function using a relative path starting with `super`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

</Listing>

`fix_incorrect_order` is in `back_of_house`. Its `super` is `crate`, where
`deliver_order` is defined. `back_of_house` and `deliver_order` will likely move
together, hence `super`.

### Making Structs and Enums Public

**`pub struct` makes the struct public, but its fields stay private.** Each
field is made `pub` individually. Here the customer picks the `toast`, but the
chef picks the `seasonal_fruit` based on what’s in season and in stock, so the
customer can neither choose nor see it:

<Listing number="7-9" file-name="src/lib.rs" caption="A struct with some public fields and some private fields">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

</Listing>

- `eat_at_restaurant` can read and write `toast`, but not `seasonal_fruit`
  (uncomment that line to see the error).
- Because `Breakfast` has a private field, outside code **can’t construct it
  with a struct literal**. It needs a public associated function, here
  `summer`. This is how Rust does encapsulated constructors.

**`pub enum` makes all its variants public.** Only the `enum` keyword needs
`pub`:

<Listing number="7-10" file-name="src/lib.rs" caption="Designating an enum as public makes all its variants public.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

</Listing>

`eat_at_restaurant` can use `Appetizer::Soup` and `Appetizer::Salad`. The
reasoning: enums with private variants are rarely useful, while structs with
private fields often are. So variants default to public, and fields follow the
general private-by-default rule.

The remaining `pub` case is combining it with `use`, covered next.

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
