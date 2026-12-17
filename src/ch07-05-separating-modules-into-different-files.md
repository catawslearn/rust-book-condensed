## Separating Modules into Different Files

Starting from Listing 7-17, move modules out of the crate root. This works the
same for _src/lib.rs_ and _src/main.rs_. Replace the `front_of_house` body with
a declaration. It won’t compile until _src/front_of_house.rs_ exists:

<Listing number="7-21" file-name="src/lib.rs" caption="Declaring the `front_of_house` module whose body will be in *src/front_of_house.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

The body moves to _src/front_of_house.rs_. The compiler looks there because of
the `mod front_of_house;` declaration in the crate root:

<Listing number="7-22" file-name="src/front_of_house.rs" caption="Definitions inside the `front_of_house` module in *src/front_of_house.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

**`mod` is not `#include`.** A file is loaded with `mod` exactly **once** in the
module tree. Everywhere else refers to its items by path from where it was
declared (see [“Paths for Referring to an Item in the Module Tree”][paths]<!--
ignore -->).

`hosting` is a child of `front_of_house`, so its file goes in a directory named
after its ancestors, _src/front_of_house/_. First, _src/front_of_house.rs_
keeps only the declaration:

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

If _hosting.rs_ were in _src/_, the compiler would expect it to be a `hosting`
module declared in the crate root. The directory layout mirrors the module tree.

> ### Alternate File Paths
>
> An older style is still supported. For `front_of_house` declared in the
> crate root, the compiler looks in:
>
> - _src/front_of_house.rs_ (what we covered)
> - _src/front_of_house/mod.rs_ (older style, still supported path)
>
> For its submodule `hosting`:
>
> - _src/front_of_house/hosting.rs_ (what we covered)
> - _src/front_of_house/hosting/mod.rs_ (older style, still supported path)
>
> Using both styles for the **same** module is a compile error. Mixing styles
> across different modules is allowed but confusing. The downside of _mod.rs_
> is having many editor tabs all named _mod.rs_.

The module tree is unchanged, so `eat_at_restaurant` needs no changes, and
neither does `pub use crate::front_of_house::hosting`. **`use` has no effect on
which files are compiled.** Only `mod` declares modules, and Rust looks for a
module’s code in the file named after it.

## Summary

Packages split into crates, crates into modules. Items are referred to by
absolute or relative paths, `use` shortens paths within a scope, and everything
is private unless marked `pub`. Next: standard-library collections.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
