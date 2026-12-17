## Futures and the Async Syntax

The key elements are _futures_ and the `async` and `await` keywords.

- A _future_ is a value that may not be ready now but will become ready later.
  Other languages call this a _task_ or _promise_. In Rust, futures are types
  that implement the **`Future` trait**, a common interface over
  operation-specific data structures. Each future tracks its own progress and
  what “ready” means for it.
- `async` on a block or function means it can be paused and resumed.
- Inside, `.await` _awaits a future_, waiting for it to become ready. **Every
  await is a potential pause/resume point.**
- Checking whether a future’s value is available yet is called _polling_.

C# and JavaScript use `async`/`await` too, but Rust handles the syntax quite
differently, for good reasons. The compiler lowers `async`/`await` to code that
uses the `Future` trait, just as `for` loops are lowered to code that uses
`Iterator`. You can also implement `Future` for your own types, and many
functions in this chapter return types with their own `Future` implementations.
The trait’s definition is covered at the end of the chapter.

The first program is a small web scraper: it takes two URLs from the command
line, fetches both concurrently, and reports whichever finishes first.

## Our First Async Program

To focus on async rather than on choosing ecosystem crates, the book provides
the `trpl` crate (“The Rust Programming Language”). It re-exports what this
chapter needs, mainly from [`futures`][futures-crate]<!-- ignore --> and
[`tokio`][tokio]<!-- ignore -->:

- `futures` is the official home for experimentation with async Rust code, and
  where the `Future` trait was originally designed.
- Tokio is the most widely used async runtime, especially for web applications.
  Other good runtimes exist and may suit your purpose better. `trpl` uses Tokio
  because it is well tested and widely used.

`trpl` sometimes renames or wraps APIs to keep the focus on what this chapter
needs. [Its source code][crate-source] shows which crate each re-export comes
from and has extensive comments explaining what it does.

```console
$ cargo new hello-async
$ cd hello-async
$ cargo add trpl
```

The tool fetches two pages, extracts each `<title>`, and prints the title of
whichever page finishes that whole process first.

### Defining the page_title Function

<Listing number="17-1" file-name="src/main.rs" caption="Defining an async function to get the title element from an HTML page">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-01/src/main.rs:all}}
```

</Listing>

- `async fn page_title(url: &str)`.
- `trpl::get(url).await` waits for the start of the response (HTTP headers,
  cookies, and so on), which can arrive separately from the body.
- `response.text().await` waits for the **whole** body, which can take a while
  if it is large. Both steps are asynchronous.
- **Futures are lazy**: they do nothing until awaited, and Rust warns about an
  unused future. This is like iterators (see [“Processing a Series of Items
  with Iterators”][iterators-lazy]<!-- ignore -->), which do nothing until
  `next` is called, directly or through `for` or adapters like `map`. Laziness
  means async code runs only when actually needed.

> Note: This differs from `thread::spawn` (see [“Creating a New Thread with
> spawn”][thread-spawn]<!-- ignore -->), whose closure starts running
> immediately, and from many other languages’ async, such as JavaScript
> promises or C# tasks, which are eager. Laziness is part of how Rust keeps its
> performance guarantees, as with iterators.

- `Html::parse(&text)` turns the raw string into a richer HTML data structure.
  `select_first("title")` finds the first match for a CSS selector. It returns
  `Option<ElementRef>` because there may be no match.
- `Option::map` acts on the item only if it is present (more idiomatic here
  than `match`). `title.inner_html()` returns the content as a `String`, so the
  result is an `Option<String>`.

**`await` is postfix**: `expr.await`, not `await expr`. That makes method chains
much easier to write:

<Listing number="17-2" file-name="src/main.rs" caption="Chaining with the `await` keyword">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-02/src/main.rs:chaining}}
```

</Listing>

What the compiler does:

- An `async` **block** compiles to a **unique, anonymous type that implements
  `Future`**, like the coroutine frame of a C++20 coroutine or a closure’s
  anonymous type.
- An `async fn` compiles to a non-async function whose body is an async block.
  Its return type is that anonymous future type.

So `async fn page_title` is roughly:

```rust
# extern crate trpl; // required for mdbook test
use std::future::Future;
use trpl::Html;

fn page_title(url: &str) -> impl Future<Output = Option<String>> {
    async move {
        let text = trpl::get(url).await.text().await;
        Html::parse(&text)
            .select_first("title")
            .map(|title| title.inner_html())
    }
}
```

- `impl Trait` in return position (see [“Traits as
  Parameters”][impl-trait]<!-- ignore -->).
- The future’s associated type `Output` is `Option<String>`, the original
  `async fn` return type.
- The whole body is wrapped in an `async move` block, which is an expression
  and the function’s return value. It produces an `Option<String>`, matching
  `Output`, just like any other block’s value.
- It is `async move` because of how `url` is used. `async` versus `async move`
  is covered later.

