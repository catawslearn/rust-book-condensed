<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

## Streams: Futures in Sequence

The async channel receiver (see [“Message Passing”][17-02-messages]<!-- ignore
-->), whose `recv` yields a sequence of items over time, is an example of a
_stream_. Many things are naturally streams: items arriving in a queue, chunks
pulled incrementally from the filesystem when the data is too large for memory,
data arriving over the network. Streams are futures, so they combine with other
futures, for example to batch events and avoid too many network calls, to put
timeouts on sequences of long-running operations, or to throttle UI events and
avoid needless work. They are like Kotlin `Flow`.

Compared with iterators (see [“The Iterator Trait and the `next`
Method”][iterator-trait]<!-- ignore -->):

- **Time**: iterators are synchronous, and a stream is asynchronous.
- **API**: `Iterator` has a synchronous `next`. `trpl::Receiver` has an async
  `recv`. The general stream API provides the next item like `Iterator` does,
  but asynchronously.

The similarity is deliberate: a stream is asynchronous iteration, and **any
iterator can become a stream**. As with an iterator, call `next` and await the
result. This doesn’t compile yet:

<Listing number="17-21" caption="Creating a stream from an iterator and printing its values" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

An array is turned into an iterator, `map` doubles the values,
`trpl::stream_from_iter` converts it to a stream, and `while let` loops over the
items as they arrive. The compiler reports no `next` method:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

Trait methods require the trait to be in scope, and the trait here is
**`StreamExt`**, not `Stream`. `Ext` (short for _extension_) is a common Rust
naming pattern for a trait that extends another.

- `Stream` is a low-level interface that effectively combines `Iterator` and
  `Future`.
- `StreamExt` adds a higher-level API on top: `next` plus utility methods like
  those on `Iterator`, available for every `Stream` through a blanket
  implementation.
- **Neither is in the standard library yet**, but most ecosystem crates use
  similar definitions.

The fix is `use trpl::StreamExt;`:

<Listing number="17-22" caption="Successfully using an iterator as the basis for a stream" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

It works, and with `StreamExt` in scope, all its utility methods are available,
just as with iterators.

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
