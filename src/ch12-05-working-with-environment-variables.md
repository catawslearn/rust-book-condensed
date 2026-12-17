## Working with Environment Variables

New feature: case-insensitive search, enabled by an environment variable. A
command line option would have to be typed on every run. An environment
variable is set once and applies to every search in that terminal session.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

### Writing a Failing Test for Case-Insensitive Search

Following TDD, first add a failing test for a new `search_case_insensitive`
function, and rename the old test from `one_result` to `case_sensitive`:

<Listing number="12-20" file-name="src/lib.rs" caption="Adding a new failing test for the case-insensitive function we’re about to add">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

- The old test’s `contents` gains `"Duct tape."`, which must **not** match
  `"duct"` in a case-sensitive search. This guards against breaking the
  existing behavior. The test passes now and should keep passing.
- The new test’s query `"rUsT"` must match both `"Rust:"` and `"Trust me."`.
- It fails to compile because the function doesn’t exist yet. Optionally, add
  a stub returning an empty vector (as in Listing 12-16) to watch it compile
  and fail.

### Implementing the `search_case_insensitive` Function

It is `search`, but with both `query` and each `line` lowercased before
comparing:

<Listing number="12-21" file-name="src/lib.rs" caption="Defining the `search_case_insensitive` function to lowercase the query and the line before comparing them">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

- `let query = query.to_lowercase();` **shadows** the parameter, so `"rust"`,
  `"RUST"`, `"Rust"`, and `"rUsT"` are all treated as `"rust"`. `to_lowercase`
  handles basic Unicode but isn’t 100 percent accurate; a real application would
  need more work.
- `query` is now a `String`, not a `&str`. `to_lowercase` creates new data:
  `"rUsT"` contains no lowercase `u` or `t` to point at, so a new `String` must
  be allocated. `contains` takes a string slice, so the call is
  `contains(&query)`.
- `line.to_lowercase()` is called for each line.

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

Now wire it in. Adding an `ignore_case` field to `Config` causes compile errors,
because nothing initializes it yet:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

`run` picks the function based on `ignore_case`. This still doesn’t compile:

<Listing number="12-22" file-name="src/main.rs" caption="Calling either `search` or `search_case_insensitive` based on the value in `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

Finally, read the variable using `env::var` (`env` is already in scope):

<Listing number="12-23" file-name="src/main.rs" caption="Checking for any value in an environment variable named `IGNORE_CASE`">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

- `env::var("IGNORE_CASE")` returns `Ok(value)` if the variable is set to
  anything, and `Err` if it isn’t set.
- `.is_ok()` turns that into a `bool`. Only whether the variable is set
  matters, not its value, so `unwrap`, `expect`, and similar methods aren’t
  used.
- The `bool` goes into `Config`, and `run` reads it (Listing 12-22).

Without the variable, the query `to` matches only lowercase _to_:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

With `IGNORE_CASE=1`:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

In PowerShell, set the variable and run the program as separate commands:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

The variable then persists for the rest of the shell session. Unset it with:

```console
PS> Remove-Item Env:IGNORE_CASE
```

Lines with uppercase _To_ now match too:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Some programs accept both an argument and an environment variable for the same
setting, and one of them takes precedence. Exercise: control case sensitivity
through either, and decide which wins when they conflict. See the `std::env`
docs for more environment-variable features.
