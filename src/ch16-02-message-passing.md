<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

## Transfer Data Between Threads with Message Passing

Message passing is an increasingly popular approach to safe concurrency:
threads or actors communicate by sending each other messages containing data.
The slogan from [the Go language documentation](https://golang.org/doc/effective_go.html#concurrency):
“Do not communicate by sharing memory; instead, share memory by communicating.”

The standard library provides **channels**. A _channel_ is a general concept for
sending data from one thread to another, like a stream of water: a rubber duck
dropped in upstream travels to the end of the waterway. Channels are similar to
Kotlin coroutine `Channel`s or a thread-safe queue in C++.

- A channel has a **transmitter** half (upstream, where the duck goes in) and a
  **receiver** half (downstream, where it ends up). One part of the code calls
  methods on the transmitter with the data to send; another checks the receiver
  for arriving messages.
- The channel is _closed_ when **either** half is dropped.

The example works up to one thread generating values and another receiving and
printing them. Channels suit any threads that need to communicate, such as a
chat system, or many threads computing parts of a result and sending them to
one thread that aggregates them. Creating a channel without using it doesn’t
compile, because Rust can’t infer the message type:

<Listing number="16-6" file-name="src/main.rs" caption="Creating a channel and assigning the two halves to `tx` and `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

- `mpsc` stands for _multiple producer, single consumer_. A channel can have
  many **sending** ends but only one **receiving** end, like several streams
  flowing into one big river. This starts with a single producer, and more are
  added later.
- `mpsc::channel()` returns a tuple `(transmitter, receiver)`. `tx` and `rx` are
  the traditional abbreviations for _transmitter_ and _receiver_ in many fields.
  `let (tx, rx) = ...` destructures the tuple; patterns are covered in
  Chapter 19.

Move the transmitter into a spawned thread and send one string:

<Listing number="16-7" file-name="src/main.rs" caption='Moving `tx` to a spawned thread and sending `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

- `move` gives the spawned thread ownership of `tx`, which it needs in order to
  send through the channel.
- `send(val)` returns a `Result<T, E>`: an error if the receiver has already
  been dropped and there is nowhere to send. `unwrap` panics in that case; a
  real application should handle it properly (Chapter 9).

Receive in the main thread:

<Listing number="16-8" file-name="src/main.rs" caption='Receiving the value `"hi"` in the main thread and printing it'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

- **`recv`** (short for _receive_) **blocks** the thread until a value arrives
  and returns it in a `Result<T, E>`. Once the transmitter closes it returns
  `Err`, meaning no more values will come.
- **`try_recv`** doesn’t block. It returns immediately: `Ok(msg)` if a message
  is available, `Err` if not. Use it when the thread has other work to do, in a
  loop that checks every so often, handles a message if there is one, and
  otherwise does other work for a while.
- `recv` is used here because the main thread has nothing else to do but wait.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

<!-- Old headings. Do not remove or links may break. -->

<a id="channels-and-ownership-transference"></a>

### Transferring Ownership Through Channels

Ownership is what makes message sending safe, and preventing concurrency errors
is the payoff for thinking about ownership throughout Rust code. An experiment:
use `val` in the spawned thread **after** sending it:

<Listing number="16-9" file-name="src/main.rs" caption="Attempting to use `val` after we’ve sent it down the channel">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

Once the value has gone to another thread, that thread could modify or drop it
before we use it again, and the results would be inconsistent or refer to data
that no longer exists. Rust rejects this:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

`send` takes ownership of its argument, and the receiver takes ownership when
the value arrives. Using a value after sending it is therefore a compile-time
error, not a race.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

### Sending Multiple Values

To show that two threads really are talking, send several messages with a pause
between them:

<Listing number="16-10" file-name="src/main.rs" caption="Sending multiple messages and pausing between each one">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

- The spawned thread iterates over a vector of strings, sending each one and
  then sleeping for `Duration::from_secs(1)`.
- The main thread treats **`rx` as an iterator** instead of calling `recv`
  explicitly. It prints each value received, and **iteration ends when the
  channel closes**, which happens when all transmitters are dropped.

The output appears with a one-second pause between lines:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

The main loop has no sleep of its own, so the pauses show it waiting on the
spawned thread.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

### Creating Multiple Producers

For multiple producers, **clone the transmitter**:

<Listing number="16-11" file-name="src/main.rs" caption="Sending multiple messages from multiple producers">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

`tx.clone()` goes to the first spawned thread and the original `tx` to the
second, so two threads send different messages to the one receiver:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

The order may differ on your system. That nondeterminism is what makes
concurrency interesting and difficult. Varying the `thread::sleep` values in the
different threads makes each run even more nondeterministic.

Next: shared-state concurrency.
