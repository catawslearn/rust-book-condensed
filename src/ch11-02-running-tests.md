## Controlling How Tests Are Run

`cargo test` compiles in test mode and runs the resulting test binary. By
default it runs all tests **in parallel** and **captures output**, so that only
the results are displayed. Options before `--` go to `cargo test`, and options
after it go to the test binary:

- `cargo test --help`: options for `cargo test`.
- `cargo test -- --help`: options for the test binary.

Both are documented in [the “Tests” section of _The `rustc` Book_][tests].

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### Running Tests in Parallel or Consecutively

Tests run in parallel on threads, which gives faster feedback. So tests must not
depend on each other or on shared state, including the shared environment such
as the current directory or environment variables. For example, if every test
writes _test-output.txt_ and then reads it back expecting its own value, one
test can overwrite the file between another’s write and read. That test fails
because of interference, not because the code is wrong. Fix it by using a
different file per test, or run tests one at a time. `--test-threads` sets the
number of threads:

```console
$ cargo test -- --test-threads=1
```

With 1 there is no parallelism. It is slower, but tests that share state can’t
interfere.

### Showing Function Output

stdout from **passing** tests is captured and not shown. A **failing** test’s
stdout is shown with its failure message:

<Listing number="11-10" file-name="src/lib.rs" caption="Tests for a function that calls `println!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

`I got the value 4`, from the passing test, is missing. `I got the value 8`, from
the failing test, appears in the failure section along with the cause. To see
output from passing tests too:

```console
$ cargo test -- --show-output
```

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Running a Subset of Tests by Name

To run only some tests, pass a name argument to `cargo test`. Given three tests:

<Listing number="11-11" file-name="src/lib.rs" caption="Three tests with three different names">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

With no arguments, all of them run in parallel:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Running Single Tests

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Only `one_hundred` ran. The summary shows `2 filtered out`. **Only the first
name argument is used**; you can’t list several names.

#### Filtering to Run Multiple Tests

The argument is a **substring** match, so `cargo test add` runs every test whose
name contains `add`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

`one_hundred` is filtered out. A test’s name includes its module path (such as
`tests::add_two_and_two`), so filtering on a module name runs all tests in that
module.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### Ignoring Tests Unless Specifically Requested

Mark slow tests with `#[ignore]` (after `#[test]`) to exclude them from normal
runs:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

`expensive_test` is listed as `ignored`. To run only the ignored tests:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

- `cargo test`: quick results, skipping ignored tests.
- `cargo test -- --ignored`: only the ignored tests, when you have time to
  wait.
- `cargo test -- --include-ignored`: all tests, ignored or not.
