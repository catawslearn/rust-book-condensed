## What Is Ownership?

_Ownership_ is a set of rules, checked by the compiler, that govern how a
program manages memory. It is neither garbage collection nor manual
`malloc`/`free`. Violating a rule is a compile error, and ownership has **zero
runtime cost**. The examples here use strings.

> ### The Stack and the Heap
>
> In a systems language, whether a value lives on the stack or the heap changes
> how the language behaves. Quick review:
>
> - Stack: LIFO (_pushing onto_ and _popping off the stack_). Everything on it
>   must have a known, fixed size. Data whose size is unknown at compile time,
>   or can change, must go on the heap.
> - Heap: the allocator finds a big enough free spot, marks it used, and
>   returns a _pointer_ (_allocating on the heap_, or just _allocating_; pushing
>   onto the stack doesn’t count). The pointer has a fixed size, so it can live
>   on the stack.
> - Pushing is faster than allocating, because the allocator must search for
>   space and do bookkeeping. Heap access is slower too: you follow a pointer,
>   and CPUs are faster when they jump around memory less, as with stack data
>   that sits close together.
> - Calling a function pushes its arguments (possibly pointers to heap data) and
>   its locals. They are popped when it returns.
>
> Ownership exists mainly to manage heap data: tracking which code uses which
> heap data, minimizing duplicates, and freeing unused data.

### Ownership Rules

- Each value in Rust has an _owner_.
- There can only be one owner at a time.
- When the owner goes out of scope, the value will be dropped.

### Variable Scope

From here on, examples usually leave out `fn main() {`. Put them inside `main`
yourself. A _scope_ is the range of the program in which an item is valid.

```rust
let s = "hello";
```

`s` refers to a string literal, which is hardcoded into the program text. `s`
is valid from its declaration until the end of the current scope:

<Listing number="4-1" caption="A variable and the scope in which it is valid">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

</Listing>

### The `String` Type

The types from [“Data Types”][data-types]<!-- ignore --> have a known size,
live on the stack, and are trivially copied. `String` owns heap data, so it
shows how cleanup works. The same ownership rules apply to any complex type,
from the standard library or your own. Non-ownership aspects of `String` are in
[Chapter 8][ch8]<!-- ignore -->.

String literals are immutable, and their contents must be known at compile
time, so they can’t hold something like user input. `String` manages a
heap-allocated, growable buffer:

```rust
let s = String::from("hello");
```

`::` namespaces `from` under the `String` type (see [“Methods”][methods]<!--
ignore --> and [“Paths for Referring to an Item in the Module
Tree”][paths-module-tree]<!-- ignore -->). A `String` can be mutated:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

The difference from literals is how the two handle memory.

### Memory and Allocation

A literal’s text is baked into the executable, which is fast and efficient but
works only because it is immutable and its size is known. A growable `String`
needs heap memory of a size unknown at compile time, so:

- The memory must be requested from the allocator at runtime. `String::from`
  does this, as allocation works in most languages.
- The memory must be returned when we’re done. With a GC, the GC does it.
  Without one, you must pair exactly one `free` with each `allocate`. Forgetting
  wastes memory, freeing too early leaves an invalid variable, and freeing twice
  is a bug.

Rust frees the memory automatically when the owning variable goes out of
scope:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

At the closing `}`, Rust calls a special function, `drop`, where the type’s
author puts the cleanup code. For `String`, that code returns the memory.

> Note: This is C++ RAII. `drop` plays the role of the destructor.

The interesting cases come when several variables use the same heap data.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Variables and Data Interacting with Move

<Listing number="4-2" caption="Assigning the integer value of variable `x` to `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Integers are simple fixed-size values, so `y` is a copy and both `5`s are
pushed onto the stack. Now the `String` version:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

A `String` is three words on the stack: a pointer to the heap buffer, a length,
and a capacity. The heap buffer holds the contents:

<img alt="Two tables: the first table contains the representation of s1 on the
stack, consisting of its length (5), capacity (5), and a pointer to the first
value in the second table. The second table contains the representation of the
string data on the heap, byte by byte." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Figure 4-1: The representation in memory of a `String`
holding the value `"hello"` bound to `s1`</span>

Length is the number of bytes in use. Capacity is the number of bytes received
from the allocator (it doesn’t matter here). `let s2 = s1;` copies only the
pointer, length, and capacity, not the heap data:

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Figure 4-2: The representation in memory of the variable
`s2` that has a copy of the pointer, length, and capacity of `s1`</span>

