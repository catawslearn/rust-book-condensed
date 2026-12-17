## Storing UTF-8 Encoded Text with Strings

Strings trip people up for three reasons: Rust exposes possible errors, strings
are more complex than they look, and UTF-8. A string is a collection of bytes
plus methods for treating those bytes as text. This section covers the usual
collection operations and why indexing a `String` is different.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

### Defining Strings

- The core language has one string type: the string slice `str`, usually seen
  borrowed as `&str`. It is a reference to UTF-8 data stored elsewhere.
  Literals live in the binary and are `&str`.
- `String` comes from the standard library: growable, mutable, owned, UTF-8.

“String” can mean either. Both are used heavily in the standard library, and
both are **always valid UTF-8**. (Roughly: `String` is an owned `std::string`
that guarantees UTF-8, and `&str` is a `std::string_view`.)

### Creating a New String

`String` wraps a `Vec<u8>` with extra guarantees, restrictions, and
capabilities, so many `Vec` operations exist on it too, such as `new`:

<Listing number="8-11" caption="Creating a new, empty `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

`to_string` works on any type that implements `Display`, including literals:

<Listing number="8-12" caption="Using the `to_string` method to create a `String` from a string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

`String::from` is equivalent. Which one you use is a matter of style; the
string APIs are generic and often overlap:

<Listing number="8-13" caption="Using the `String::from` function to create a `String` from a string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

Any properly encoded UTF-8 is valid:

<Listing number="8-14" caption="Storing greetings in different languages in strings">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

### Updating a String

A `String` grows like a `Vec<T>`. It can also be concatenated with `+` or
`format!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

#### Appending with `push_str` or `push`

`push_str` appends a string slice; here `s` becomes `foobar`:

<Listing number="8-15" caption="Appending a string slice to a `String` using the `push_str` method">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

It takes `&str`, so it doesn’t take ownership of its argument. `s2` is still
usable afterwards:

<Listing number="8-16" caption="Using a string slice after appending its contents to a `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

`push` appends one `char`; here `s` becomes `lol`:

<Listing number="8-17" caption="Adding one character to a `String` value using `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

#### Concatenating with `+` or `format!`

<Listing number="8-18" caption="Using the `+` operator to combine two `String` values into a new `String` value">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

`s3` is `Hello, world!`. `s1` is no longer valid, and `s2` had to be passed by
reference. Both follow from the signature of `add`, which `+` calls. With
concrete types substituted (the real one is generic, with associated types):

```rust,ignore
fn add(self, s: &str) -> String {
```

- The right operand is `&str`: you can only add a `&str` to a `String`, not two
  `String`s. `&s2` is a `&String`, but the compiler applies a **deref
  coercion** that turns it into `&s2[..]` (Chapter 15). `s2` isn’t moved and
  stays valid.
- `self` is taken **by value**, so `s1` is moved into `add`. `s1 + &s2` takes
  ownership of `s1`, appends a copy of `s2`’s contents to its buffer, and
  returns it. It looks like a lot of copying but is more efficient than that.

With several strings, `+` gets unwieldy (`s` is `tic-tac-toe`):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

`format!` works like `println!` but returns the `String`. It is easier to read,
and since it uses references it **takes ownership of none of its arguments**:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

### Indexing into Strings

`s[0]` is a compile error:

<Listing number="8-19" caption="Attempting to use indexing syntax with a `String`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

Rust strings don’t support indexing. The reason is how they are stored.

#### Internal Representation

A `String` wraps a `Vec<u8>`. Here `len` is 4, since each letter takes 1 byte
in UTF-8:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

This one starts with the Cyrillic capital _Ze_, not the digit 3. Its `len` is
**24**, not 12, because each Unicode scalar value here takes 2 bytes:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

So a byte index doesn’t always land on a valid Unicode scalar value:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

Byte 0 is `208` (the first of `З`’s two bytes, `208 151`), which isn’t a valid
character on its own. Even for Latin text, users want `h`, not `104`, from
`&"hi"[0]`. Rather than return surprising values that cause bugs found much
later, Rust refuses to compile this.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

#### Bytes, Scalar Values, and Grapheme Clusters

A string can be viewed three ways. Take the Hindi word “नमस्ते” (Devanagari):

As bytes, which is how it is stored (18 `u8`s):

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

As Unicode scalar values (Rust `char`), there are six. The fourth and sixth are
diacritics that don’t make sense on their own:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

As grapheme clusters, the closest thing to _letters_, there are four:

```text
["न", "म", "स्", "ते"]
```

Rust exposes each view so every program can pick the one it needs, whatever the
human language. One more reason for no indexing: indexing is expected to be
**O(1)**, but finding the *n*th character means walking from the start.

### Slicing Strings

It isn’t clear what string indexing should return: a byte, a `char`, a grapheme
cluster, or a slice. So Rust makes you be specific. A **range** gives a `&str`
of those bytes:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

`s` is the first 4 bytes, `Зд`. A range that splits a character, such as
`&hello[0..1]`, **panics at runtime**, like an out-of-bounds vector index:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

Be careful slicing with ranges: it can crash your program.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

### Iterating Over Strings

Say explicitly whether you want characters or bytes. `chars()` yields Unicode
scalar values:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

```text
З
д
```

`bytes()` yields raw bytes:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

```text
208
151
208
180
```

Remember that a valid scalar value can be more than 1 byte. Grapheme clusters
are complex enough that the standard library doesn’t provide them. Use a crate
from [crates.io](https://crates.io/)<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

### Handling the Complexities of Strings

Rust makes correct UTF-8 handling the default. You think about it up front,
in exchange for no non-ASCII bugs later. The standard library has many helpers
on `String` and `&str`, such as `contains` (search) and `replace` (substitute);
check the docs.
