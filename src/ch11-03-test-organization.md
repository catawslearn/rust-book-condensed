## Test Organization

The Rust community divides tests into two kinds:

- _Unit tests_: small and focused. They test one module in isolation and can
  test private interfaces.
- _Integration tests_: entirely external to your library. They use only the
  public interface, like any other external code, and may exercise several
  modules per test.

Both are needed to check that the pieces work separately and together.

### Unit Tests

Unit tests check each unit in isolation, to quickly pinpoint what does and
doesn’t work. They go **in _src_, in the same file as the code they test**. By
convention they live in a module named `tests` annotated with `cfg(test)`.

#### The `tests` Module and `#[cfg(test)]`

`#[cfg(test)]` compiles the module only for `cargo test`, not `cargo build`.
This saves compile time and keeps tests out of the built artifact. Integration
tests live in a separate directory and don’t need it. The generated code:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

`cfg` stands for _configuration_: include the following item only under the
given configuration option. Rust sets `test` when compiling and running tests.
Everything in the module is affected, including helper functions as well as the
`#[test]` functions. This is like `#ifdef TEST` in C++, but standard and set by
Cargo.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### Private Function Tests

Whether private functions should be tested directly is debated, and some
languages make it hard or impossible. Rust’s privacy rules allow it:

<Listing number="11-12" file-name="src/lib.rs" caption="Testing a private function">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

`internal_adder` isn’t `pub`. `tests` is a child module, and child modules can
use their ancestors’ items (see [“Paths for Referring to an Item in the Module
Tree”][paths]<!-- ignore -->), so `use super::*` makes it callable. Nothing
forces you to test private functions.

### Integration Tests

Integration tests are external to your library and can call only its public
API. They check that parts that work on their own also work together, since
integration can break units that are individually correct.

#### The _tests_ Directory

Put them in a top-level _tests_ directory next to _src_. Cargo compiles **each
file there as its own crate**, and you can have any number of files. With
Listing 11-12 still in _src/lib.rs_:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

<Listing number="11-13" file-name="tests/integration_test.rs" caption="An integration test of a function in the `adder` crate">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

- Each file is a separate crate, so it needs `use adder::add_two;`, which unit
  tests didn’t need.
- No `#[cfg(test)]` is needed. Cargo compiles _tests_ only during `cargo test`.

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

The output has three sections: unit tests, integration tests, and doc tests.
**If any test in a section fails, the later sections don’t run.** For example,
integration and doc tests run only if all unit tests pass.

- Unit tests: one line per test (`internal` from Listing 11-12), then a
  summary.
- Integration tests: start with `Running tests/integration_test.rs`, then one
  line per test function and a summary, before `Doc-tests adder`.
- Each integration test file gets its own section.

A test function name still filters. To run all tests in one integration test
file, use `--test <file name>`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

This runs only _tests/integration_test.rs_.

#### Submodules in Integration Tests

You may want several files in _tests_, for example grouped by functionality.
Each file being its own crate gives it a separate scope, closer to how end
users use the crate. But it also means files in _tests_ don’t behave like files
in _src_ (Chapter 7).

The difference shows when sharing helpers. Following [“Separating Modules into
Different Files”][separating-modules-into-files]<!-- ignore -->, you might put a
`setup` function, to be called from tests in several files, in
_tests/common.rs_:

<span class="filename">Filename: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

`common` then gets its own section in the output, with `running 0 tests`, even
though it has no tests and `setup` isn’t called anywhere:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

The fix is to use _tests/common/mod.rs_ instead:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

This is the older module file naming convention (see [“Alternate File
Paths”][alt-paths]<!-- ignore -->). **Files in subdirectories of _tests_ aren’t
compiled as separate crates** and get no section in the output. Move `setup`
there, delete _tests/common.rs_, and use it from any test file as a module:

<span class="filename">Filename: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

`mod common;` is an ordinary module declaration (as in Listing 7-21), and the
test calls `common::setup()`.

#### Integration Tests for Binary Crates

If the crate has only _src/main.rs_ and no _src/lib.rs_, integration tests in
_tests_ can’t `use` its functions. Only library crates expose items to other
crates, and binary crates are meant to be run on their own. That is one reason
binary projects keep _src/main.rs_ thin and put the logic in _src/lib.rs_.
Integration tests then test the library with `use`, and the small _main.rs_
glue doesn’t need tests of its own.

## Summary

Tests specify how code should behave and keep it working as it changes. Unit
tests exercise parts of a library separately and can test private
implementation details. Integration tests check that parts work together,
through the public API, the same way external code will use it. Types and
ownership prevent some bugs, but tests are still needed for logic bugs. Next: a
project combining everything so far.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
