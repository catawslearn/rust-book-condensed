## Graceful Shutdown and Cleanup

Listing 21-20 serves requests concurrently through the pool as intended. The
warnings about the unused `workers`, `id`, and `thread` fields are a reminder
that nothing is cleaned up. Stopping the main thread with
<kbd>ctrl</kbd>-<kbd>C</kbd>, the less elegant method, stops all other threads
immediately too, even mid-request.

The plan:

- Implement `Drop` on the pool to `join` every thread, so in-progress requests
  can finish before closing.
- Add a way to tell the threads to stop accepting new requests and shut down.
- To test it, make the server accept only two requests and then shut its pool
  down gracefully.

None of this touches the code that executes the closures, so it would all be the
same for a thread pool used by an async runtime.

### Implementing the `Drop` Trait on `ThreadPool`

When the pool is dropped, its threads should all join so they finish their work.
A first attempt, which doesn’t quite work yet:

<Listing number="21-22" file-name="src/lib.rs" caption="Joining each thread when the thread pool goes out of scope">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

The loop goes over `&mut self.workers`, since `self` is a mutable reference and
each `worker` needs to be mutated. It prints that this `Worker` is shutting down
and calls `join` on its thread. If `join` fails, `unwrap` panics, an ungraceful
shutdown.

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

**`join` takes ownership** of its argument, but only a mutable borrow of each
`worker` is available. The thread has to be **moved out** of the `Worker` that
owns it so `join` can consume it.

- **Option 1**, the approach from Listing 18-15: store an
  `Option<thread::JoinHandle<()>>` and use `take` to move the value out of
  `Some`, leaving `None`. A running `Worker` has `Some` in `thread`, and cleanup
  replaces it with `None`, so the `Worker` has no thread to run. But this is only
  needed when dropping the `Worker`, and in exchange every access to
  `worker.thread` must deal with the `Option`. Idiomatic Rust uses `Option` a
  lot, but **when you wrap something you know is always present in an `Option`
  as a workaround like this, look for an alternative** that makes the code
  cleaner and less error-prone.
- **Better: `Vec::drain`.** It takes a range of items to remove from the vector
  and returns an iterator over them **by value**. The `..` range removes _every_
  value from the vector.

The updated `drop`:

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

This fixes the error with no other changes. Caveat: **`drop` can run during a
panic**, so this `unwrap` could cause a **double panic**, which crashes the
program immediately and ends any cleanup in progress. That is acceptable in an
example, not recommended in production. (It is like throwing from a C++
destructor during stack unwinding.)

### Signaling to the Threads to Stop Listening for Jobs

It now compiles without warnings, but doesn’t work as intended. The problem is
in the `Worker` threads’ closures: `join` is called, but the threads `loop`
forever looking for jobs and never stop. Dropping the `ThreadPool` would **block
the main thread forever** waiting for the first thread to finish.

The fix has two parts: a change to `ThreadPool::drop` and a change to the
`Worker` loop. First, `drop` explicitly drops the `sender` **before** waiting
for the threads. Unlike the thread, here an `Option` _is_ needed, so that
`Option::take` can move `sender` out of `ThreadPool`:

<Listing number="21-23" file-name="src/lib.rs" caption="Explicitly dropping `sender` before joining the `Worker` threads">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

**Dropping `sender` closes the channel**, signaling that no more messages will be
sent. After that, every `recv` call in the `Worker`s’ infinite loops returns an
**error**. So the loop exits gracefully on error, and the threads finish when
`drop` calls `join` on them:

<Listing number="21-24" file-name="src/lib.rs" caption="Explicitly breaking out of the loop when `recv` returns an error">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

To see it work, `main` accepts only two requests before shutting down
gracefully. A real server wouldn’t do this; it just demonstrates that graceful
shutdown and cleanup work:

<Listing number="21-25" file-name="src/main.rs" caption="Shutting down the server after serving two requests by exiting the loop">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

`Iterator::take(2)` limits iteration to at most the first two items. The
`ThreadPool` goes out of scope at the end of `main`, and its `drop` runs. Run
`cargo run` and make three requests. The third should fail, and the terminal
shows something like:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Your `Worker` IDs and message order may differ. What happened:

- `Worker`s 0 and 3 got the first two requests. After the second connection the
  server stopped accepting connections, and `ThreadPool::drop` began **before
  `Worker 3` had even started its job**.
- Dropping `sender` disconnects every `Worker` and tells it to shut down. Each
  prints a message when it disconnects, and then the pool `join`s each thread to
  wait for it to finish.
- In this run, the `ThreadPool` dropped `sender` and tried to join `Worker 0`
  before any `Worker` had received an error. `Worker 0` hadn’t yet gotten an
  error from `recv`, so the main thread blocked waiting for it. Meanwhile
  `Worker 3` received a job, and then all threads received errors. When
  `Worker 0` finished, the main thread waited for the rest, which had all exited
  their loops and stopped by then.

The project is complete: a basic web server that uses a thread pool to respond
concurrently and shuts down gracefully, cleaning up every thread in the pool.
The full code for reference:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

Ideas for further work:

- Add more documentation to `ThreadPool` and its public methods.
- Add tests of the library’s functionality.
- Change calls to `unwrap` to more robust error handling.
- Use `ThreadPool` to perform some task other than serving web requests.
- Find a thread pool crate on [crates.io](https://crates.io/) and implement a
  similar web server using the crate instead. Then, compare its API and
  robustness to the thread pool we implemented.

## Summary

That is the end of the book. You can now write your own Rust projects and help
with other people’s. There is a welcoming community of Rustaceans happy to help
with any challenges you run into.
