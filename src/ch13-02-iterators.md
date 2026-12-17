## Processing a Series of Items with Iterators

An iterator handles the logic of stepping through each item and deciding when
the sequence is finished, so you don’t reimplement it. Rust iterators are
**lazy**: they do nothing until a consuming method uses them up, like Kotlin
`Sequence` or C++20 range views. `iter()` on a `Vec<T>` creates one, and by
itself does nothing useful:

<Listing number="13-10" file-name="src/main.rs" caption="Creating an iterator">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

The `for` loop in Listing 3-5 implicitly created and consumed an iterator. Here
creation and use are separate, and each element is used in one iteration of the
loop:

<Listing number="13-11" file-name="src/main.rs" caption="Using an iterator in a `for` loop">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

Without iterators you would keep an index from 0, index into the vector, and
increment until reaching the length. Iterators remove that error-prone
repetition, and they work for any sequence, not only indexable structures like
vectors.

### The `Iterator` Trait and the `next` Method

All iterators implement the standard library trait `Iterator`:

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

- `type Item` and `Self::Item` declare an _associated type_ (Chapter 20).
  Implementing `Iterator` means also defining `Item`, the type of element
  the iterator yields.
- The only required method is `next`, which returns `Some(item)` and then
  `None` when the iteration is over. Compared with C++ iterators, `next`
  combines dereference, increment, and the end check in one call (similar to
  Kotlin’s `hasNext`/`next` merged into one).

Calling `next` directly:

<Listing number="13-12" file-name="src/lib.rs" caption="Calling the `next` method on an iterator">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

- `v1_iter` must be `mut`. `next` changes the iterator’s internal position,
  so each call _consumes_ (uses up) one item. A `for` loop doesn’t need `mut`
  because it takes ownership of the iterator and makes it mutable behind the
  scenes.
- `iter()` yields **immutable references** (`&T`). `into_iter()` takes
  ownership of the collection and yields owned values (`T`). `iter_mut()` yields
  `&mut T`.

### Methods That Consume the Iterator

`Iterator` has many methods with default implementations (see its API docs).
Many of them call `next`, which is why `next` is the one you must implement.
Methods that call `next` are _consuming adapters_, because they use up the
iterator. `sum` takes ownership of the iterator, calls `next` repeatedly, adds
each item to a running total, and returns the total:

<Listing number="13-13" file-name="src/lib.rs" caption="Calling the `sum` method to get the total of all items in the iterator">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

`v1_iter` can’t be used after `sum`, because `sum` took ownership of it.

### Methods That Produce Other Iterators

_Iterator adapters_ don’t consume. They wrap the iterator in a new one that
changes some aspect of it. `map(closure)` yields the closure’s result for each
item:

<Listing number="13-14" file-name="src/main.rs" caption="Calling the iterator adapter `map` to create a new iterator">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

**Nothing happens.** The closure never runs, because adapters are lazy (the
iterator types are `#[must_use]`). Consume the iterator with `collect` (used
with `env::args` in Listing 12-1), which gathers the values into a collection:

<Listing number="13-15" file-name="src/main.rs" caption="Calling the `map` method to create a new iterator, and then calling the `collect` method to consume the new iterator and create a vector">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

The result is each item incremented by 1. The closure customizes the behavior
while the `Iterator` trait supplies the iteration. Adapters can be chained to
express complex processing readably, but a consuming method is needed at the
end to get any result.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Closures That Capture Their Environment

Adapter closures commonly capture their environment. `filter(closure)` keeps the
items for which the closure returns `true`:

<Listing number="13-16" file-name="src/lib.rs" caption="Using the `filter` method with a closure that captures `shoe_size`">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

- `shoes_in_size(shoes: Vec<Shoe>, shoe_size: u32)` takes ownership of the
  vector and returns only the shoes of the given size.
- `into_iter()` creates an iterator that owns the vector, so the shoes are
  moved, not borrowed.
- `filter(|s| s.size == shoe_size)` captures `shoe_size` from the environment
  and compares each shoe’s size with it.
- `collect()` gathers the remaining items into the returned `Vec<Shoe>`.

The test confirms that only shoes of the requested size come back.