It does _not_ copy the heap data as well, which could be very expensive for
large data:

<img alt="Four tables: two tables representing the stack data for s1 and s2,
and each points to its own copy of string data on the heap."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Figure 4-3: Another possibility for what `s2 = s1` might
do if Rust copied the heap data as well</span>

With two pointers to the same buffer, both `s1` and `s2` would free it at the
end of scope: a _double free_, which can corrupt memory and create security
holes. So after `let s2 = s1;`, Rust considers `s1` **no longer valid**, and
nothing is freed when `s1` goes out of scope. Using `s1` afterwards is a compile
error:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Copying the pointer, length, and capacity looks like a shallow copy. Because the
source is also invalidated, it’s called a _move_: `s1` was _moved_ into `s2`.

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap.
Table s1 is grayed out because s1 is no longer valid; only s2 can be used to
access the heap data." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Figure 4-4: The representation in memory after `s1` has
been invalidated</span>

Only `s2` frees the memory. Compared with C++:

- A move is **implicit**: plain assignment and pass-by-value move any non-`Copy`
  type. There is no `std::move`.
- A move is **destructive**: the source can’t be used at all (enforced at
  compile time), there is no “valid but unspecified” moved-from state, and no
  destructor runs for it.
- A move is always a bitwise copy of the stack part. There are no user-defined
  move constructors.

Design consequence: Rust **never automatically deep-copies** data. Any
_automatic_ copy is cheap.

#### Scope and Assignment

Assigning a completely new value to an existing variable drops the old value
immediately:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Nothing refers to the original `"hello"` buffer any more:

<img alt="One table representing the string value on the stack, pointing to
the second piece of string data (ahoy) on the heap, with the original string
data (hello) grayed out because it cannot be accessed anymore."
src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Figure 4-5: The representation in memory after the initial
value has been replaced in its entirety</span>

`drop` runs on `"hello"` immediately and its memory is freed. The program prints
`ahoy, world!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Variables and Data Interacting with Clone

`clone` deep-copies, heap data included (Figure 4-3). It is the explicit
counterpart of a C++ copy constructor:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

A `clone()` call is a visual marker that arbitrary, possibly expensive code
runs.

#### Stack-Only Data: Copy

This works, with no `clone` and no move:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Integers have a known size and live entirely on the stack. Copying them is
cheap, and deep and shallow copies are the same thing, so there is no reason to
invalidate `x`.

Types annotated with the **`Copy` trait** (traits: [Chapter 10][traits]<!--
ignore -->) are copied instead of moved, so the source stays valid after
assignment. This is like C++ “trivially copyable”.

- A type **can’t be `Copy` if it or any of its parts implements `Drop`**. That
  is a compile-time error, because something special has to happen when such a
  value goes out of scope.
- To add `Copy` to your own type, see [“Derivable
  Traits”][derivable-traits]<!-- ignore -->.

Rule of thumb: groups of simple scalar values can be `Copy`, and nothing that
allocates or is some form of resource can be (check the docs to be sure). `Copy`
types include:

- All the integer types, such as `u32`.
- The Boolean type, `bool`, with values `true` and `false`.
- All the floating-point types, such as `f64`.
- The character type, `char`.
- Tuples, if they only contain types that also implement `Copy`. For example,
  `(i32, i32)` implements `Copy`, but `(i32, String)` does not.

### Ownership and Functions

Passing an argument moves or copies it exactly as assignment does:

<Listing number="4-3" file-name="src/main.rs" caption="Functions with ownership and scope annotated">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Using `s` after `takes_ownership(s)` is a compile error. `x` is still usable
because `i32` is `Copy`.

### Return Values and Scope

Returning a value also transfers ownership:

<Listing number="4-4" file-name="src/main.rs" caption="Transferring ownership of return values">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

The pattern is always the same. Assigning a value to another variable moves it.
When a variable that owns heap data goes out of scope, `drop` cleans it up,
unless ownership was moved elsewhere.

To let a function use a value without keeping it, you could pass ownership in
and return it in a tuple along with the result:

<Listing number="4-5" file-name="src/main.rs" caption="Returning ownership of parameters">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

That is too much ceremony. _References_ let you use a value without taking
ownership.

[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
