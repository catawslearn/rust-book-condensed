## Running Code on Cleanup with the `Drop` Trait

`Drop` customizes what happens when a value is about to go out of scope. It is
Rust’s destructor, and RAII works exactly as in C++. Any type can implement it,
for example to release files or network connections. It comes up with smart
pointers because they almost always use it: a dropped `Box<T>` frees its heap
allocation.

In some languages, some types (file handles, sockets, locks) must be freed
manually after every use, and forgetting can overload or crash the system. In
Rust the compiler inserts the cleanup code wherever a value goes out of scope,
so you don’t have to place it everywhere an instance is finished with, and
resources don’t leak.

`Drop` requires one method, `drop(&mut self)`. Here it prints, to show when it
runs:

<Listing number="15-14" file-name="src/main.rs" caption="A `CustomSmartPointer` struct that implements the `Drop` trait where we would put our cleanup code">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

</Listing>

`Drop` is in the prelude, so no `use` is needed. The body of `drop` is where
real cleanup logic would go. `main` creates two instances and prints
`CustomSmartPointers created`. Both are dropped at the end of `main` with no
explicit call:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

**Variables are dropped in reverse order of creation**, so `d` goes before `c`,
as in C++.

<!-- Old headings. Do not remove or links may break. -->

<a id="dropping-a-value-early-with-std-mem-drop"></a>

Automatic `drop` can’t easily be disabled, and usually shouldn’t be, since
automatic cleanup is the point. Sometimes you want to clean up **early**, for
example releasing a lock guard so other code in the same scope can acquire the
lock. **You may not call `Drop::drop` yourself:**

<Listing number="15-15" file-name="src/main.rs" caption="Attempting to call the `drop` method from the `Drop` trait manually to clean up early">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

The error says explicit _destructor_ calls aren’t allowed. A destructor is the
general term for a function that cleans up an instance, the counterpart of a
_constructor_; Rust’s `drop` is one. Rust would still call `drop` at the end of
`main`, so an explicit call would mean a **double free**. (In C++ an explicit
destructor call followed by the automatic one is UB; Rust forbids it outright.)

Instead, use **`std::mem::drop(value)`**, which is in the prelude and is not the
`Drop::drop` method. It takes the value by move, so it is dropped right away and
the compiler knows it is gone:

<Listing number="15-16" file-name="src/main.rs" caption="Calling `std::mem::drop` to explicitly drop a value before it goes out of scope">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

``Dropping CustomSmartPointer with data `some data`!`` is printed between
`CustomSmartPointer created` and `CustomSmartPointer dropped before the end of
main`, so `c` was dropped at that point.

- `Drop` implementations make cleanup convenient and safe in many ways, even for
  writing your own memory allocator. With ownership, you never have to remember
  to clean up.
- You also can’t accidentally clean up a value that is still in use. The
  ownership system that keeps references valid also guarantees that `drop` runs
  only once, when the value is no longer used.

Next: other smart pointers in the standard library.
