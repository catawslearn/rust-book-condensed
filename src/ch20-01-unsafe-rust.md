## Unsafe Rust

So far all code has had its memory safety guarantees enforced at compile time.
_Unsafe Rust_ is a second language inside Rust that doesn’t enforce them. It
works like regular Rust but has extra superpowers. It exists for two reasons:

- **Static analysis is conservative.** It is better for the compiler to reject
  some valid programs than to accept invalid ones. When code _might_ be fine but
  the compiler lacks the information to be sure, `unsafe` says “Trust me, I know
  what I’m doing.” You do so at your own risk: misuse can cause memory unsafety
  such as null pointer dereferences.
- **Hardware is inherently unsafe.** Low-level systems programming, such as
  talking directly to the OS or writing an OS, is one of Rust’s goals, and some
  of those tasks are impossible without unsafe operations.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

### Performing Unsafe Superpowers

An `unsafe` block allows five actions, the _unsafe superpowers_, that safe Rust
forbids:

1. Dereference a raw pointer.
1. Call an unsafe function or method.
1. Access or modify a mutable static variable.
1. Implement an unsafe trait.
1. Access fields of `union`s.

- `unsafe` **doesn’t turn off the borrow checker** or any other check.
  References used in unsafe code are still checked. It only unlocks these five
  features, which the compiler then doesn’t check for memory safety, so you
  still get some safety inside an unsafe block.
- `unsafe` doesn’t mean the code is necessarily dangerous or has memory
  problems. It means **the programmer** is responsible for making sure the
  block accesses memory validly.
- Mistakes will happen, but because these five operations must be inside
  `unsafe`, **any memory-safety bug must be in an `unsafe` block**. Keep the
  blocks small; it pays off when hunting memory bugs.
- To isolate unsafe code, **wrap it in a safe abstraction with a safe API**
  (shown below with unsafe functions). Parts of the standard library are safe
  abstractions over audited unsafe code. Wrapping keeps `unsafe` from leaking
  into every place that uses the functionality, because using a safe
  abstraction is safe.

The sections below cover each superpower, plus some safe interfaces to unsafe
code.

### Dereferencing a Raw Pointer

References are always valid (see [“Dangling
References”][dangling-references]<!-- ignore -->). Unsafe Rust adds **raw
pointers**: `*const T` (immutable) and `*mut T` (mutable), roughly C’s
`const T*` and `T*`. The `*` is part of the type name, not the dereference
operator. For raw pointers, _immutable_ means the pointer can’t be directly
assigned to after being dereferenced. Unlike references and smart pointers, raw
pointers:

- Are allowed to ignore the borrowing rules by having both immutable and
  mutable pointers or multiple mutable pointers to the same location
- Aren’t guaranteed to point to valid memory
- Are allowed to be null
- Don’t implement any automatic cleanup

Giving up these guarantees buys performance, or the ability to interface with
another language or with hardware where Rust’s guarantees don’t apply.

<Listing number="20-1" caption="Creating raw pointers with the raw borrow operators">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

- **Creating raw pointers is safe**, so no `unsafe` here. Only dereferencing
  them requires `unsafe`.
- The **raw borrow operators**: `&raw const num` gives a `*const i32`, and
  `&raw mut num` gives a `*mut i32`. These came straight from a local variable,
  so they are known to be valid, but that can’t be assumed of raw pointers in
  general.

A pointer of uncertain validity, cast with `as` instead of borrowed, pointing at
an arbitrary address. Using arbitrary memory is **undefined**: there may or may
not be data there, the compiler may optimize the access away, or the program
may segfault. There is rarely a good reason to do this, especially when a raw
borrow works, but it is possible:

<Listing number="20-2" caption="Creating a raw pointer to an arbitrary memory address">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

Dereferencing with `*` requires `unsafe`:

<Listing number="20-3" caption="Dereferencing raw pointers within an `unsafe` block">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

Creating a pointer does no harm; only accessing the pointed-to value can hit an
invalid value. Listings 20-1 and 20-3 also create a `*const i32` and a
`*mut i32` to the **same** location, `num`. With references, an immutable and a
mutable reference to `num` at once wouldn’t compile. With raw pointers it does,
and writing through the mutable one could cause a **data race**. Be careful!

Why use raw pointers at all? Mainly for **interfacing with C** (next section)
and for **building safe abstractions the borrow checker can’t understand**.

### Calling an Unsafe Function or Method

An `unsafe fn` looks like a normal function with `unsafe` before it. It means
the function has **requirements the caller must uphold** that Rust can’t check.
Calling it inside an `unsafe` block says you have read its documentation and
take responsibility for its contract:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

Calling `dangerous` outside an `unsafe` block is an error:

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

The `unsafe` block asserts that you have read the docs, understand how to use
it properly, and have verified that you are fulfilling its contract.

