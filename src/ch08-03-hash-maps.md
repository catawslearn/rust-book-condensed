## Storing Keys with Associated Values in Hash Maps

`HashMap<K, V>` maps keys of type `K` to values of type `V` using a _hashing
function_, which decides where keys and values go in memory. Other languages
call it a hash, map, object, hash table, dictionary, or associative array. It is
`std::unordered_map`, not the ordered `std::map`. Lookup is by a key of any
type, for example team name to score. Only the basics are covered here; see
the standard library docs for much more.

### Creating a New Hash Map

`new` plus `insert`. Blue starts with 10 points and Yellow with 50:

<Listing number="8-20" caption="Creating a new hash map and inserting some keys and values">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

- `HashMap` is **not in the prelude** (it is the least used of the three), so it
  needs `use std::collections::HashMap`. There is also no built-in construction
  macro like `vec!`.
- Data lives on the heap.
- It is homogeneous: all keys share one type, and all values share one type.

### Accessing Values in a Hash Map

<Listing number="8-21" caption="Accessing the score for the Blue team stored in the hash map">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

`get` returns `Option<&V>`, which is `None` if the key is missing. `copied()`
turns `Option<&i32>` into `Option<i32>`, and `unwrap_or(0)` supplies a default,
so `score` is `10`.

Iterating gives `(key, value)` pairs **in arbitrary order**:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### Managing Ownership in Hash Maps

`Copy` types such as `i32` are copied in. Owned values such as `String` are
**moved** into the map, which becomes their owner:

<Listing number="8-22" caption="Showing that keys and values are owned by the hash map once they’re inserted">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

`field_name` and `field_value` can’t be used after `insert`. If you insert
references instead, nothing is moved, but the referenced values must outlive the
map (see [“Validating References with
Lifetimes”][validating-references-with-lifetimes]<!-- ignore -->).

### Updating a Hash Map

Each key has exactly one value at a time, but several keys can share a value
(Blue and Yellow could both be `10`). When a key already has a value, you can
replace it, keep the old one, or combine the two.

#### Overwriting a Value

Inserting an existing key replaces its value. This prints `{"Blue": 25}`:

<Listing number="8-23" caption="Replacing a value stored with a particular key">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Adding a Key and Value Only If a Key Isn’t Present

`entry(key)` returns an `Entry` enum representing a value that may or may not
exist. `or_insert(v)` returns a `&mut V` to the existing value, or inserts `v`
and returns a `&mut` to it. This is like Kotlin’s `getOrPut`:

<Listing number="8-24" caption="Using the `entry` method to only insert if the key does not already have a value">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

This prints `{"Yellow": 50, "Blue": 10}`: Yellow is inserted, and Blue keeps its
10. It is cleaner than writing the check by hand and works better with the
borrow checker.

#### Updating a Value Based on the Old Value

Word counting: insert `0` the first time a word is seen, then increment:

<Listing number="8-25" caption="Counting occurrences of words using a hash map that stores words and counts">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

This prints `{"world": 2, "hello": 1, "wonderful": 1}`, in some order (see
[“Accessing Values in a Hash Map”][access]<!-- ignore -->).

- `split_whitespace` iterates over subslices of `text` separated by whitespace.
- `or_insert` returns a `&mut V`, stored in `count`. You assign through it with
  `*count += 1`.
- The `&mut` goes out of scope at the end of each loop iteration, so the
  borrowing rules are satisfied.

### Hashing Functions

The default hasher is _SipHash_, which resists hash-table denial-of-service
(DoS) attacks[^siphash]<!-- ignore -->. It isn’t the fastest, but the security is
worth the cost. If profiling shows it’s too slow, specify a different _hasher_:
a type implementing the `BuildHasher` trait (traits: [Chapter 10][traits]<!--
ignore -->). Ready-made hashers are on [crates.io](https://crates.io/)<!--
ignore -->.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

## Summary

Exercises:

1. Given a list of integers, use a vector and return the median (when sorted,
   the value in the middle position) and mode (the value that occurs most
   often; a hash map will be helpful here) of the list.
1. Convert strings to Pig Latin. The first consonant of each word is moved to
   the end of the word and _ay_ is added, so _first_ becomes _irst-fay_. Words
   that start with a vowel have _hay_ added to the end instead (_apple_ becomes
   _apple-hay_). Keep in mind the details about UTF-8 encoding!
1. Using a hash map and vectors, create a text interface to allow a user to add
   employee names to a department in a company; for example, “Add Sally to
   Engineering” or “Add Amir to Sales.” Then, let the user retrieve a list of
   all people in a department or all people in the company by department, sorted
   alphabetically.

The API docs for vectors, strings, and hash maps will help. Next: error
handling.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
