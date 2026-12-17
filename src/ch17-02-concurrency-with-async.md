<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

## Applying Concurrency with Async

This section revisits Chapter 16’s problems with async, focusing on how threads
and futures differ. The APIs are sometimes very similar and sometimes quite
different. Even when they _look_ alike they often behave differently, and they
nearly always perform differently.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

### Creating a New Task with `spawn_task`

The counting example from [“Creating a New Thread with
`spawn`”][thread-spawn]<!-- ignore -->, using `trpl::spawn_task` (which looks
like `thread::spawn`) and `trpl::sleep` (an async `thread::sleep`):

<Listing number="17-6" caption="Creating a new task to print one thing while the main task prints something else" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

`main` wraps everything in `trpl::block_on` so the top-level code can be async.

> Note: Every later example uses this same `trpl::block_on` wrapper in `main`,
> and it is often omitted from the listings, like `main` itself. Remember to
> include it in your code.

Two loops each call `trpl::sleep(Duration::from_millis(500)).await` between
messages. One runs inside a spawned task and the other in the top-level `for`
loop. It behaves like the thread version, including possibly different ordering
on your machine:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

The spawned task is **shut down when `main` ends**, so it stops as soon as the
main loop finishes. To run it to completion, wait on its handle. With threads
that was `join`; here **the task handle is itself a future**, so you `await` it.
Its `Output` is a `Result`, which is unwrapped:

<Listing number="17-7" caption="Using `await` with a join handle to run a task to completion" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

So far the difference is only syntax (`await` instead of `join`, and awaiting
`sleep`). The bigger difference is that **no OS thread was spawned**, and no
task is even needed. Async blocks compile to anonymous futures, so put each
loop in one and let the runtime run both to completion with `trpl::join`. It
is like `JoinHandle::join` (see [“Waiting for All Threads to
Finish”][join-handles]<!-- ignore -->) but for futures: given two futures, it
returns one future whose output is a tuple of both outputs, available once
**both** complete. Await the joined future, not `fut1` and `fut2`. The output,
a tuple of two `()`, is ignored:

<Listing number="17-8" caption="Using `trpl::join` to await two anonymous futures" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

**The order is the same every run**, unlike with threads or with
`spawn_task` in Listing 17-7. `trpl::join` is _fair_: it checks each future
equally often, alternating between them, and never lets one race ahead while
the other is ready.

- With threads, the OS decides which thread to check and for how long. With
  async, the runtime decides which task to check.
- A runtime may use OS threads internally, which makes fairness harder to
  guarantee, but still possible.
- Runtimes needn’t guarantee fairness for every operation, and often offer
  APIs that let you choose.

Exercises (predict the output before running):

- Remove the async block from around either or both of the loops.
- Await each async block immediately after defining it.
- Wrap only the first loop in an async block, and await the resulting future
  after the body of second loop.

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

### Sending Data Between Two Tasks Using Message Passing

Message passing again, with async types. The path differs slightly from
[“Transfer Data Between Threads with Message
Passing”][message-passing-threads]<!-- ignore --> to highlight the differences.
Start with a single async block, **not** a spawned task:

<Listing number="17-9" caption="Creating an async channel and assigning the two halves to `tx` and `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

`trpl::channel` is an async multiple-producer, single-consumer channel. It
differs from the thread version in two ways:

- The receiver `rx` is **mutable**.
- **`recv` returns a future** to await, instead of the value directly. The
  sync `std::mpsc::Receiver::recv` blocks. The async one instead hands control
  back to the runtime until a message arrives or the send side closes.

`send` is **not** awaited, because it doesn’t block: the channel is
**unbounded**. No thread or task needs to be spawned, only `rx.recv()` awaited.

> Note: Everything inside the `block_on` async block can avoid blocking, but
> code _outside_ it blocks until `block_on` returns. That is the purpose of
> `block_on`: it lets you _choose_ where to block on a set of async code, and so
> where to cross between sync and async code.

