<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## Adding Functionality with Test-Driven Development

With the logic in _src/lib.rs_, tests can call functions directly with various
arguments and check return values, without running the binary. `search` is
built with test-driven development (TDD):

1. Write a test that fails and run it to make sure it fails for the reason you
   expect.
2. Write or modify just enough code to make the new test pass.
3. Refactor the code you just added or changed and make sure the tests continue
   to pass.
4. Repeat from step 1!

TDD is one of many ways to write software. It can drive design, and writing the
test first keeps coverage high throughout.

### Writing a Failing Test

Add a `tests` module (as in [Chapter 11][ch11-anatomy]<!-- ignore -->). The test
states the desired behavior: given a query and text, return only the lines that
contain the query.

<Listing number="12-15" file-name="src/lib.rs" caption="Creating a failing test for the `search` function for the functionality we wish we had">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

The query is `"duct"`, and only one of the three lines contains it. The `\`
after the opening quote stops the string literal from starting with a newline.

Right now `unimplemented!` panics with “not implemented”. The smallest next step
is to return an empty vector, so the test compiles and **fails** because `[]`
doesn’t equal `["safe, fast, productive."]`:

<Listing number="12-16" file-name="src/lib.rs" caption="Defining just enough of the `search` function so that calling it won’t panic">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

**Why `'a`**: lifetime parameters connect argument lifetimes to the return
value ([Chapter 10][ch10-lifetimes]<!-- ignore -->). The returned slices point
into `contents`, not `query`, so the result lives as long as `contents`. This
matters because a slice is valid only while the data it refers to is valid. If
the compiler assumed the slices came from `query`, its safety checks would be
wrong. Without annotations:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Rust can’t tell which parameter the output borrows from. **The help text is
wrong here**: it suggests giving every parameter and the output the same
lifetime. Only `contents` holds the text being returned, so only `contents`
should be tied to the result. Other languages don’t ask you to connect
arguments to return values in signatures; it gets easier with practice. Compare
with [“Validating References with
Lifetimes”][validating-references-with-lifetimes]<!-- ignore -->.

### Writing Code to Pass the Test

The plan:

1. Iterate through each line of the contents.
2. Check whether the line contains our query string.
3. If it does, add it to the list of values we’re returning.
4. If it doesn’t, do nothing.
5. Return the list of results that match.

#### Iterating Through Lines with the `lines` Method

`str::lines` returns an iterator over lines. This doesn’t compile yet:

<Listing number="12-17" file-name="src/lib.rs" caption="Iterating through each line in `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

Iterators are covered in [Chapter 13][ch13-iterators]<!-- ignore -->. A `for`
loop over an iterator was already used in [Listing 3-5][ch3-iter]<!-- ignore
-->.

#### Searching Each Line for the Query

`str::contains` checks for a substring. This still doesn’t compile, because
nothing is returned yet:

<Listing number="12-18" file-name="src/lib.rs" caption="Adding functionality to see whether the line contains the string in `query`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

#### Storing Matching Lines

Push matching lines into a `mut` vector and return it after the loop:

<Listing number="12-19" file-name="src/lib.rs" caption="Storing the lines that match so that we can return them">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

The test passes. The next TDD step would be refactoring while keeping tests
green. This code doesn’t use iterator features well; [Chapter
13][ch13-iterators]<!-- ignore --> improves it.

The whole program now works. Searching for _frog_ matches one line:

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

_body_ matches several lines:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

_monomorphization_ matches nothing:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

The project has covered application structure, file I/O, lifetimes, testing,
and command line parsing. Still to come: environment variables and printing to
standard error, both useful in command line programs.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