**The body of an `unsafe fn` still needs `unsafe` blocks** for unsafe
operations, just like a regular function, and the compiler warns if you forget.
That keeps unsafe blocks as small as possible, since the whole body may not need
unsafe operations.

#### Creating a Safe Abstraction over Unsafe Code

A function containing unsafe code needn’t be `unsafe` itself; wrapping unsafe
code in a safe function is a common abstraction. Example: the standard
library’s `split_at_mut`, a safe method on mutable slices that splits one slice
in two at a given index:

<Listing number="20-4" caption="Using the safe `split_at_mut` function">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

It can’t be written in safe Rust alone. An attempt, simplified to a function
over `i32` slices rather than a method generic over `T`:

<Listing number="20-5" caption="An attempted implementation of `split_at_mut` using only safe Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

It gets the length and asserts `mid <= len`, so an index past the end panics
before it is used. Then it returns two mutable slices in a tuple: start to
`mid`, and `mid` to the end.

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

The borrow checker only sees two borrows of the same slice. It can’t tell that
they cover **non-overlapping** parts, which is fundamentally fine. When you know
the code is fine and Rust doesn’t, that is the time for unsafe code:

<Listing number="20-6" caption="Using unsafe code in the implementation of the `split_at_mut` function">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

- A slice is a pointer to some data plus a length (see [“The Slice
  Type”][the-slice-type]<!-- ignore -->). `len` gives the length, and
  `as_mut_ptr` gives the raw pointer, here a `*mut i32` stored in `ptr`.
- The `mid` assertion stays. `slice::from_raw_parts_mut(ptr, mid)` builds a
  slice from a raw pointer and a length. `ptr.add(mid)` gives a pointer starting
  at `mid`, and a second slice covers the remaining `len - mid` items.
- `slice::from_raw_parts_mut` is unsafe because it must trust that the pointer
  is valid. `add` is unsafe because it must trust that the offset is also a
  valid pointer. Both calls go in an `unsafe` block.
- The code and the `mid <= len` assertion show that every raw pointer used is a
  valid pointer into the slice, so this is an acceptable and appropriate use of
  `unsafe`.
- **The resulting `split_at_mut` isn’t `unsafe`** and can be called from safe
  Rust. It is a safe abstraction, because it only creates valid pointers from
  data it has access to.

By contrast, this takes an arbitrary memory location and makes a slice 10,000
items long, which will likely crash when used:

<Listing number="20-7" caption="Creating a slice from an arbitrary memory location">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

The code doesn’t own that memory, and nothing guarantees it holds valid `i32`s.
Using `values` as a valid slice is **undefined behavior**.

#### Using `extern` Functions to Call External Code

`extern` supports a **Foreign Function Interface (FFI)**, a way for one
language to define functions that another (foreign) language can call. Here is
C’s `abs`. Functions in `extern` blocks are generally unsafe to call, because
other languages don’t enforce Rust’s rules and Rust can’t check them, so the
programmer is responsible. That is why the block itself must be marked
**`unsafe extern`**:

<Listing number="20-8" file-name="src/main.rs" caption="Declaring and calling an `extern` function defined in another language">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

- The block lists the names and signatures of the foreign functions.
- `"C"` names the **ABI** (_application binary interface_), which defines how
  the function is called at the assembly level. `"C"` is the most common and
  follows the C language’s ABI. All supported ABIs are listed in [the Rust
  Reference][ABI].
- Every item in an `unsafe extern` block is **implicitly unsafe**. Some FFI
  functions are actually safe; `abs` has no memory-safety concerns and accepts
  any `i32`. Prefix it with **`safe`**, and calling it no longer needs an
  `unsafe` block:

<Listing number="20-9" file-name="src/main.rs" caption="Explicitly marking a function as `safe` within an `unsafe extern` block and calling it safely">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

Marking a function `safe` **doesn’t make it safe**. It is a promise to Rust that
it is, and keeping that promise is your responsibility.

#### Calling Rust Functions from Other Languages

`extern` also lets other languages call Rust functions. Instead of an `extern`
block, put `extern "ABI"` just before `fn`, and add **`#[unsafe(no_mangle)]`**
to turn off name mangling.

- _Mangling_ is when the compiler changes a function’s name to one with more
  information for later compilation stages, but less readable. Every compiler
  mangles differently, so a Rust function must be unmangled for other languages
  to name it. This is like `extern "C"` in C++.
- It is unsafe because, without mangling, names can collide across libraries.
  You are responsible for choosing a name that is safe to export unmangled.

`call_from_c` becomes callable from C once compiled to a shared library and
linked:

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

Here `unsafe` is needed only in the attribute, not on an `extern` block.

### Accessing or Modifying a Mutable Static Variable

Rust supports global variables, but they can conflict with the ownership rules:
two threads accessing the same mutable global can cause a data race. Globals are
called **static** variables:

