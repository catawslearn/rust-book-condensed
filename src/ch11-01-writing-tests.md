## How to Write Tests

_Tests_ are Rust functions that verify that non-test code works as expected.
They typically:

- Set up any needed data or state.
- Run the code you want to test.
- Assert that the results are what you expect.

The tools are the `test` attribute, some assertion macros, and the
`should_panic` attribute.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### Structuring Test Functions

A test is a function annotated with `#[test]`. Attributes are metadata on code,
like `derive` in Chapter 5. `cargo test` builds a test-runner binary that runs
every annotated function and reports pass or fail. `cargo new --lib` generates
a template test module, and you can add any number of test functions and
modules.

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

<Listing number="11-1" file-name="src/lib.rs" caption="The code generated automatically by `cargo new`">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

`add` is just something to test. `#[test]` marks `it_works` as a test. It is
needed because the `tests` module may also contain non-test helper functions.
`assert_eq!` checks that `add(2, 2)` equals 4.

<Listing number="11-2" caption="The output from running the automatically generated test">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Reading the output:

- `running 1 test`, then `tests::it_works ... ok`.
- `test result: ok.` means all tests passed. `1 passed; 0 failed` are the
  counts.
- `0 ignored`: tests can be marked ignored (see [“Ignoring Tests Unless
  Specifically Requested”][ignoring]<!-- ignore -->).
- `0 filtered out`: `cargo test <name>` runs only matching tests, which is
  called _filtering_ (see [“Running a Subset of Tests by Name”][subset]<!--
  ignore -->).
- `0 measured`: benchmark tests, available only on nightly at the time of
  writing. See [the documentation about benchmark tests][bench].
- `Doc-tests adder`: code examples in API documentation are compiled and run
  as tests, which keeps docs and code in sync (see [“Documentation Comments as
  Tests”][doc-comments]<!-- ignore -->).

Renaming the test to `exploration`:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

**A test fails when it panics.** Each test runs in its own thread. When the main
thread sees that a test thread has died, the test is marked as failed:

<Listing number="11-3" file-name="src/lib.rs" caption="Adding a second test that will fail because we call the `panic!` macro">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

<Listing number="11-4" caption="Test results when one test passes and one test fails">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

`test tests::another` shows `FAILED`. Two sections appear before the summary:

1. Details for each failure: `tests::another` panicked with `Make this test
   fail` at line 17 of _src/lib.rs_.
2. The names of all failing tests. Use a name to rerun just that test (see
   [“Controlling How Tests Are Run”][controlling-how-tests-are-run]<!-- ignore
   -->).

The overall result is `FAILED`, with 1 passed and 1 failed.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### Checking Results with `assert!`

`assert!(cond)` does nothing if `cond` is `true` and calls `panic!` if it is
`false`. Using `Rectangle::can_hold` from Listing 5-15:

<Listing number="11-5" file-name="src/lib.rs" caption="The `Rectangle` struct and its `can_hold` method from Chapter 5">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

<Listing number="11-6" file-name="src/lib.rs" caption="A test for `can_hold` that checks whether a larger rectangle can indeed hold a smaller rectangle">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

`use super::*;`: `tests` is an ordinary inner module that follows the usual
visibility rules (see [“Paths for Referring to an Item in the Module
Tree”][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore -->), so
the code under test in the parent must be brought into scope. The glob brings
in everything. The test asserts that an 8×7 rectangle can hold a 5×1 one:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

The opposite case negates the result with `!`:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Introducing a bug, `<` instead of `>` for the widths:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

It is caught: 8 is not less than 5, so `can_hold` returns `false`.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### Testing Equality with `assert_eq!` and `assert_ne!`

`assert!(a == b)` works, but `assert_eq!(a, b)` and `assert_ne!(a, b)` also
**print both values** on failure, while `assert!` only reports that it got
`false`.

<Listing number="11-7" file-name="src/lib.rs" caption="Testing the function `add_two` using the `assert_eq!` macro">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

With a bug (adding `3` instead):

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

The message shows that `left == right` failed, with `left` = `5` (the result of
`add_two(2)`) and `right` = `4`.

- The arguments are named `left` and `right`, not `expected` and `actual`, and
  **order doesn’t matter**. `assert_eq!(4, result)` gives the same
  `` assertion `left == right` failed `` message.
- `assert_ne!` passes if the values differ. Use it when you don’t know what a
  value _will_ be but know what it _shouldn’t_ be, for example a function that
  changes its input in a way that depends on the day of the week.
- They use `==` and `!=` and print with `{:?}` on failure, so the operands must
  implement **`PartialEq` and `Debug`**. Primitives and most standard library
  types do. For your own types, add `#[derive(PartialEq, Debug)]` (both are
  derivable; see Listing 5-12 and [“Derivable Traits”][derivable-traits]<!--
  ignore -->).

### Adding Custom Failure Messages

Any arguments to `assert!`, `assert_eq!`, or `assert_ne!` after the required
ones are passed to `format!` (see [“Concatenating with `+` or
`format!`”][concatenating]<!-- ignore -->), giving a format string with `{}`
placeholders and their values. Use this to say what the assertion means.
Example: a greeter whose exact wording (“Hello”) will probably change, so the
test only checks that the output contains the name:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

With a bug that leaves out `name`:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

That only gives the line of the failed assertion. Add a message containing the
actual value:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

### Checking for Panics with `should_panic`

Test error conditions too. `Guess` (Listing 9-13) guarantees values in 1..=100,
so creating one out of range must panic. `#[should_panic]` (after `#[test]`)
makes the test pass if the body panics and fail if it doesn’t:

<Listing number="11-8" file-name="src/lib.rs" caption="Testing that a condition will cause a `panic!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

With a bug that removes the `> 100` check:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

The message isn’t very helpful, but given `#[should_panic]`, it means the code
didn’t panic.

**`should_panic` is imprecise**: it passes even if the code panics for the wrong
reason. Add `expected = "substring"`, and the harness checks that the panic
message contains that text. Here `new` panics with a different message for too
small and too large:

<Listing number="11-9" file-name="src/lib.rs" caption="Testing for a `panic!` with a panic message containing a specified substring">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

The test passes because `expected` is a substring of the actual message. The
full message (`Guess value must be less than or equal to 100, got 200`) would
also work. How much to specify depends on how much of the message is unique or
dynamic and how precise you want the test to be. Here the substring is enough
to prove the `else if value > 100` branch ran. Swapping the bodies of the two
branches:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

It panicked, but the message `Guess value must be greater than or equal to 1,
got 200` doesn’t contain `less than or equal to 100`, so the test fails.

### Using `Result<T, E>` in Tests

Tests may return `Result` instead of panicking:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

- The return type is `Result<(), String>`: `Ok(())` passes, and an `Err`
  holding a `String` fails.
- This allows `?` in the test body, so the test fails if any operation returns
  `Err`.
- `#[should_panic]` can’t be used on such tests. To assert that an operation
  returns `Err`, don’t use `?` on it; use `assert!(value.is_err())`.

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
