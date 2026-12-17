## Accepting Command Line Arguments

The project is named `minigrep` to distinguish it from any `grep` you already
have:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

It takes two arguments, a search string and a file path. After `cargo run`,
`--` marks the following arguments as the program’s rather than Cargo’s:

```console
$ cargo run -- searchstring example-filename.txt
```

Argument-parsing crates exist on [crates.io](https://crates.io/), but here
parsing is done by hand for learning purposes.

### Reading the Argument Values

`std::env::args` returns an iterator over the command line arguments. Iterators
are covered in [Chapter 13][ch13]<!-- ignore -->. For now, an iterator produces
a series of values, and `collect` turns it into a collection such as a vector.

<Listing number="12-1" file-name="src/main.rs" caption="Collecting the command line arguments into a vector and printing them">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

- `use std::env;` brings in the parent module, not the function. That is the
  convention for functions nested in more than one module (see [Chapter
  7][ch7-idiomatic-use]<!-- ignore -->). It makes other `std::env` functions
  easy to use, and `env::args` can’t be mistaken for a local `args` function.
- `collect` can build many kinds of collections, so the type of `args` must be
  annotated (`Vec<String>`). `collect` is one of the few places where you often
  need an annotation, because Rust can’t infer which collection you want.
- `dbg!` prints the vector.

> ### The `args` Function and Invalid Unicode
>
> `std::env::args` **panics** if any argument contains invalid Unicode. To
> accept such arguments, use `std::env::args_os`, which yields `OsString`
> instead of `String`. `OsString` differs per platform and is harder to work
> with, which is why `args` is used here.

With no arguments, then with two:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

The first element is the binary’s name (`"target/debug/minigrep"`), as with C’s
`argv[0]`. That is useful for printing the program name in messages, or for
changing behavior based on which alias invoked it. Here it is ignored.

### Saving the Argument Values in Variables

<Listing number="12-2" file-name="src/main.rs" caption="Creating variables to hold the query argument and file path argument">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

`args[0]` is the program name, so `query` is a reference to `args[1]` and
`file_path` a reference to `args[2]`. The values are printed temporarily to
confirm that it works:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

Error handling, for example when no arguments are given, comes later. Next:
reading the file.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