<Listing number="20-10" file-name="src/main.rs" caption="Defining and using an immutable static variable">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

- They resemble constants (see [“Declaring Constants”][constants]<!-- ignore
  -->) and are named in `SCREAMING_SNAKE_CASE` by convention.
- They can only store references with the **`'static` lifetime**, which the
  compiler infers, so no annotation is needed.
- **Accessing an immutable static is safe.**
- **`static` vs. `const`**: a static’s value has a **fixed address in memory**,
  so every use accesses the same data. A constant may be duplicated wherever
  it’s used (like an inlined `constexpr` value in C++). Statics can also be
  **mutable**, and **accessing or modifying a mutable static is unsafe**:

<Listing number="20-11" file-name="src/main.rs" caption="Reading from or writing to a mutable static variable is unsafe.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

- Mutability is declared with `mut`, and every read or write of `COUNTER` must
  be inside `unsafe`. This prints `COUNTER: 3` because it is single-threaded.
  Access from multiple threads would likely race, which is undefined behavior,
  so the whole function is marked `unsafe` and its safety limitation is
  documented, telling callers what they may and may not do safely.
- **Convention**: write a `SAFETY` comment on every unsafe function explaining
  what the caller must do to call it safely, and a `SAFETY` comment on every
  unsafe operation explaining how the rules are upheld.
- A lint **denies by default** creating references to a mutable static. You
  must either opt out explicitly with `#[allow(static_mut_refs)]` or go through
  a raw pointer made with a raw borrow operator. That includes references
  created invisibly, as by `println!` in this listing. Requiring raw pointers
  makes the safety requirements more obvious.

Globally accessible mutable data makes data races hard to rule out, which is
why mutable statics are unsafe. Where possible, prefer Chapter 16’s concurrency
techniques and thread-safe smart pointers, such as atomics or `Mutex`, so the
compiler checks cross-thread access.

### Implementing an Unsafe Trait

A trait is **unsafe** when at least one of its methods has an invariant the
compiler can’t verify. Declare it `unsafe trait` and implement it with
`unsafe impl`:

<Listing number="20-12" caption="Defining and implementing an unsafe trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

`unsafe impl` promises to uphold the invariants the compiler can’t verify.
Example: `Send` and `Sync` (see [“Extensible Concurrency with `Send` and
`Sync`”][send-and-sync]<!-- ignore -->) are implemented automatically when a
type is made entirely of `Send`/`Sync` types. A type containing something that
is neither, such as a raw pointer, can be marked `Send` or `Sync` only with
`unsafe impl`, because Rust can’t verify that it is safe to send across threads
or access from several threads. You check that manually and say so with
`unsafe`.

### Accessing Fields of a Union

The last superpower is reading union fields. A _union_ is like a `struct`, but
only one declared field is in use in a given instance at a time. Unions are
used mainly to interface with C unions. Reading a field is unsafe because Rust
can’t guarantee what type of data the instance currently holds (there is no
tag). More in [the Rust Reference][unions].

### Using Miri to Check Unsafe Code

**Miri** is an official tool for detecting undefined behavior. The borrow
checker is _static_ (it works at compile time). Miri is _dynamic_: it runs your
program or test suite and detects violations of the rules it understands about
how Rust should work. It is comparable to running C++ under sanitizers.

- It needs **nightly** Rust (see [Appendix G: How Rust is Made and “Nightly
  Rust”][nightly]<!-- ignore -->). Install nightly and Miri with
  `rustup +nightly component add miri`. This doesn’t change your project’s Rust
  version; it only adds the tool.
- Run it with `cargo +nightly miri run` or `cargo +nightly miri test`.

Run against Listing 20-7:

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

Miri **warns** about casting an integer to a pointer, which might be a problem,
but it can’t tell because it doesn’t know where the pointer came from. Then it
**errors** where Listing 20-7 has undefined behavior: a dangling pointer. Now
the risk is known and can be fixed. Sometimes Miri even suggests fixes.

Limits:

- Miri is dynamic, so it only catches problems in code that **actually runs**.
  Use it together with good tests.
- It doesn’t cover every way code can be unsound.
- If Miri _does_ catch a problem, there is a bug. If it _doesn’t_, that doesn’t
  mean there isn’t one. It still catches a lot; try it on this chapter’s other
  unsafe examples.

More at [its GitHub repository][miri].

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

### Using Unsafe Code Correctly

Using `unsafe` for one of the five superpowers isn’t wrong or frowned upon, but
it is harder to get right because the compiler can’t help with memory safety.
When you have a reason, use it. The explicit annotation makes it easier to
trace problems when they occur, and Miri can increase confidence that the code
upholds Rust’s rules. For a much deeper treatment, read the official guide to
unsafe Rust, [The Rustonomicon][nomicon].

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-references
[ABI]: ../reference/items/external-blocks.html#abi
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: ../reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
