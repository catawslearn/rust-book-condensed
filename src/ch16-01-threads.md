## Using Threads to Run Code Simultaneously

The OS runs a program’s code in a _process_ and manages many processes at once.
Within a program, independent parts can run simultaneously as _threads_, for
example a web server handling several requests at once. Threads can improve
performance, but they add complexity because there is no guaranteed order of
execution across threads. That leads to:

- Race conditions, in which threads are accessing data or resources in an
  inconsistent order
- Deadlocks, in which two threads are waiting for each other, preventing both
  threads from continuing
- Bugs that only happen in certain situations and are hard to reproduce and fix
  reliably

Rust reduces these problems, but multithreaded code still needs careful thought
and a different structure from single-threaded code.

Languages implement threads in different ways, and many operating systems
provide an API for creating them. The standard library uses a **1:1 model**: one
OS thread per language thread, like `std::thread`. Crates offer other threading
models with different trade-offs, and async (next chapter) is another approach
to concurrency.

### Creating a New Thread with `spawn`

`thread::spawn` takes a closure (Chapter 13) containing the code to run in the
new thread:

<Listing number="16-1" file-name="src/main.rs" caption="Creating a new thread to print one thing while the main thread prints something else">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

**When the main thread finishes, all spawned threads are shut down**, finished
or not. Dropping a `JoinHandle` detaches the thread; there is no
`std::terminate` as with a joinable C++ `std::thread`. Output varies between
runs but looks like this:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

- `thread::sleep` pauses a thread briefly so another can run. The threads will
  probably take turns, but that depends on the OS scheduler and isn’t
  guaranteed.
- In this run the main thread printed first, even though the spawned thread’s
  print comes first in the code.
- The spawned thread was told to count to 9 but only reached 5 before the main
  thread finished.

If you see only main-thread output, or no interleaving, increase the ranges to
give the OS more chances to switch threads.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### Waiting for All Threads to Finish

In Listing 16-1 the spawned thread is usually cut short, and since thread order
isn’t guaranteed, it might not run at all. `thread::spawn` returns a
`JoinHandle<T>`, an owned value whose `join` method waits for the thread to
finish:

<Listing number="16-2" file-name="src/main.rs" caption="Saving a `JoinHandle<T>` from `thread::spawn` to guarantee the thread is run to completion">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

`join` **blocks** the current thread until the handle’s thread terminates.
Blocking means the thread can’t do work or exit. With `join` after the main
loop:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

The threads still alternate, but `main` doesn’t end until the spawned thread is
done. With `join` moved **before** the main loop:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

There is no interleaving. Small details like where `join` is called decide
whether threads actually run at the same time.

### Using `move` Closures with Threads

`move` closures are common with `thread::spawn`, because the closure takes
ownership of the values it uses, transferring them from one thread to another
(see [“Capturing References or Moving Ownership”][capture]<!-- ignore -->). The
closure in Listing 16-1 takes no arguments and uses no data from the main
thread. To use such data, the closure must capture it:

<Listing number="16-3" file-name="src/main.rs" caption="Attempting to use a vector created by the main thread in another thread">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

Rust **infers** the capture. `println!` needs only `&v`, so the closure borrows
`v`. But Rust can’t tell how long the spawned thread will run, so it can’t know
whether the reference stays valid. A case where it clearly wouldn’t:

<Listing number="16-4" file-name="src/main.rs" caption="A thread with a closure that attempts to capture a reference to `v` from a main thread that drops `v`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

If this were allowed, the spawned thread might be put in the background without
running at all. The main thread then drops `v` (with `drop` from Chapter 15),
and when the spawned thread finally runs, its reference to `v` is invalid. The
compiler’s advice for Listing 16-3:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

`move` makes the closure take ownership instead of letting Rust infer a borrow:

<Listing number="16-5" file-name="src/main.rs" caption="Using the `move` keyword to force a closure to take ownership of the values it uses">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

`move` doesn’t fix Listing 16-4, which is wrong for a different reason. `v`
would be moved into the closure, so the main thread could no longer `drop` it:

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

Ownership catches both cases:

- Listing 16-3 failed because Rust conservatively only borrowed `v`, and the
  main thread could in theory invalidate that borrow.
- `move` promises Rust that the main thread won’t use `v` again. Listing 16-4
  breaks that promise by using `v` afterward.
- `move` overrides the conservative default of borrowing. It never allows
  breaking the ownership rules.

Next: ways to use threads.

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership
