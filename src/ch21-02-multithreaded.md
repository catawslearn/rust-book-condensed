<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## From a Single-Threaded to a Multithreaded Server

The server handles requests one at a time: a second connection waits until the
first is finished. As requests increase, this serial execution gets worse, and
one slow request makes every later request wait, even quick ones. Here is the
problem in action.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### Simulating a Slow Request

A request to _/sleep_ sleeps for five seconds before responding:

<Listing number="21-10" file-name="src/main.rs" caption="Simulating a slow request by sleeping for five seconds">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

- With three cases, `if` becomes `match`. You must match on a **slice** of
  `request_line` (`&request_line[..]`) to compare against string literals,
  because **`match` doesn’t do automatic referencing and dereferencing** the way
  the equality method does.
- Arm 1 is the `if` block from Listing 21-9. Arm 2 matches _/sleep_ and sleeps
  five seconds before rendering the success page. Arm 3 is the `else` block from
  Listing 21-9.
- This shows how primitive the server is; real libraries recognize multiple
  kinds of request far less verbosely.

`cargo run`, then open two browser windows, one at _http://127.0.0.1:7878_ and
one at _http://127.0.0.1:7878/sleep_. Loading _/_ a few times is quick. But
load _/sleep_ and then _/_, and _/_ waits until `sleep` has slept its full five
seconds. There are several ways to keep requests from backing up behind a slow
one, including async as in Chapter 17. This project uses a thread pool.

### Improving Throughput with a Thread Pool

A **thread pool** is a group of spawned threads waiting to handle tasks. Each
new task is assigned to one of the pool’s threads, which processes it while the
others stay available for tasks that arrive meanwhile. When a thread finishes,
it returns to the idle pool, ready for a new task. Processing connections
concurrently raises the server’s throughput.

- **Keep the thread count small and fixed**, to protect against DoS attacks.
  With one new thread per request, someone making 10 million requests could
  exhaust the server’s resources and grind request processing to a halt.
- Incoming requests go to the pool, which keeps a **queue**. Each thread pops a
  request, handles it, and asks the queue for another. Up to _`N`_ requests
  (_`N`_ being the number of threads) are processed concurrently. If every
  thread is busy with a long-running request, new requests still back up in the
  queue, but more long-running requests can be handled before that happens.
- This is just one way to improve throughput. Others to explore are the
  **fork/join** model, the **single-threaded async I/O** model, and the
  **multithreaded async I/O** model. In a low-level language like Rust, all of
  them are possible.

**Design approach**: write the client interface first. Write the API the way
you want to call it, then implement the functionality within that structure,
rather than implementing first and designing the public API afterward. Like the
test-driven development in Chapter 12, this uses **compiler-driven
development**: write the calling code, and let the compiler errors say what to
change next. First, though, the approach **not** taken, as a starting point.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Spawning a Thread for Each Request

A thread per connection isn’t the final plan, because the number of threads is
unbounded, but it gets a working multithreaded server first and makes the
contrast with the pool clearer:

<Listing number="21-11" file-name="src/main.rs" caption="Spawning a new thread for each stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

`thread::spawn` creates a thread and runs the closure in it (Chapter 16). Load
_/sleep_, then _/_ in two more tabs: the _/_ requests don’t wait for _/sleep_.
But creating threads without limit will eventually overwhelm the system. This is
also exactly where async and await shine (Chapter 17); keep that in mind while
building the pool, and consider what would be the same or different with async.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Creating a Finite Number of Threads

The pool should feel familiar, so that switching from threads to it needs few
changes in calling code. The hypothetical interface, used instead of
`thread::spawn`:

<Listing number="21-12" file-name="src/main.rs" caption="Our ideal `ThreadPool` interface">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

`ThreadPool::new(4)` creates a pool with a configurable number of threads, here
four. `pool.execute` has an interface like `thread::spawn`: it takes a closure
for the pool to run for each stream. It must hand the closure to a thread in the
pool. It doesn’t compile yet, and the compiler will guide the fixes.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Building `ThreadPool` Using Compiler-Driven Development

With Listing 21-12 in _src/main.rs_, `cargo check` reports:

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

