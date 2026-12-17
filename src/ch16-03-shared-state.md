## Shared-State Concurrency

The alternative to message passing is for several threads to access the same
data, which is “communicating by sharing memory”, the thing the Go slogan warns
against. Why the warning? Channels resemble **single ownership**: once a value
is sent, you no longer use it. Shared memory resembles **multiple ownership**:
many threads access the same location at once. As Chapter 15 showed, multiple
owners need managing, and that adds complexity. Rust’s types and ownership rules
help a great deal in getting it right. Mutexes are one of the more common
shared-memory primitives.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-mutexes-to-allow-access-to-data-from-one-thread-at-a-time"></a>

### Controlling Access with Mutexes

A _mutex_ (_mutual exclusion_) lets only one thread access some data at a time.
A thread must first ask to acquire the mutex’s _lock_, the part of the mutex
that tracks who currently has exclusive access. The mutex is said to _guard_
its data through this locking. Mutexes are known for being hard to use because
you must remember two rules:

1. You must attempt to acquire the lock before using the data.
2. When you’re done with the data that the mutex guards, you must unlock the
   data so that other threads can acquire the lock.

Think of a conference panel with one microphone. A panelist must ask for it
before speaking, can talk as long as they like, and then hands it to the next
person who asks. If someone forgets to hand it over, nobody else can speak.

Getting this right is hard, which is why many people prefer channels. In Rust,
**the type system and ownership make it impossible to get locking and unlocking
wrong.** Unlike C++ `std::mutex`, `Mutex<T>` **contains** the data it guards,
so the data can’t be reached without locking.

#### The API of `Mutex<T>`

Single-threaded first, for simplicity:

<Listing number="16-12" file-name="src/main.rs" caption="Exploring the API of `Mutex<T>` in a single-threaded context for simplicity">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

</Listing>

- `Mutex::new(5)` creates it. `m.lock()` acquires the lock, **blocking** the
  current thread until it is this thread’s turn.
- `lock` fails if another thread **panicked while holding the lock**
  (_poisoning_). Then nobody could ever get the lock, so `unwrap` makes this
  thread panic too in that case.
- The result, `num`, acts as a mutable reference to the data. `m` is a
  `Mutex<i32>`, not an `i32`, so you **must** call `lock` to reach the `i32`.
  The type system won’t let you forget.
- `lock` returns a `MutexGuard` (wrapped in a `LockResult`, handled by
  `unwrap`). It implements `Deref` to the inner data and **`Drop` to release
  the lock**, which happens automatically at the end of the inner scope. You
  can’t forget to unlock and block other threads. It is like
  `std::lock_guard` / `std::unique_lock`, but mandatory.

After the lock is released, printing the mutex shows the inner `i32` is now
`6`.

<!-- Old headings. Do not remove or links may break. -->

<a id="sharing-a-mutext-between-multiple-threads"></a>

#### Shared Access to `Mutex<T>`

Ten threads each increment a counter by 1, from 0 to 10. The first attempt
doesn’t compile, and the error is instructive:

<Listing number="16-13" file-name="src/main.rs" caption="Ten threads, each incrementing a counter guarded by a `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

</Listing>

- `counter` holds an `i32` in a `Mutex<T>`, as in Listing 16-12.
- A loop over a range spawns 10 threads with the same closure: it moves
  `counter` into the thread, locks it, and adds 1. When the closure finishes,
  `num` goes out of scope and releases the lock for another thread.
- The main thread collects the join handles, `join`s each one (as in Listing
  16-2), then locks the counter and prints the result.

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

`counter` was moved into the closure in the **previous loop iteration**.
Ownership of `counter` can’t be moved into several threads. Multiple ownership
from Chapter 15 is the obvious next step.

#### Multiple Ownership with Multiple Threads

Wrap the `Mutex<T>` in `Rc<T>` and clone the `Rc` before moving it into each
thread:

<Listing number="16-14" file-name="src/main.rs" caption="Attempting to use `Rc<T>` to allow multiple threads to own the `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

</Listing>

Different errors this time:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

The key lines in that long message are `` `Rc<Mutex<i32>>` cannot be sent
between threads safely `` and the reason, `` the trait `Send` is not implemented
for `Rc<Mutex<i32>>` ``. `Send`, covered in the next section, is one of the
traits that ensure types used with threads are meant for concurrent use.

`Rc<T>` isn’t thread-safe. It increments the count on `clone` and decrements it
on drop **without any concurrency primitive**, so another thread could
interrupt a count update. Wrong counts lead to subtle bugs: memory leaks, or
values dropped while still in use. What’s needed is `Rc<T>` with thread-safe
count updates. In C++ this would compile and be a latent bug; Rust stops it at
compile time.

#### Atomic Reference Counting with `Arc<T>`

`Arc<T>` is that type: _atomically reference-counted_ (the _a_ stands for
_atomic_). Atomics are another kind of concurrency primitive (see
[`std::sync::atomic`][atomic]<!-- ignore -->). They work like primitive types
but are safe to share across threads. `Arc<T>` is the real equivalent of
`std::shared_ptr`, whose count is also atomic.

Why isn’t everything atomic, and why don’t standard library types use `Arc<T>`
by default? **Thread safety has a performance cost**, worth paying only when
needed. Code that runs within a single thread is faster without the guarantees
atomics provide.

`Arc<T>` has the same API as `Rc<T>`, so the fix is changing the `use` line,
the call to `new`, and the call to `clone`:

<Listing number="16-15" file-name="src/main.rs" caption="Using an `Arc<T>` to wrap the `Mutex<T>` to be able to share ownership across multiple threads">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

</Listing>

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

The same structure works for more than counters: split a calculation into
independent parts across threads, and have each thread update the final result
through a `Mutex<T>`.

For simple numerical operations, the [`std::sync::atomic` module of the
standard library][atomic]<!-- ignore --> has simpler types than `Mutex<T>`
(`AtomicUsize` and friends, like `std::atomic<T>`), giving safe, concurrent,
atomic access to primitive types. A `Mutex` around a primitive was used here
only to show how `Mutex<T>` works.

<!-- Old headings. Do not remove or links may break. -->

<a id="similarities-between-refcelltrct-and-mutextarct"></a>

### Comparing `RefCell<T>`/`Rc<T>` and `Mutex<T>`/`Arc<T>`

- `counter` is immutable, yet we got a mutable reference to its contents, so
  **`Mutex<T>` provides interior mutability**, like the `Cell` family.
  `Rc<RefCell<T>>` in single-threaded code corresponds to
  `Arc<Mutex<T>>` in multithreaded code.
- Rust can’t prevent every logic error. `Rc<T>` risks reference cycles and
  leaks, and `Mutex<T>` risks **deadlocks**: an operation needs to lock two
  resources, and two threads each hold one lock and wait for the other forever.
  Exercise: write a Rust program that deadlocks, then research deadlock
  mitigation strategies for mutexes in any language and implement them in Rust.
  The API docs for `Mutex<T>` and `MutexGuard` are useful here.

Next: the `Send` and `Sync` traits and how to use them with custom types.

[atomic]: ../std/sync/atomic/index.html
