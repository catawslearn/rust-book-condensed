<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## Control Scope and Privacy with Modules

This section covers modules, _paths_ (names for items), `use` (bringing a path
into scope), `pub` (making items public), `as`, external packages, and the glob
operator.

### Modules Cheat Sheet

- **Start from the crate root**: When compiling a crate, the compiler first
  looks in the crate root file (usually _src/lib.rs_ for a library crate and
  _src/main.rs_ for a binary crate) for code to compile.
- **Declaring modules**: In the crate root file, you can declare new modules;
  say you declare a “garden” module with `mod garden;`. The compiler will look
  for the module’s code in these places:
  - Inline, within curly brackets that replace the semicolon following `mod
    garden`
  - In the file _src/garden.rs_
  - In the file _src/garden/mod.rs_
- **Declaring submodules**: In any file other than the crate root, you can
  declare submodules. For example, you might declare `mod vegetables;` in
  _src/garden.rs_. The compiler will look for the submodule’s code within the
  directory named for the parent module in these places:
  - Inline, directly following `mod vegetables`, within curly brackets instead
    of the semicolon
  - In the file _src/garden/vegetables.rs_
  - In the file _src/garden/vegetables/mod.rs_
- **Paths to code in modules**: Once a module is part of your crate, you can
  refer to code in that module from anywhere else in that same crate, as long
  as the privacy rules allow, using the path to the code. For example, an
  `Asparagus` type in the garden vegetables module would be found at
  `crate::garden::vegetables::Asparagus`.
- **Private vs. public**: Code within a module is private from its parent
  modules by default. To make a module public, declare it with `pub mod`
  instead of `mod`. To make items within a public module public as well, use
  `pub` before their declarations.
- **The `use` keyword**: Within a scope, the `use` keyword creates shortcuts to
  items to reduce repetition of long paths. In any scope that can refer to
  `crate::garden::vegetables::Asparagus`, you can create a shortcut with `use
  crate::garden::vegetables::Asparagus;`, and from then on you only need to
  write `Asparagus` to make use of that type in the scope.

Note the difference from C++ and Kotlin. Files are **not** automatically part
of the build. A module exists only if some parent declares it with `mod`, so
the module tree is explicit, like a C++ namespace tree that also controls which
files get compiled. Visibility defaults to **private**, the opposite of
Kotlin’s default `public`.

Example binary crate `backyard`:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

The crate root is _src/main.rs_:

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

`pub mod garden;` pulls in _src/garden.rs_:

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

which in turn pulls in _src/garden/vegetables.rs_ with `pub mod vegetables;`:

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

### Grouping Related Code in Modules

_Modules_ organize code within a crate for readability and reuse, and they
control _privacy_: items are private (internal implementation details) by
default and can be made public for external code to use and depend on.

Example: a `restaurant` library (`cargo new restaurant --lib`) with function
signatures only. _Front of house_ is where customers are: hosts seat them,
servers take orders and payment, bartenders make drinks. _Back of house_ is the
kitchen, dishwashing, and administration.

<Listing number="7-1" file-name="src/lib.rs" caption="A `front_of_house` module containing other modules that then contain functions">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

`mod name { … }` defines a module. Modules can contain other modules and items:
structs, enums, constants, traits, functions. Grouping related definitions makes
code easier to navigate and shows where new code belongs.

_src/main.rs_ and _src/lib.rs_ are called _crate roots_ because their contents
form a module named `crate` at the root of the _module tree_:

<Listing number="7-2" caption="The module tree for the code in Listing 7-1">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

Modules defined in the same module are _siblings_ (`hosting` and `serving`). If
A is inside B, A is B’s _child_ and B is A’s _parent_. The whole tree is rooted
at the implicit module `crate`. It works like a filesystem directory tree, and
items are located with paths.