A `ThreadPool` type or module is needed. The pool doesn’t depend on what kind of
work the server does, so put it in a **library crate**. Then it can be used for
any thread-pool work, not just serving web requests. The simplest
_src/lib.rs_ for now:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>


Bring `ThreadPool` into scope from the library crate at the top of
_src/main.rs_:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

The next error:

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

An associated function `new` is needed, with one parameter that accepts `4`,
returning a `ThreadPool`. The simplest version:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

`size` is a **`usize`** because a negative number of threads makes no sense, and
it will be the number of elements in a collection of threads, which is what
`usize` is for (see [“Integer Types”][integer-types]<!-- ignore -->). Check
again:

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Now `execute` is missing. As decided in [“Creating a Finite Number of
Threads”](#creating-a-finite-number-of-threads)<!-- ignore -->, it should look
like `thread::spawn`: take the closure and give it to an idle thread in the pool
to run. Closure parameters can use `Fn`, `FnMut`, or `FnOnce` (see [“Moving
Captured Values Out of Closures”][moving-out-of-closures]<!-- ignore -->). Since
the closure will eventually go to `thread::spawn`, look at its bounds:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

- `T` concerns the return value and doesn’t matter here. `F` does.
- **`FnOnce`**: the argument to `execute` will be passed on to `spawn`, and the
  thread running a request executes that request’s closure exactly once, which
  matches the `Once`.
- **`Send`** is needed to transfer the closure from one thread to another.
- **`'static`** is needed because there is no telling how long the thread will
  take to execute it.

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

`FnOnce()` keeps the `()`: it is a closure taking no parameters and returning
`()`. As with functions, the return type can be omitted, but the parentheses are
required even with no parameters. The body does nothing for now; the only goal
is to compile:

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

It compiles! But `cargo run` and a browser request give the same errors as at
the start of the chapter, because the library doesn’t call the closure yet.

> Note: People sometimes say of languages with strict compilers, such as
> Haskell and Rust, “If the code compiles, it works.” That isn’t universally
> true: this project compiles but does absolutely nothing. In a real, complete
> project, now would be the time to start writing unit tests checking that the
> code compiles _and_ behaves as intended.

Consider: what would be different here if the pool executed a future instead of
a closure?

#### Validating the Number of Threads in `new`

Now implement the bodies, starting with `new`. `usize` rules out negative sizes,
but zero threads also makes no sense, and zero is a valid `usize`. So
`assert!` that `size` is greater than zero, panicking otherwise:

<Listing number="21-13" file-name="src/lib.rs" caption="Implementing `ThreadPool::new` to panic if `size` is zero">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

- The doc comments follow good practice (Chapter 14) with a **`# Panics`**
  section describing when the function panics. Try `cargo doc --open` and click
  `ThreadPool` to see the generated docs for `new`.
- Instead of `assert!`, `new` could become `build` and return a `Result`, like
  `Config::build` in Listing 12-9. Here, creating a pool with no threads is
  treated as an **unrecoverable** error. As an exercise, write `build` with this
  signature and compare it with `new`:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Creating Space to Store the Threads

With a valid size, create the threads and store them in `ThreadPool` before
returning it. How do you “store” a thread? Look at `spawn` again:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

`spawn` returns a **`JoinHandle<T>`**, where `T` is the closure’s return type.
The pool’s closures handle a connection and return nothing, so `T` is `()`.
`ThreadPool` holds a vector of `thread::JoinHandle<()>`, initialized with
capacity `size`, with a `for` loop that will create the threads, and the pool is
returned holding them. This compiles but doesn’t create any threads yet:

<Listing number="21-14" file-name="src/lib.rs" caption="Creating a vector for `ThreadPool` to hold the threads">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

`std::thread` comes into scope because `thread::JoinHandle` is the vector’s item
type. **`Vec::with_capacity(size)`** does the same job as `Vec::new` but
**pre-allocates** space (like `reserve` in C++). Since exactly `size` elements
will be stored, that is slightly more efficient than `Vec::new`, which resizes
as elements are inserted. `cargo check` succeeds.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### Sending Code from the `ThreadPool` to a Thread

The `for` loop in Listing 21-14 has a comment where threads should be created.
`thread::spawn` expects code to run **as soon as** the thread is created, but
the pool’s threads must be created first and then **wait** for code sent later.
The standard library’s threads have no way to do that, so it must be built by
hand.

A new data structure between `ThreadPool` and the threads manages this. It is
called **`Worker`**, a common term in pooling implementations: it picks up code
that needs to run and runs it in its thread, like kitchen staff in a restaurant
waiting for orders from customers and then taking and filling them.

- The pool stores `Worker` instances instead of `JoinHandle<()>`s. Each `Worker`
  stores one `JoinHandle<()>`.
- A `Worker` method will take a closure and send it to the already running
  thread for execution.
- Each `Worker` gets an `id` to tell instances apart when logging or debugging.

The steps for creating a `ThreadPool` (sending the closure to the thread comes
after):

1. Define a `Worker` struct that holds an `id` and a `JoinHandle<()>`.
2. Change `ThreadPool` to hold a vector of `Worker` instances.
3. Define a `Worker::new` function that takes an `id` number and returns a
   `Worker` instance that holds the `id` and a thread spawned with an empty
   closure.
4. In `ThreadPool::new`, use the `for` loop counter to generate an `id`, create
   a new `Worker` with that `id`, and store the `Worker` in the vector.

For a challenge, try it yourself before reading the listing. One way to do it:

<Listing number="21-15" file-name="src/lib.rs" caption="Modifying `ThreadPool` to hold `Worker` instances instead of holding threads directly">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

- The field `threads` is renamed `workers`, since it holds `Worker`s now. The
  `for` counter is passed to `Worker::new`, and each new `Worker` is stored in
  `workers`.
- External code, such as the server in _src/main.rs_, doesn’t need to know that
  `ThreadPool` uses `Worker` internally, so **`Worker` and its `new` are
  private**.
- `Worker::new` stores the `id` and a `JoinHandle<()>` from spawning a thread
  with an empty closure.

> Note: If the OS can’t create a thread because of insufficient system
> resources, `thread::spawn` **panics**, taking down the whole server even if
> some threads were created. That is fine for simplicity, but a production
> thread pool would probably use [`std::thread::Builder`][builder]<!-- ignore -->
> and its [`spawn`][builder-spawn]<!-- ignore --> method, which returns a
> `Result` instead.

This compiles and stores as many `Worker`s as were passed to `ThreadPool::new`,
but the closure received by `execute` is _still_ not processed.

#### Sending Requests to Threads via Channels

The closures given to `thread::spawn` do absolutely nothing. `execute` receives
the closure to run, but each `Worker`’s `thread::spawn` gets its closure when the
`Worker` is created, during `ThreadPool` creation. The `Worker`s need to fetch
code from a **queue held by the `ThreadPool`** and send it to their thread to
run.

A **channel** (Chapter 16), a simple way for two threads to communicate, makes a
good job queue: `execute` sends a job from the `ThreadPool` to the `Worker`s,
which pass it to their threads. Plan:

1. The `ThreadPool` will create a channel and hold on to the sender.
2. Each `Worker` will hold on to the receiver.
3. We’ll create a new `Job` struct that will hold the closures we want to send
   down the channel.
4. The `execute` method will send the job it wants to execute through the
   sender.
5. In its thread, the `Worker` will loop over its receiver and execute the
   closures of any jobs it receives.

First, create the channel in `ThreadPool::new` and keep the sender in the pool.
`Job` is empty for now but is the type of item sent down the channel:

<Listing number="21-16" file-name="src/lib.rs" caption="Modifying `ThreadPool` to store the sender of a channel that transmits `Job` instances">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

That compiles. Next, pass the receiver to each `Worker::new` and use it inside
the thread’s closure. This doesn’t quite compile:

<Listing number="21-17" file-name="src/lib.rs" caption="Passing the receiver to each `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

- The code tries to pass `receiver` to several `Worker`s, but Rust’s channel is
  **multiple _producer_, single _consumer_**, so the consuming end can’t just be
  cloned.
- Nor should each message go to several consumers. The goal is **one list of
  messages, with each message processed once** by one of several `Worker`s.
- Taking a job off the queue **mutates** `receiver`, so the threads need a safe
  way to share and modify it; otherwise there could be race conditions
  (Chapter 16).

Sharing ownership across threads while allowing mutation calls for
**`Arc<Mutex<T>>`**: `Arc` lets several `Worker`s own the receiver, and `Mutex`
ensures only one `Worker` takes a job from it at a time:

<Listing number="21-18" file-name="src/lib.rs" caption="Sharing the receiver among the `Worker` instances using `Arc` and `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

`ThreadPool::new` wraps the receiver in `Arc<Mutex<…>>` and, for each new
`Worker`, clones the `Arc` to bump the reference count, so the `Worker`s share
ownership of the receiver. It compiles.

#### Implementing the `execute` Method

Finally, implement `execute`. `Job` changes from a struct to a **type alias for
a trait object** holding the kind of closure `execute` receives (type aliases
shorten long types; see [“Type Synonyms and Type
Aliases”][type-aliases]<!-- ignore -->):

<Listing number="21-19" file-name="src/lib.rs" caption="Creating a `Job` type alias for a `Box` that holds each closure and then sending the job down the channel">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

`execute` builds a `Job` from the closure and sends it down the sending end of
the channel. `send` is `unwrap`ped in case it fails, which could happen if, for
example, all the threads stopped executing so the receiving end no longer
accepts new messages. Right now the threads can’t be stopped; they run as long
as the pool exists. So the failure can’t happen, but the compiler doesn’t know
that, hence `unwrap`.

The `Worker`’s closure, though, still only **references** the receiving end. It
needs to loop forever, asking the receiving end for a job and running each one
it gets:

<Listing number="21-20" file-name="src/lib.rs" caption="Receiving and executing the jobs in the `Worker` instance’s thread">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

- `receiver.lock()` acquires the mutex, and `unwrap` panics on error. Locking
  fails if the mutex is **poisoned**, which happens when another thread panicked
  while holding the lock instead of releasing it. Panicking in this thread too is
  the right response. Feel free to use `expect` with a meaningful message.
- With the lock held, `recv()` receives a `Job`. The final `unwrap` covers errors
  here too, which can occur if the thread holding the sender has shut down, just
  as `send` returns `Err` if the receiver shuts down.
- **`recv` blocks**, so with no job available the thread waits until one
  arrives. The `Mutex<T>` ensures only one `Worker` thread at a time is trying to
  request a job.

The pool works. `cargo run` and make some requests:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

The pool now handles connections concurrently, with **never more than four
threads**, so a flood of requests won’t overload the system. While one thread
serves _/sleep_, another can serve other requests.

> Note: If you open _/sleep_ in several browser windows at once, they may load
> one at a time, five seconds apart. Some browsers execute multiple instances of
> the same request sequentially for caching reasons. That isn’t caused by the
> server.

Consider how Listings 21-18, 21-19, and 21-20 would differ if the work were
futures instead of closures. Which types would change? Would the method
signatures change, and how? What would stay the same?

Why not write the `Worker` loop with `while let` (Chapters 17 and 19)?

<Listing number="21-21" file-name="src/lib.rs" caption="An alternative implementation of `Worker::new` using `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

It compiles and runs, but a slow request still makes other requests wait. The
reason is subtle:

- `Mutex` has **no public `unlock` method**. Ownership of the lock depends on the
  lifetime of the `MutexGuard<T>` inside the `LockResult<MutexGuard<T>>` that
  `lock` returns (RAII, like `std::lock_guard`). That lets the borrow checker
  enforce at compile time that a `Mutex`-guarded resource can’t be accessed
  without holding the lock. It also means the lock can be held **longer than
  intended** if you aren’t careful about the `MutexGuard<T>`’s lifetime.
- `let job = receiver.lock().unwrap().recv().unwrap();` (Listing 21-20) works
  because with **`let`, temporaries on the right-hand side are dropped as soon
  as the `let` statement ends**, which releases the lock before `job()` runs.
- **`while let` (and `if let` and `match`) keep temporaries alive until the end
  of the associated block.** In Listing 21-21 the guard lives through the call to
  `job()`, so the lock is held the whole time and no other `Worker` can receive
  a job.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
