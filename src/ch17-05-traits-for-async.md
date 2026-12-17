<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## A Closer Look at the Traits for Async

Day-to-day async code rarely needs the details of `Future`, `Stream`, and
`StreamExt`, or of the `Pin` type and the `Unpin` trait. Sometimes you will,
though, especially when reading error messages. This section covers just
enough for those cases. The really deep dive is in other documentation.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### The `Future` Trait

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

- `Output` is what the future resolves to, like `Iterator::Item`.
- `poll` takes a special `Pin` reference as `self` and a `&mut Context`, and
  returns a `Poll<Self::Output>`:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

`Poll` looks like `Option` but means something different. `Pending` means
there is still work to do, so check again later. `Ready(T)` means the work is
done and the value is available.

> Note: Calling `poll` directly is rare. If you do, most futures must **not**
> be polled again after returning `Ready`, and many panic if they are. Futures
> that allow it say so explicitly in their docs. This is like `Iterator::next`.

`await` compiles to calls to `poll`. Listing 17-4 becomes something roughly, but
not exactly, like:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

On `Pending` it must try again and again until the future is ready, so a loop:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

Compiled literally, though, every `await` would **block**, which is the
opposite of the goal. Instead the loop hands control to something that can
pause this future, work on others, and check this one again later: the async
runtime. That scheduling and coordination is one of its main jobs.

This explains the `rx.recv` example in [“Sending Data Between Two Tasks Using
Message Passing”][message-passing]<!-- ignore -->. `recv` returns a future, and
awaiting it polls it. `Poll::Pending` tells the runtime the future isn’t ready.
`Poll::Ready(Some(message))` or `Poll::Ready(None)` means it is, and the runtime
advances it. How runtimes do this in detail is out of scope. The basic mechanism
is that a runtime polls each future it is responsible for and puts it back to
sleep while it isn’t ready. The `Context` carries a _waker_, which the future
uses to tell the runtime when to poll it again; that is how polling stays lazy
instead of busy-waiting.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### The `Pin` Type and the `Unpin` Trait

`join!` in Listing 17-13 awaited three futures, but often the number of futures
is known only at runtime, in a collection. Using a vector and
`trpl::join_all`, which doesn’t compile yet:

<Listing number="17-23" caption="Awaiting futures in a collection"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

Each future is boxed into a _trait object_ (as with `Box<dyn Error>` in
“Returning Errors from `run`” in Chapter 12; trait objects are covered in
Chapter 18), so they can be treated as one type. That is necessary even though
every block is a `Future<Output = ()>`: `Future` is a trait, and the compiler
generates a **unique enum for each async block**, even when the output types
are identical. Just as two different handwritten structs can’t go in one `Vec`,
neither can these compiler-generated types. The error:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

- The note suggests `pin!`: _pinning_ means putting the value in a `Pin`,
  which guarantees it **won’t move in memory**. It is needed because
  `dyn Future<Output = ()>` doesn’t implement `Unpin`.
- `join_all` returns a `JoinAll<F>` with `F: Future`. A directly awaited future
  is **pinned implicitly** by `await`, which is why `pin!` isn’t needed
  everywhere.
- Here, though, a new future (`JoinAll`) is built from a collection. Every item
  must implement `Future`, and **`Box<T>` implements `Future` only if `T` is a
  future that implements `Unpin`**.

To understand this, look at `Future` again, focusing on pinning:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

`cx: &mut Context` is how a runtime knows when to check a future while staying
lazy. It usually matters only when writing a custom `Future`. The new part is
the **type annotation on `self`**. It works like annotations on other
parameters, with two differences:

- It tells Rust what type `self` must be for the method to be called.
- It can’t be just any type. It’s restricted to the type on which the method is
  implemented, a reference or smart pointer to that type, or a `Pin` wrapping a
  reference to that type.

More on this syntax in [Chapter 18][ch-18]<!-- ignore -->. For now: polling
requires a `Pin`-wrapped `&mut` to the future.

`Pin` wraps pointer-like types such as `&`, `&mut`, `Box`, and `Rc`. Technically
it works with types implementing `Deref` or `DerefMut`, which in practice means
references and smart pointers. `Pin` isn’t a pointer and has no behavior of its
own, unlike `Rc`’s or `Arc`’s counting. It is purely a tool the compiler uses to
enforce constraints on pointer usage. How does it relate to `Unpin`, and why
does `poll` need it?

The await points of a future compile to a state machine, which the compiler
checks against the normal ownership and borrowing rules. For each stretch from
one await point to the next (or to the end of the block), Rust works out what
data is needed and creates a variant of the state machine with the access it
needs: ownership, or a mutable or immutable reference. Ownership and borrowing
mistakes inside a block are caught by the borrow checker. **Moving** the future,
by pushing it into a `Vec` for `join_all` or returning it from a function, moves
the state machine itself. And unlike most Rust types, these futures **can hold
references to themselves** in a variant’s fields:

<figure>

<img alt="A single-column, three-row table representing a future, fut1, which has data values 0 and 1 in the first two rows and an arrow pointing from the third row back to the second row, representing an internal reference within the future." src="img/trpl17-04.svg" class="center" />

<figcaption>Figure 17-4: A self-referential data type</figcaption>

</figure>

Moving a self-referential object is unsafe by default. References point to
actual memory addresses, so after the move the internal references point to the
old location, which is now invalid. Its value no longer tracks changes, and,
more importantly, the memory may be reused for something else, so you could
later read completely unrelated data:

<figure>

<img alt="Two tables, depicting two futures, fut1 and fut2, each of which has one column and three rows, representing the result of having moved a future out of fut1 into fut2. The first, fut1, is grayed out, with a question mark in each index, representing unknown memory. The second, fut2, has 0 and 1 in the first and second rows and an arrow pointing from its third row back to the second row of fut1, representing a pointer that is referencing the old location in memory of the future before it was moved." src="img/trpl17-05.svg" class="center" />

<figcaption>Figure 17-5: The unsafe result of moving a self-referential data type</figcaption>

</figure>

The compiler could in theory update every reference on each move, but that
could be expensive, especially with a whole web of references. Instead, if the
structure **doesn’t move**, nothing needs updating. In safe code, the borrow
checker already forbids moving anything that has an active reference to it.
`Pin` builds on that: wrapping a pointer in `Pin` means **the value it points
to** can no longer move. With `Pin<Box<SomeType>>`, the `SomeType` value is
pinned, **not** the `Box` pointer:

<figure>

<img alt="Three boxes laid out side by side. The first is labeled “Pin”, the second “b1”, and the third “pinned”. Within “pinned” is a table labeled “fut”, with a single column; it represents a future with cells for each part of the data structure. Its first cell has the value “0”, its second cell has an arrow coming out of it and pointing to the fourth and final cell, which has the value “1” in it, and the third cell has dashed lines and an ellipsis to indicate there may be other parts to the data structure. All together, the “fut” table represents a future which is self-referential. An arrow leaves the box labeled “Pin”, goes through the box labeled “b1” and terminates inside the “pinned” box at the “fut” table." src="img/trpl17-06.svg" class="center" />

<figcaption>Figure 17-6: Pinning a `Box` that points to a self-referential future type</figcaption>

</figure>

The `Box` can still move freely. What matters is that the referenced data stays
in place, and a pointer that moves while its pointee doesn’t is fine.
(Exercise: read the docs for these types and the `std::pin` module and work out
how to do this with a `Pin` wrapping a `Box`.) The self-referential type itself
can’t move because it is still pinned:

<figure>

<img alt="Four boxes laid out in three rough columns, identical to the previous diagram with a change to the second column. Now there are two boxes in the second column, labeled “b1” and “b2”, “b1” is grayed out, and the arrow from “Pin” goes through “b2” instead of “b1”, indicating that the pointer has moved from “b1” to “b2”, but the data in “pinned” has not moved." src="img/trpl17-07.svg" class="center" />

<figcaption>Figure 17-7: Moving a `Box` which points to a self-referential future type</figcaption>

</figure>

Most types, however, are perfectly safe to move even behind a `Pin`. Pinning
matters only for types with internal references. Numbers and Booleans have
none, and neither do most everyday types; a `Vec` can be moved around without
worry. Yet a `Pin<Vec<String>>` would force you to use `Pin`’s safe but
restrictive API, even though a `Vec<String>` is always safe to move when nothing
else references it. **`Unpin`** tells the compiler that moving such values is
fine.

- `Unpin` is a marker trait, like `Send` and `Sync`, with no functionality of
  its own. Marker traits only tell the compiler that a type is safe to use in a
  particular context. `Unpin` says the type does **not** need to uphold any
  guarantees about whether the value can be safely moved.

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

- Like `Send` and `Sync`, the compiler implements `Unpin` automatically for
  every type where it can prove it is safe. The opt-out is written
  <code>impl !Unpin for <em>SomeType</em></code>, for a type that _does_ need
  those guarantees to be safe whenever a pointer to it is used in a `Pin`.
- Two things to remember: `Unpin` is the **normal** case and `!Unpin` the
  special one; and whether a type is `Unpin` or `!Unpin` **only matters behind a
  pinned pointer** such as <code>Pin<&mut <em>SomeType</em>></code>.

For example, a `String` (a length plus its UTF-8 bytes) can be wrapped in `Pin`,
but `String` implements `Unpin`, as most types do:

