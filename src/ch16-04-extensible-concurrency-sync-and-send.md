<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## Extensible Concurrency with `Send` and `Sync`

Almost all the concurrency features so far come from the standard library, not
the language, and you can write your own or use other people’s. Two of the key
concepts that **are** built into the language are the `std::marker` traits
`Send` and `Sync`.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### Transferring Ownership Between Threads

**`Send`**: ownership of values of the type can be transferred to another
thread.

- Almost every type is `Send`. `Rc<T>` is an exception: if you cloned an `Rc`
  and sent the clone to another thread, both threads might update the count at
  the same time. `Rc<T>` is meant for single-threaded use, where you don’t want
  to pay the thread-safety cost.
- So the type system and trait bounds ensure an `Rc<T>` can never be sent
  across threads unsafely by accident. That is the
  `` the trait `Send` is not implemented for `Rc<Mutex<i32>>` `` error from
  Listing 16-14. `Arc<T>` is `Send`, so it compiled.
  (`thread::spawn` requires its closure, and therefore everything it captures,
  to be `Send`.)
- A type made entirely of `Send` types is automatically `Send`. Almost all
  primitive types are `Send`; raw pointers (Chapter 20) are the exception.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### Accessing from Multiple Threads

**`Sync`**: it is safe for the type to be referenced from multiple threads.
Precisely, **`T: Sync` if and only if `&T: Send`**, meaning a shared reference
can be sent safely to another thread.

- All primitive types are `Sync`, and a type made entirely of `Sync` types is
  `Sync`.
- `Rc<T>` isn’t `Sync`, for the same reason it isn’t `Send`.
- `RefCell<T>` and the related `Cell<T>` family aren’t `Sync`, because
  `RefCell`’s runtime borrow tracking isn’t thread-safe. (They can still be
  `Send`.)
- `Mutex<T>` is `Sync`, so it can be shared between threads, as in [“Shared
  Access to `Mutex<T>`”][shared-access]<!-- ignore -->.

### Implementing `Send` and `Sync` Manually Is Unsafe

Types made of `Send` and `Sync` parts get these traits automatically (they are
_auto traits_). As marker traits they have no methods; they only enforce
concurrency invariants. Implementing them by hand means writing `unsafe` Rust
code (Chapter 20). Building new concurrent types from parts that aren’t `Send`
and `Sync` takes careful thought to uphold the safety guarantees; see [“The
Rustonomicon”][nomicon]. A C++ type has no such compile-time thread-safety
label, so this is a guarantee C++ can’t express.

## Summary

Async programming comes in the next chapter, and the Chapter 21 project uses
these concepts in a more realistic setting. Since little of Rust’s concurrency
is part of the language itself, many solutions are crates, which evolve faster
than the standard library. Search for current, state-of-the-art crates for
multithreaded work.

The standard library provides channels for message passing and smart pointers
such as `Mutex<T>` and `Arc<T>` that are safe in concurrent contexts. The type
system and borrow checker guarantee **no data races and no invalid
references**. Once the code compiles, it runs on multiple threads without the
hard-to-find bugs common in other languages. Deadlocks and logic errors are
still your responsibility.

[shared-access]: ch16-03-shared-state.html#shared-access-to-mutext
[nomicon]: ../nomicon/index.html
