
<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

### Yielding Control to the Runtime

At each await point the runtime may pause the task and switch to another if the
awaited future isn’t ready (see [“Our First Async Program”][async-program]<!--
ignore -->). The converse also holds: **Rust pauses an async block and returns
control to the runtime _only_ at an await point. Code between await points is
synchronous.**

So a future that does a lot of work without an await point keeps all other
futures from making progress, which is called _starving_ them. Sometimes that
doesn’t matter. For expensive setup, long-running work, or a future that runs a
task indefinitely, you need to think about when and where to hand control back.
A `slow` function simulates long-running, blocking work:

<Listing number="17-14" caption="Using `thread::sleep` to simulate slow operations" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

It uses `std::thread::sleep`, not `trpl::sleep`, so it **blocks the thread**,
standing in for real operations that are long-running and blocking. Two futures
doing this kind of CPU-bound work:

<Listing number="17-15" caption="Calling the `slow` function to simulate slow operations" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

As in Listing 17-5, `select` finishes as soon as `a` is done, but the `slow`
calls **don’t interleave**. `a` does all its work until its `trpl::sleep` is
awaited, then `b` does all of its work until its own `sleep`, then `a`
completes. If the final `sleep` in `a` were removed, `a` would complete without
`b` running **at all**. Interleaving requires await points between the slow
calls, so something to await. First, with `trpl::sleep`:

<Listing number="17-16" caption="Using `trpl::sleep` to let operations switch off making progress" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

`a` still runs a little before `b` starts, because it calls `slow` before its
first `sleep`. After that, the futures alternate at each await point. Here that
is after every `slow` call, but the work can be split however makes sense.

Sleeping isn’t the goal, though; the futures should progress as fast as
possible and simply hand control back. **`trpl::yield_now()`** does exactly
that:

<Listing number="17-17" caption="Using `yield_now` to let operations switch off making progress" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

This states the intent more clearly and can be much faster. Timers have limited
granularity: this `sleep` always sleeps **at least 1 ms**, even when given a
`Duration` of one nanosecond, and a modern computer does a lot in a millisecond.

- So async can help even with compute-bound work, depending on what else the
  program does, as a way to structure how parts of the program relate. It costs
  the overhead of the async state machine.
- This is **cooperative multitasking**: each future decides when to hand over
  control at its await points, and is therefore responsible for not blocking
  too long. Some Rust-based embedded operating systems use **only** this kind
  of multitasking. Unlike OS threads, nothing preempts a busy future.
- In practice you don’t put an await point after every line. Yielding is
  relatively cheap but not free, and splitting up compute-bound work can make it
  much slower, so sometimes letting an operation block briefly is better for
  overall performance. **Measure** to find the real bottlenecks. But remember
  this dynamic if work you expected to run concurrently is running serially.

### Building Our Own Async Abstractions

Futures compose into new patterns. Here a `timeout` is built from existing
pieces, and the result is itself a building block for further abstractions. The
intended use:

<Listing number="17-18" caption="Using our imagined `timeout` to run a slow operation with a time limit" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

API design:

- It needs to be an async function itself so we can await it.
- Its first parameter should be a future to run. We can make it generic to allow
  it to work with any future.
- Its second parameter will be the maximum time to wait. If we use a `Duration`,
  that will make it easy to pass along to `trpl::sleep`.
- It should return a `Result`. If the future completes successfully, the
  `Result` will be `Ok` with the value produced by the future. If the timeout
  elapses first, the `Result` will be `Err` with the duration that the timeout
  waited for.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="Defining the signature of `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

Behavior: race the future against a timer, made with `trpl::sleep`, using
`trpl::select`:

<Listing number="17-20" caption="Defining `timeout` with `select` and `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

- **`trpl::select` isn’t fair.** It always polls its arguments in the order
  given; other `select` implementations pick the first one at random. So
  `future_to_try` goes first, giving it a chance to finish even when `max_time`
  is very short.
- `Left(output)` means the future finished first, so return `Ok(output)`.
  `Right(())` means the timer finished first, so ignore the `()` with `_` and
  return `Err(max_time)`.

```text
Failed after 2 seconds
```

Because futures compose, small building blocks make powerful tools: this
approach can combine timeouts with retries and use them for operations such as
network calls (Listing 17-5). Mostly you write `async`/`await` directly, plus
functions like `select` and macros like `join!` to control how the outermost
futures run.

Next: _streams_, multiple futures in sequence over time.

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program