<figure>

<img alt="A box labeled “Pin” on the left with an arrow going from it to a box labeled “String” on the right. The “String” box contains the data 5usize, representing the length of the string, and the letters “h”, “e”, “l”, “l”, and “o” representing the characters of the string “hello” stored in this String instance. A dotted rectangle surrounds the “String” box and its label, but not the “Pin” box." src="img/trpl17-08.svg" class="center" />

<figcaption>Figure 17-8: Pinning a `String`; the dotted line indicates that the `String` implements the `Unpin` trait and thus is not pinned</figcaption>

</figure>

So things that would be illegal for a `!Unpin` type are allowed, such as
replacing one string with another at the same memory location. That doesn’t
violate the `Pin` contract because `String` has no internal references, which
is exactly why it is `Unpin`:

<figure>

<img alt="The same “hello” string data from the previous example, now labeled “s1” and grayed out. The “Pin” box from the previous example now points to a different String instance, one that is labeled “s2”, is valid, has a length of 7usize, and contains the characters of the string “goodbye”. s2 is surrounded by a dotted rectangle because it, too, implements the Unpin trait." src="img/trpl17-09.svg" class="center" />

<figcaption>Figure 17-9: Replacing the `String` with an entirely different `String` in memory</figcaption>

</figure>

Back to Listing 17-23: the async-block futures were moved into a
`Vec<Box<dyn Future<Output = ()>>>`, but they may contain internal references,
so they aren’t automatically `Unpin`. Pin them with `pin!` where each one is
defined, and change the trait object type, so the `Vec` holds `Pin` values whose
underlying futures are guaranteed not to move:

<Listing number="17-24" caption="Pinning the futures to enable moving them into the vector">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

It compiles and runs, and futures could now be added to or removed from the
vector at runtime before joining them all.

`Pin` and `Unpin` matter mostly for lower-level libraries and for runtimes
themselves, not everyday code. When they show up in errors, you now know how to
fix them. (`Box::pin(fut)` gives a heap-pinned future that can outlive the
current scope, while `pin!` pins on the stack.)

> Note: `Pin` and `Unpin` make it possible to safely implement a whole class of
> complex, self-referential types that would otherwise be very hard to get
> right. They show up mostly in async Rust today, but occasionally elsewhere too.
>
> The details and the rules they must uphold are covered extensively in the
> `std::pin` API docs, a good place to learn more.
>
> For even more detail on how things work under the hood, see Chapters
> [2][under-the-hood]<!-- ignore --> and
> [4][pinning]<!-- ignore --> of
> [_Asynchronous Programming in Rust_][async-book].

### The `Stream` Trait

Streams are like asynchronous iterators. Unlike `Iterator` and `Future`,
`Stream` has **no definition in the standard library** as of this writing, but a
very common definition from the `futures` crate is used throughout the
ecosystem. `Iterator` contributes the idea of a sequence (`next` returns
`Option<Self::Item>`), and `Future` contributes readiness over time (`poll`
returns `Poll<Self::Output>`). Combined:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

- `Item` is the type of the items, which can number zero or more, as with
  `Iterator`. A `Future` always has exactly one `Output`, even if it is `()`.
- `poll_next` polls like `Future::poll` and yields a sequence like
  `Iterator::next`. Its return type is `Poll<Option<Item>>`: the outer `Poll`
  is checked for readiness, as with a future, and the inner `Option` says
  whether more items remain, as with an iterator.

Something very like this will probably end up in the standard library. In the
meantime it is part of most runtimes’ toolkits, so you can rely on it.

The examples in [“Streams: Futures in Sequence”][streams]<!-- ignore --> used
`next` and `StreamExt`, not `poll_next` and `Stream`. You _could_ hand-write
`Stream` state machines against `poll_next`, just as you could poll futures
directly, but `await` is much nicer, and `StreamExt` provides `next` for that:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> Note: The actual definition used earlier in the chapter is slightly
> different, because it supports Rust versions that predate async functions in
> traits:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> `Next` is a `struct` that implements `Future`. `Next<'_, Self>` names the
> lifetime of the reference to `self`, so `await` works with this method.

- `StreamExt` is where all the useful stream methods live. It is
  **automatically implemented for every `Stream`** (a blanket implementation).
  The two traits are separate so the community can iterate on convenience APIs
  without affecting the foundational trait.
- In `trpl`’s version, `StreamExt` defines `next` and also provides a default
  implementation that correctly handles calling `Stream::poll_next`. To write
  your own streaming type you **only implement `Stream`**, and its users get
  all of `StreamExt` automatically.

Finally: how futures (including streams), tasks, and threads fit together.

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