The message arrives right away, and there is **no concurrency yet**. Everything
runs in sequence, as it would without futures. Now send several messages with
sleeps in between:

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="Sending and receiving multiple messages over the async channel and sleeping with an `await` between each message" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

You could call `rx.recv().await` four times here, but real code usually waits
for an **unknown** number of messages. A synchronous channel could be read with
`for` (Listing 16-10), but **there is no async `for` loop yet**, so this uses
`while let`. It is the loop form of `if let` (see [“Concise Control Flow with
`if let` and `let...else`”][if-let]<!-- ignore -->) and runs as long as the
pattern matches:

- `rx.recv().await` resolves to `Some(message)` each time a message arrives.
- When the channel closes, whether or not any messages arrived, it resolves to
  `None`, meaning there are no more values and polling (awaiting) should stop.
- Each time round, the loop hits the await point again, and the runtime pauses
  it until the next message.

Two problems remain. The messages arrive **all at once after 2 seconds**
(2,000 milliseconds) instead of every 500 ms, and the program **never exits**;
stop it with <kbd>ctrl</kbd>-<kbd>C</kbd>.

#### Code Within One Async Block Executes Linearly

**Within one async block, awaits run in the order they appear in the code.**
With only one block there is still no concurrency: all the `tx.send` calls and
`sleep` awaits run first, and only then does the `while let` reach any `recv`
await. Putting the sending and receiving in **separate async blocks** and
joining them, as in Listing 17-8, lets the runtime run each separately. Await
the `join` result, not each future in turn, since that would make it sequential
again:

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="Separating `send` and `recv` into their own `async` blocks and awaiting the futures for those blocks" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

Messages now print every 500 ms.

#### Moving Ownership Into an Async Block

The program still never exits, because of how `while let` interacts with
`trpl::join`:

- The future returned from `trpl::join` completes only once _both_ futures
  passed to it have completed.
- The `tx_fut` future completes once it finishes sleeping after sending the last
  message in `vals`.
- The `rx_fut` future won’t complete until the `while let` loop ends.
- The `while let` loop won’t end until awaiting `rx.recv` produces `None`.
- Awaiting `rx.recv` will return `None` only once the other end of the channel
  is closed.
- The channel will close only if we call `rx.close` or when the sender side,
  `tx`, is dropped.
- We don’t call `rx.close` anywhere, and `tx` won’t be dropped until the
  outermost async block passed to `trpl::block_on` ends.
- The block can’t end because it is blocked on `trpl::join` completing, which
  takes us back to the top of this list.

The sending block only **borrows** `tx`, since sending doesn’t need ownership.
If `tx` were **moved** into the block, it would be dropped when the block ends.
`move` works on async blocks just as on closures (see [“Capturing References or
Moving Ownership”][capture-or-move]<!-- ignore --> and [“Using `move` Closures
with Threads”][move-threads]<!-- ignore -->):

<Listing number="17-12" caption="A revision of the code from Listing 17-11 that correctly shuts down when complete" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

With `async move`, the program shuts down cleanly after the last message is
sent and received.

#### Joining a Number of Futures with the `join!` Macro

The async channel is also multiple-producer, so clone `tx` to send from several
futures:

<Listing number="17-13" caption="Using multiple producers with async blocks" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

- `tx1 = tx.clone()` is created outside the first block and moved into it. The
  original `tx` moves into a **new** block that sends on a slightly slower
  delay. That block happens to come after the receiving block but could come
  before it: **what matters is the order in which futures are awaited, not
  created**.
- **Both** sending blocks must be `async move`, so that `tx` and `tx1` are both
  dropped when they finish. Otherwise the program loops forever as before.
- `trpl::join!` (a macro) awaits any number of futures, **known at compile
  time**. Awaiting a collection of unknown size comes later.

All messages from both senders arrive, at intervals that reflect their different
delays:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

Next: how and why to tell the runtime it may switch to another task.

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
