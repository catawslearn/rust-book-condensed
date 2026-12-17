## Refactoring to Improve Modularity and Error Handling

There are four problems to fix:

1. **`main` does two tasks**: it parses arguments and reads files, and more will
   be added. A function with many responsibilities is harder to reason about,
   test, and change without breaking something. Each function should do one
   task.
2. **Configuration is mixed with logic.** `query` and `file_path` are
   configuration, while `contents` is logic. The more variables `main` has in
   scope, the harder it is to track what each is for. Group configuration into
   one struct.
3. **The file-read error is uninformative.** `expect` prints `Should have been
   able to read the file` whether the file is missing, permission is denied, or
   anything else.
4. **Too few arguments gives `index out of bounds`**, which doesn’t explain the
   problem. All error handling should be in one place, so maintainers have one
   place to change and end users get meaningful messages.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

### Separating Concerns in Binary Projects

Overloading `main` is a common problem in binary projects. The usual approach
once `main` grows:

- Split your program into a _main.rs_ file and a _lib.rs_ file and move your
  program’s logic to _lib.rs_.
- As long as your command line parsing logic is small, it can remain in
  the `main` function.
- When the command line parsing logic starts getting complicated, extract it
  from the `main` function into other functions or types.

What remains in `main` should be limited to:

- Calling the command line parsing logic with the argument values
- Setting up any other configuration
- Calling a `run` function in _lib.rs_
- Handling the error if `run` returns an error

_main.rs_ runs the program and _lib.rs_ holds the logic. `main` can’t be tested
directly, so moving the logic out makes all of it testable, and what remains in
`main` is small enough to verify by reading it.

#### Extracting the Argument Parser

<Listing number="12-5" file-name="src/main.rs" caption="Extracting a `parse_config` function from `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

`main` passes the whole vector to `parse_config`, which decides which argument
goes in which variable. `main` no longer knows how the arguments map to
variables. This is overkill for a small program, but the refactoring proceeds
in small steps, rerunning after each one so that problems are easy to locate.

#### Grouping Configuration Values

`parse_config` returns a tuple that `main` immediately takes apart again, which
suggests the abstraction is wrong. The name `config` also says the two values
belong to one configuration. Use a struct with meaningful field names so future
maintainers can see how the values relate and what they are for:

<Listing number="12-6" file-name="src/main.rs" caption="Refactoring `parse_config` to return an instance of a `Config` struct">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

- `Config { query: String, file_path: String }` holds **owned** `String`s. `args`
  in `main` owns the arguments and only lends them to `parse_config`, so
  `Config` can’t take ownership of them.
- The simplest fix is `clone()`. It makes full copies, costing more time and
  memory than references, but it avoids managing reference lifetimes. Trading a
  little performance for simplicity is worth it here.
- `main` stores the result in `config` and uses `config.query` and
  `config.file_path`. The code now shows that both values configure the
  program.

> ### The Trade-Offs of Using `clone`
>
> Many Rustaceans avoid `clone` for fixing ownership problems because of its
> runtime cost. [Chapter 13][ch13]<!-- ignore --> shows more efficient
> approaches for this case. Here the copies happen once and the strings are
> tiny. A working, slightly inefficient program beats hyperoptimizing on the
> first pass. With experience it gets easier to start with the most efficient
> solution, but for now `clone` is fine.

#### Creating a Constructor for `Config`

`parse_config` exists to create a `Config`, so make it an associated function,
`Config::new`, like `String::new`. That is more idiomatic:

<Listing number="12-7" file-name="src/main.rs" caption="Changing `parse_config` into `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

`parse_config` is renamed to `new` and moved into `impl Config`, and `main`
calls `Config::new`. Compile again to check.

### Fixing the Error Handling

Indexing `args[1]` or `args[2]` with fewer than three elements panics:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

`index out of bounds: the len is 1 but the index is 1` is a message for
programmers, not end users.

#### Improving the Error Message

Check the length before indexing:

<Listing number="12-8" file-name="src/main.rs" caption="Adding a check for the number of arguments">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

This is like [`Guess::new` in Listing 9-13][ch9-custom-types]<!-- ignore -->:
if `args.len() < 3`, panic. Otherwise the rest of the function can assume
there are enough elements.

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

The message is reasonable, but the output still contains extra text users
don’t need. `panic!` suits programming errors, not usage errors ([as discussed
in Chapter 9][ch9-error-guidelines]<!-- ignore -->). Instead, [return a
`Result`][ch9-result]<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### Returning a `Result` Instead of Calling `panic!`

