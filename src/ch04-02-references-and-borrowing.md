## References and Borrowing

Instead of moving the `String` into `calculate_length` and handing it back in a
tuple (Listing 4-5), pass a _reference_. Like a pointer, a reference is an
address of data owned by someone else. Unlike a pointer, it is **guaranteed to
point to a valid value of its type for its whole life**: no null, no dangling.

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

The caller writes `&s1`, and the parameter type is `&String`. Unlike C++
references, `&` is explicit at both the call site and the type.

<img alt="Three tables: the table for s contains only a pointer to the table
for s1. The table for s1 contains the stack data for s1 and points to the
string data on the heap." src="img/trpl04-06.svg" class="center" />

<span class="caption">Figure 4-6: A diagram of `&String` `s` pointing at
`String` `s1`</span>

> Note: The opposite of referencing is _dereferencing_ with `*`. Some uses come
> in Chapter 8, and the details in Chapter 15.

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

A reference doesn’t own its target, so nothing is dropped when it stops being
used, and there is no ownership to give back. Creating a reference is called
_borrowing_.

References are **immutable by default**, like variables (`&T` is roughly
`const T&`):

<Listing number="4-6" file-name="src/main.rs" caption="Attempting to modify a borrowed value">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

### Mutable References

You need three changes: `let mut s`, `&mut s` at the call, and `&mut String` in
the signature. The signature then makes it clear that `change` mutates what it
borrows:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

**Restriction: while a mutable reference to a value exists, no other reference
to that value may exist.** Two `&mut` at once fails:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

`r1` must stay valid until its use in `println!`, and `r2` was created in
between. This restriction prevents **data races at compile time**. A _data race_
happens when:

- Two or more pointers access the same data at the same time.
- At least one of them writes.
- Nothing synchronizes the access.

Data races are undefined behavior and hard to debug at runtime. Rust refuses to
compile them. (Think of `&mut T` as an exclusive, compiler-checked `restrict`
pointer.)

Separate scopes allow several mutable references, just not _simultaneous_ ones:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Mixing mutable and immutable references is also forbidden:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Readers don’t expect the value to change under them. Any number of immutable
references is fine, because reading can’t affect other readers. In effect this
is a readers-writer lock checked at compile time.

**A reference’s scope runs from where it’s created to its last use**, not to the
end of the block. So this compiles: `r1` and `r2` are last used in the
`println!`, before `r3` is created, and the scopes don’t overlap.

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Borrow errors are potential bugs caught at compile time, with the exact
location given.

### Dangling References

A _dangling pointer_ points to memory that was freed and may have been reused.
Rust guarantees references never dangle: data can’t go out of scope before its
references do.

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

The message mentions lifetimes (Chapter 10). The key part is:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

`s` is deallocated when `dangle` returns, so the returned reference would point
to an invalid `String`. This is the classic C++ “returning a reference to a
local” bug, rejected at compile time. The fix is to return the `String` itself,
moving ownership out so nothing is deallocated:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

### The Rules of References

- At any given time, you can have _either_ one mutable reference _or_ any
  number of immutable references.
- References must always be valid.
