## Bringing Paths into Scope with the `use` Keyword

`use` creates a shortcut to a path once, so the short name works everywhere in
that scope. It is like a C++ `using` declaration or a Kotlin `import`:

<Listing number="7-11" file-name="src/lib.rs" caption="Bringing a module into scope with `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

`use crate::front_of_house::hosting` in the crate root works like a symlink:
`hosting` becomes a valid name there, as if it were defined in the crate root.
Privacy is still checked.

**`use` applies only to the scope it appears in.** Moving `eat_at_restaurant`
into a child module `customer` breaks it:

<Listing number="7-12" file-name="src/lib.rs" caption="A `use` statement only applies in the scope it’s in.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

There is also an unused-`use` warning. To fix it, move the `use` into
`customer`, or write `super::hosting` inside `customer`.

### Creating Idiomatic `use` Paths

Importing the function itself also works, but it’s unidiomatic:

<Listing number="7-13" file-name="src/lib.rs" caption="Bringing the `add_to_waitlist` function into scope with `use`, which is unidiomatic">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

Conventions:

- **Functions**: import the parent module and call `hosting::add_to_waitlist()`.
  That makes it clear the function isn’t local while keeping paths short.
- **Structs, enums, and other items**: import the full path, for example
  `HashMap`:

<Listing number="7-14" file-name="src/main.rs" caption="Bringing `HashMap` into scope in an idiomatic way">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

This is just convention, with no strong technical reason. The exception is two
items with the same name, which can’t both be brought into one scope. Use their
parent modules instead:

<Listing number="7-15" file-name="src/lib.rs" caption="Bringing two types with the same name into the same scope requires using their parent modules.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

With both `use std::fmt::Result` and `use std::io::Result`, plain `Result` would
be ambiguous.

### Providing New Names with the `as` Keyword

Alternatively, give one of them a local _alias_ with `as` (like Kotlin
`import … as`):

<Listing number="7-16" file-name="src/lib.rs" caption="Renaming a type when it’s brought into scope with the `as` keyword">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

Both styles (Listings 7-15 and 7-16) are idiomatic.

### Re-exporting Names with `pub use`

A name imported with `use` is private to the importing scope. `pub use`
_re-exports_ it: outside code can then refer to the name as if it were defined
in that scope.

<Listing number="7-17" file-name="src/lib.rs" caption="Making a name available for any code to use from a new scope with `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

Before, external code needed `restaurant::front_of_house::hosting::add_to_waitlist()`,
and `front_of_house` would also have had to be `pub`. Now
`restaurant::hosting::add_to_waitlist()` works. Re-exporting lets the public API
structure differ from the internal one. Restaurant staff think in terms of front
and back of house, customers don’t, and the API can suit both. More on this and
on documentation in [“Exporting a Convenient Public API”][ch14-pub-use]<!--
ignore -->.

### Using External Packages

The guessing game added `rand` to _Cargo.toml_:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

Cargo downloads `rand` and its dependencies from
[crates.io](https://crates.io/). Then `use` paths that start with the crate
name bring its items into scope (see [“Generating a Random Number”][rand]<!--
ignore -->):

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

Any [crates.io](https://crates.io/) package works the same way: list it in
_Cargo.toml_, then `use` its items. `std` is also an external crate, but it
ships with Rust, so it needs no _Cargo.toml_ entry. You still need `use` paths
that start with `std`:

```rust
use std::collections::HashMap;
```

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

### Using Nested Paths to Clean Up `use` Lists

Instead of one line per item from the same module:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

write the common prefix, `::`, and the differing parts in braces:

<Listing number="7-18" file-name="src/main.rs" caption="Specifying a nested path to bring multiple items with the same prefix into scope">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

Nesting works at any level. When one path is a prefix of the other:

<Listing number="7-19" file-name="src/lib.rs" caption="Two `use` statements where one is a subpath of the other">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

`self` in the nested list refers to the prefix itself. This imports both
`std::io` and `std::io::Write`:

<Listing number="7-20" file-name="src/lib.rs" caption="Combining the paths in Listing 7-19 into one `use` statement">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

### Importing Items with the Glob Operator

`*` imports **all public items** of a path:

```rust
use std::collections::*;
```

Use it with care: it hides where names come from, and if the dependency adds a
name that collides with one of yours, upgrading can break your build. Typical
uses: in `tests` modules, to bring everything under test into scope (see [“How
to Write Tests”][writing-tests]<!-- ignore -->), and in the prelude pattern (see
[the standard library
documentation](../std/prelude/index.html#other-preludes)<!-- ignore -->).

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