Return `Result<Config, …>` and rename `new` to **`build`**, because programmers
expect `new` never to fail. `main` can then turn an `Err` into a clean message
without the `thread 'main'` and `RUST_BACKTRACE` text that `panic!` prints. This
won’t compile until `main` is updated in the next listing:

<Listing number="12-9" file-name="src/main.rs" caption="Returning a `Result` from `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

- The return type is `Result<Config, &'static str>`. The errors are always
  string literals, which have the `'static` lifetime.
- `panic!` becomes `return Err(...)`, and the `Config` is wrapped in `Ok(...)`.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### Calling `Config::build` and Handling Errors

`main` now handles the `Result` and sets the exit code itself instead of leaving
it to `panic!`. A nonzero exit status tells the calling process that the
program failed:

<Listing number="12-10" file-name="src/main.rs" caption="Exiting with an error code if building a `Config` fails">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

- `Result::unwrap_or_else(closure)` allows custom, non-`panic!` error handling.
  On `Ok` it returns the inner value, like `unwrap`. On `Err` it calls the
  _closure_, an anonymous function (a lambda; Chapter 13), passing the error
  value as `err` between the pipes `|err|`. Here that is the static string
  `"not enough arguments"` from Listing 12-9.
- `use std::process;`. The closure prints `err` and calls
  `process::exit(1)`, which stops the program immediately with that exit code.
  It works like `exit()` in C/C++: destructors of live values on the current
  stack don’t run.

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

The output is now user-friendly.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

### Extracting Logic from `main`

Next, the logic. As planned in [“Separating Concerns in Binary
Projects”](#separation-of-concerns-for-binary-projects)<!-- ignore -->, a `run`
function takes everything that isn’t configuration setup or error handling.
`main` becomes short enough to verify by reading, and the rest is testable:

<Listing number="12-11" file-name="src/main.rs" caption="Extracting a `run` function containing the rest of the program logic">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

`run(config: Config)` contains everything from reading the file onward.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

#### Returning Errors from `run`

As with `Config::build`, `run` should return a `Result` instead of panicking
with `expect`, which consolidates error handling in `main`:

<Listing number="12-12" file-name="src/main.rs" caption="Changing the `run` function to return `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

Three changes:

1. The return type is `Result<(), Box<dyn Error>>`, with `use std::error::Error;`.
   `()` is still the success value. `Box<dyn Error>` is a trait object
   ([Chapter 18][ch18]<!-- ignore -->): some type implementing `Error`,
   unspecified, so different error types can be returned in different cases.
   `dyn` is short for _dynamic_. It is roughly `std::unique_ptr<ErrorBase>` with
   a virtual interface.
2. `expect` becomes `?` (see [Chapter 9][ch9-question-mark]<!-- ignore -->),
   which returns the error to the caller instead of panicking.
3. Success returns `Ok(())`. Using `()` this way is the idiomatic sign that
   `run` is called only for its side effects and returns no value.

It compiles, with a warning:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

`Result` is `#[must_use]`: ignoring it may hide an error, and the compiler
reminds us to handle it (like C++ `[[nodiscard]]`).

#### Handling Errors Returned from `run` in `main`

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

`if let Err(e)` replaces `unwrap_or_else` because `run` returns `()` on success.
There is nothing worth unwrapping, so only the error case matters. The body is
the same: print the error and exit with 1.

### Splitting Code into a Library Crate

Move code into _src/lib.rs_ so it can be tested and _src/main.rs_ has fewer
responsibilities. Putting `search` in the library also makes it callable from
more contexts than the `minigrep` binary, by us or any user of the library.
Start with the signature and an `unimplemented!()` body; the signature is
explained when the body is filled in:

<Listing number="12-13" file-name="src/lib.rs" caption="Defining the `search` function in *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

`pub` makes `search` part of the library crate’s public API, so it can be used
from the binary and from tests.

<Listing number="12-14" file-name="src/main.rs" caption="Using the `minigrep` library crate’s `search` function in *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

- `use minigrep::search;` brings the library function into the binary crate.
- `run` calls `search(&config.query, &contents)` and prints each matching line
  in a `for` loop.
- Remove the `println!`s of the query and file path from `main`, so that only
  search results are printed (when there are no errors).

`search` collects every result into a vector before anything is printed. That
can be slow to show results for large files, since nothing appears as it is
found. Chapter 13 shows a possible fix using iterators.

The code is now modular and errors are handled in one place. From here on,
almost all work happens in _src/lib.rs_, and tests, which were hard to write
for the old code, are now easy.

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