<!-- Old headings. Do not remove or links may break. -->

<a id ="determining-a-single-pages-title"></a>

### Executing an Async Function with a Runtime

Getting the title of one page. This doesn’t compile yet:

<Listing number="17-3" file-name="src/main.rs" caption="Calling the `page_title` function from `main` with a user-supplied argument">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-03/src/main.rs:main}}
```

</Listing>

The arguments are read as in [“Accepting Command Line Arguments”][cli-args]<!--
ignore -->. The URL goes to `page_title`, the result is awaited, and a `match` on
the `Option<String>` handles pages with and without a `<title>`. But **`await`
is only allowed in async functions and blocks, and `main` can’t be `async`**:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-03
cargo build
copy just the compiler error
-->

```text
error[E0752]: `main` function is not allowed to be `async`
 --> src/main.rs:6:1
  |
6 | async fn main() {
  | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
```

Async code needs a _runtime_, a crate that manages the details of executing
async code. `main` can **initialize** a runtime but isn’t one itself (the reason
is explained below). Every program that runs async code sets up a runtime
somewhere to execute its futures.

**Rust bundles no runtime**, unlike most languages with async. Many runtimes
exist, each with trade-offs for its target: a high-throughput web server with
many cores and lots of RAM has very different needs from a single-core
microcontroller with little RAM and no heap allocation. Runtime crates often
also provide async versions of common functionality like file and network I/O.

`trpl::block_on(future)` sets up a Tokio runtime, **blocks the current thread**
until the future completes, and returns its output. Other runtimes have similar
`block_on` functions. You could pass `page_title`’s future straight to it, but
since most real code makes several async calls, the examples pass an `async`
block and await inside it:

<Listing number="17-4" caption="Awaiting an async block with `trpl::block_on`" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook test does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-04/src/main.rs:run}}
```

</Listing>

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-04
cargo build # skip all the build noise
cargo run -- "https://www.rust-lang.org"
# copy the output here
-->

```console
$ cargo run -- "https://www.rust-lang.org"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/async_await 'https://www.rust-lang.org'`
The title for https://www.rust-lang.org was
            Rust Programming Language
```

How it works: each _await point_ (every use of `await`) hands control back to
the runtime. Rust must therefore save the async block’s state so the runtime
can do other work and come back later to try advancing it. The result is an
invisible **state machine**, as if you had written an enum holding the state at
each await point:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-state-machine/src/lib.rs:enum}}
```

Writing the transitions by hand would be tedious and error-prone, especially as
code and states are added later. The compiler generates and manages the state
machine automatically. The usual borrowing and ownership rules still apply to
it, and the compiler checks them and gives useful errors (examples later).

A runtime executes the state machine. The part of a runtime that does this is
called the _executor_. This is why `main` can’t be async: something would have
to drive the future `main` returned, but `main` is where the program starts.
Instead, `main` calls `trpl::block_on` to set up a runtime and run the `async`
block’s future to completion.

> Note: Some runtimes provide macros that let you write `async fn main()`, such
> as `#[tokio::main]`. They rewrite it into a normal `fn main` that does what
> Listing 17-4 does by hand: call a function that runs a future to completion,
> like `trpl::block_on`.

<!-- Old headings. Do not remove or links may break. -->

<a id="racing-our-two-urls-against-each-other"></a>

### Racing Two URLs Against Each Other Concurrently

<Listing number="17-5" caption="Calling `page_title` for two URLs to see which returns first" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-05/src/main.rs:all}}
```

</Listing>

- `title_fut_1` and `title_fut_2` haven’t done anything yet, because futures are
  lazy and neither has been awaited.
- `trpl::select(f1, f2)` returns a value saying which future finished first.

> Note: `trpl::select` is built on the more general `select` function in the
> `futures` crate, which can do much more than `trpl::select` but is also more
> complex.

Either future can legitimately win, so a `Result` doesn’t fit.
`select` returns **`trpl::Either`**. Like `Result` it has two cases, but with no
notion of success or failure, just “one or the other”:

```rust
enum Either<A, B> {
    Left(A),
    Right(B),
}
```

`Left` holds the first argument’s output if it wins, and `Right` holds the
second’s if that one wins, matching the order of the arguments. `page_title`
now also returns the URL passed in, so the message can say which URL won even
if that page has no `<title>`. The `println!` shows the winning URL and its
title, if any.

Try it with a few URLs. Some sites are consistently faster than others; for
others the winner varies from run to run.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
[iterators-lazy]: ch13-02-iterators.html
[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[cli-args]: ch12-01-accepting-command-line-arguments.html

<!-- TODO: map source link version to version of Rust? -->

[crate-source]: https://github.com/rust-lang/book/tree/main/packages/trpl
[futures-crate]: https://crates.io/crates/futures
[tokio]: https://tokio.rs
