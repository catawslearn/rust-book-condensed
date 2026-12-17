## Improving Our I/O Project

Iterators make `Config::build` and `search` from Chapter 12 clearer and more
concise.

### Removing a `clone` Using an Iterator

`Config::build` as of Listing 12-23 indexes into a slice and clones, so that
`Config` owns its values:

<Listing number="13-17" file-name="src/main.rs" caption="Reproduction of the `Config::build` function from Listing 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

`clone` was needed because `build` only borrows `args: &[String]`, yet must
return a `Config` that owns its strings. The fix is to make `build` **take
ownership of an iterator** instead of borrowing a slice. The iterator replaces
the length check and indexing, which makes the code clearer. Since indexing
borrows and the iterator yields owned values, the `String`s can be **moved**
into `Config` with no clone or new allocation.

#### Using the Returned Iterator Directly

The current _src/main.rs_:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Pass `env::args()`, which is already an iterator, straight to `build` instead of
collecting it into a vector and passing a slice. This won’t compile until
`build` changes:

<Listing number="13-18" file-name="src/main.rs" caption="Passing the return value of `env::args` to `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

The new signature (the body is still to be updated):

<Listing number="13-19" file-name="src/main.rs" caption="Updating the signature of `Config::build` to expect an iterator">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

- `env::args` returns `std::env::Args`, which implements `Iterator` with
  `String` items.
- `mut args: impl Iterator<Item = String>` uses `impl Trait` (see [“Using Traits
  as Parameters”][impl-trait]<!-- ignore -->): any iterator that yields
  `String`s. It is `mut` because `build` owns it and iterating mutates it.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### Using `Iterator` Trait Methods

<Listing number="13-20" file-name="src/main.rs" caption="Changing the body of `Config::build` to use iterator methods">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

The first `next()` skips the program name and its result is discarded. The next
calls `match` on the result: `Some(arg)` gives the value, and `None` means too
few arguments, so return `Err` early. This is done for `query` and then for
`file_path`.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### Clarifying Code with Iterator Adapters

`search` from Listing 12-19:

<Listing number="13-21" file-name="src/lib.rs" caption="The implementation of the `search` function from Listing 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

Adapters remove the mutable intermediate `results` vector. Functional style
minimizes mutable state for clarity, and without shared mutable state the
search could later be parallelized without managing concurrent access to
`results`:

<Listing number="13-22" file-name="src/lib.rs" caption="Using iterator adapter methods in the implementation of the `search` function">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

`filter` keeps the lines where `line.contains(query)`, and `collect` gathers
them, as in Listing 13-16. You can do the same for `search_case_insensitive`.

A further improvement: drop `collect` and return `impl Iterator<Item = &'a str>`,
making `search` itself an iterator adapter (the tests need updating too). Then
the `for` loop in `run` benefits from laziness and prints each match as it is
found, instead of waiting until every result is collected. Try both versions on
a large file to see the difference.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### Choosing Between Loops and Iterators

Which is better, Listing 13-21 or 13-22 (assuming both collect before
returning)? Most Rust programmers prefer iterators. They take some getting used
to, but once you know the adapters they are easier to read. The code states
the high-level goal instead of the mechanics of looping and building vectors,
so what is unique to this code (here, the filter condition) stands out. Is the
lower-level loop faster, as intuition might suggest? That is the next section.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
