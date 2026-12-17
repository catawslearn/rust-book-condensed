## The Slice Type

A _slice_ is a reference to a contiguous sequence of elements in a
[collection](ch08-00-common-collections.md)<!-- ignore -->. It is a kind of
reference, so it doesn’t own anything. In C++ terms, `&str` is a
`std::string_view` and `&[T]` is a `std::span<T>`, but borrow-checked, so they
can’t dangle.

Motivating problem: return the first word of a space-separated string, or the
whole string if it has no space.

> Note: This section assumes ASCII. UTF-8 is covered in [“Storing UTF-8 Encoded
> Text with Strings”][strings]<!-- ignore -->.

```rust,ignore
fn first_word(s: &String) -> ?
```

Borrowing `&String` is fine. Idiomatic functions don’t take ownership unless
they need it. Without slices, there is no way to return _part_ of a string, so
return the index of the end of the word instead:

<Listing number="4-7" file-name="src/main.rs" caption="The `first_word` function that returns a byte index value into the `String` parameter">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

`as_bytes` gives the `String` as an array of bytes:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

`iter()` yields each element. `enumerate()` wraps it and yields `(index,
&element)` tuples (iterators: [Chapter 13][ch13]<!-- ignore -->). The `for`
pattern `(i, &item)` destructures the tuple. `&item` matches the reference, so
`item` is the byte itself (patterns: [Chapter 6][ch6]<!-- ignore -->):

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

`b' '` is a byte literal. The loop returns the index of the first space, or
`s.len()` if there is none:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

The problem: the returned `usize` means something only for that `String` in its
current state, and nothing ties the two together:

<Listing number="4-8" file-name="src/main.rs" caption="Storing the result from calling the `first_word` function and then changing the `String` contents">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

This compiles, and it would still compile if `word` were used after
`s.clear()`. `word` is still `5`, and using it to index the now-empty `s` is a
bug. A `second_word` makes it worse: it needs start and end indices, so there
are three unrelated values to keep in sync:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

### String Slices

A _string slice_ references a contiguous part of a `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

`&s[start..end]` covers indices from `start` up to but not including `end`.
Internally, a slice is a pointer to the starting byte plus a length (`end -
start`). So `let world = &s[6..11];` is a pointer to byte 6 of `s` with length
5:

<img alt="Three tables: a table representing the stack data of s, which points
to the byte at index 0 in a table of the string data &quot;hello world&quot; on
the heap. The third table represents the stack data of the slice world, which
has a length value of 5 and points to byte 6 of the heap data table."
src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Figure 4-7: A string slice referring to part of a
`String`</span>

Range shorthands: leave out the start to begin at 0, leave out the end to run to
`len`, or leave out both for the whole string:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Note: String slice indices must fall on UTF-8 character boundaries. Slicing in
> the middle of a multibyte character makes the program exit with an error (a
> panic).

The string slice type is `&str`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

The result is now one value tied to the underlying data: a reference to the
start plus an element count. `second_word` works the same way:

```rust,ignore
fn second_word(s: &String) -> &str {
```

The compiler now keeps references into the `String` valid, so the bug from
Listing 4-8 becomes a compile error instead of a silent logic error:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

`clear` truncates the `String`, so it needs a `&mut`. The `println!` after it
still uses `word`, an immutable borrow, so both borrows would be alive at once,
which the rules forbid. A whole class of iterator- and reference-invalidation
bugs is gone at compile time.

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### String Literals as Slices

```rust
let s = "Hello, world!";
```

`s` has type `&str`: a slice pointing into the binary. That is why literals are
immutable, since `&str` is an immutable reference.

#### String Slices as Parameters

Rather than this:

```rust,ignore
fn first_word(s: &String) -> &str {
```

experienced Rustaceans write `&str`, which accepts both `&String` and `&str`:

<Listing number="4-9" caption="Improving the `first_word` function by using a string slice for the type of the `s` parameter">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Pass a `&str` directly. For a `String`, pass a slice of it or a `&String`; the
latter converts automatically through _deref coercion_ (see [“Using Deref
Coercions in Functions and Methods”][deref-coercions]<!-- ignore -->). This
makes the API more general with no loss of functionality. It is the same advice
as preferring `std::string_view` parameters over `const std::string&`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Other Slices

There is a general slice type too. For an array:

```rust
let a = [1, 2, 3, 4, 5];
```

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

The type is `&[i32]`. Like a string slice, it stores a reference to the first
element plus a length. It is used for all kinds of collections (vectors:
Chapter 8).

## Summary

Ownership, borrowing, and slices give compile-time memory safety with the
control of a systems language. Because owners clean up automatically when they
go out of scope, you don’t write or debug cleanup code. Ownership comes up
throughout the rest of the book.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods
