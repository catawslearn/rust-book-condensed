## Putting It All Together: Futures, Tasks, and Threads

Threads ([Chapter 16][ch16]<!-- ignore -->) or async? It depends, and often the
answer is threads **and** async.

**Threads**: OSes have offered thread-based concurrency for decades, and many
languages support it. The costs: each thread uses a fair bit of memory on many
OSes, and threads exist only where the OS and hardware support them. Some
embedded systems have no OS at all, and therefore no threads.

**Async** offers different, complementary trade-offs. Concurrent operations
don’t need their own threads; they run on **tasks**, as with
`trpl::spawn_task`. A task is like a thread but is managed by library code, the
runtime, instead of the OS.

- **Threads** are the boundary for sets of synchronous operations. Concurrency
  happens _between_ threads.
- **Tasks** are the boundary for sets of _asynchronous_ operations. Concurrency
  happens both _between_ and _within_ tasks, since a task can switch between
  futures in its body.
- **Futures** are Rust’s most granular unit of concurrency, and each may
  represent a tree of other futures.
- The runtime’s executor manages tasks, and tasks manage futures. Tasks are
  like lightweight, runtime-managed threads, with extra capabilities that come
  from being managed by a runtime rather than the OS (like Kotlin coroutines on
  a dispatcher).

Neither is always better. Threads are in some ways the simpler programming
model, which can be a strength or a weakness. They are fairly “fire and
forget”: they have no native equivalent of a future and run to completion,
interrupted only by the OS.

They also combine well, because tasks can, in some runtimes, move between
threads. The runtime used here, including `spawn_blocking` and `spawn_task`, is
**multithreaded by default**. Many runtimes use **work stealing**, transparently
moving tasks between threads based on how busy each thread is, to improve
overall performance. That approach requires threads **and** tasks, and
therefore futures.

Rules of thumb:

- If the work is _very parallelizable_ (that is, CPU-bound), such as processing
  a bunch of data where each part can be processed separately, threads are a
  better choice.
- If the work is _very concurrent_ (that is, I/O-bound), such as handling
  messages from a bunch of different sources that may come in at different
  intervals or different rates, async is a better choice.

When you need both parallelism and concurrency, use both, each for what it does
best. A common real-world mix:

<Listing number="17-25" caption="Sending messages with blocking code in a thread and awaiting the messages in an async block" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-25/src/main.rs:all}}
```

</Listing>

An async channel is created, and a thread takes ownership of the sender with
`move`. It sends 1 through 10 with blocking `thread::sleep`s of a second in
between. An async block in `trpl::block_on` awaits the messages, as in the
earlier message-passing examples. Back to the opening example: video encoding
runs on a dedicated thread because it is compute-bound, and an async channel
notifies the UI when it’s done. Real-world code is full of combinations like
this.

## Summary

The [Chapter 21][ch21]<!-- ignore --> project applies these ideas in a more
realistic setting and compares threads with tasks and futures more directly.
Whichever approach you choose, Rust gives you the tools to write safe, fast,
concurrent code, from high-throughput web servers to embedded operating
systems. Next: idiomatic ways to model problems and structure larger programs,
and how Rust’s idioms relate to object-oriented programming.

[ch16]: ch16-00-concurrency.html
[combining-futures]: ch17-03-more-futures.html#building-our-own-async-abstractions
[streams]: ch17-04-streams.html#composing-streams
[ch21]: ch21-00-final-project-a-web-server.html
