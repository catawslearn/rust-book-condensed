<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

## Closures

Closures are anonymous functions that can be stored in variables or passed as
arguments, created in one place and called in another context. Unlike `fn`
functions, they **can capture values from the scope where they are defined**.
They are like C++ lambdas, except that the capture mode is inferred rather than
written in a capture list.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

### Capturing the Environment

Scenario: a T-shirt company gives a limited-edition shirt to someone on its
mailing list. The winner gets their favorite color if they set one in their
profile (it’s optional). Otherwise they get whichever color the company has the
most of. Colors are `ShirtColor::{Red, Blue}`, limited for simplicity. The
`Inventory` struct holds the stock as `shirts: Vec<ShirtColor>`, and
`giveaway` takes the winner’s optional preference and returns the color they
get:

<Listing number="13-1" file-name="src/main.rs" caption="Shirt company giveaway situation">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

The store has two blue shirts and one red. `giveaway` is called for a user who
prefers red and for a user with no preference. Only the body of `giveaway` uses
a new concept:

- `user_preference: Option<ShirtColor>`, then `.unwrap_or_else(...)`. The
  [`unwrap_or_else` method on `Option<T>`][unwrap-or-else]<!-- ignore -->
  takes a closure with no arguments that returns a `T` (here `ShirtColor`). On
  `Some(v)` it returns `v`. On `None` it calls the closure and returns its
  result.
- `|| self.most_stocked()` is a closure with no parameters (parameters go
  between the pipes) whose body calls `self.most_stocked()`. It is defined here
  and evaluated later by `unwrap_or_else`, only if needed.

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

The standard library knows nothing about `Inventory`, `ShirtColor`, or this
logic. The closure **captures an immutable reference to `self`** and carries it,
along with the code, into `unwrap_or_else`. A `fn` can’t capture its
environment like this.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

### Inferring and Annotating Closure Types

Closures usually need **no type annotations** for parameters or return value.
`fn` signatures need them because they form an explicit interface that everyone
must agree on. Closures aren’t exposed that way: they are stored in variables
and used without being named in a library’s interface. They are also short and
used in a narrow context, so the compiler infers their types as it does for
most variables (in rare cases closures need annotations too). You may still
annotate for explicitness, at the cost of verbosity. Here the closure is stored
in a variable instead of being defined at the call site as in Listing 13-1:

<Listing number="13-2" file-name="src/main.rs" caption="Adding optional type annotations of the parameter and return value types in the closure">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

A function and closures that all add 1, aligned for comparison. Apart from the
pipes, closure syntax differs from function syntax mainly in how much is
optional:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

`v2` is fully annotated. `v3` drops the types. `v4` also drops the braces, which
are optional for a single-expression body. `v3` and `v4` compile only if the
closures are called somewhere, because their types are inferred from use, just
as `let v = Vec::new();` needs an annotation or an inserted value.

**The compiler infers one concrete type** for each parameter and for the return
value. A closure is not generic, unlike a C++ `auto` parameter lambda:

<Listing number="13-3" file-name="src/main.rs" caption="Attempting to call a closure whose types are inferred with two different types">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

The first call, with a `String`, fixes `x` and the return type as `String`.
Calling it with an integer is then a type error.

### Capturing References or Moving Ownership

Closures capture in three ways, matching the three ways a function takes a
parameter: borrowing immutably, borrowing mutably, or taking ownership. The
closure **picks the least it needs** based on what its body does with the
values.

Immutable borrow, since printing needs only `&list`:

<Listing number="13-4" file-name="src/main.rs" caption="Defining and calling a closure that captures an immutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

A variable can hold a closure, which is then called like a function:
`only_borrows()`. Shared borrows can coexist, so `list` is usable before the
definition, between the definition and the call, and after the call:

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

Mutable borrow, because the body pushes to `list`:

<Listing number="13-5" file-name="src/main.rs" caption="Defining and calling a closure that captures a mutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

The `println!` between definition and call is gone. **The closure holds a
`&mut list` from its definition until its last use**, so no other borrow,
including an immutable one for printing, is allowed in between. The borrow ends
after the call because the closure isn’t used again. Try adding a `println!`
there to see the error.

**`move`** before the parameter list forces the closure to take ownership of
what it captures, even if the body only needs a reference. This is mainly used
to hand data to a new thread (threads are covered in Chapter 16):

<Listing number="13-6" file-name="src/main.rs" caption="Using `move` to force the closure for the thread to take ownership of `list`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

The body still only needs `&list`, but `move` is required. The new thread may
outlive the rest of `main`, or `main` may finish first. If `main` kept ownership
and dropped `list` before the thread ran, the thread’s reference would dangle,
so the compiler requires `list` to be moved into the closure. Try removing
`move`, or using `list` in `main` after the closure is defined, to see the
errors. (C++ would compile `[&list]` here and leave you a dangling reference.)

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

### Moving Captured Values Out of Closures

How a closure captures determines what moves _into_ it. What its body does with
the captured values when called determines what moves _out_. A body can move a
captured value out, mutate it, do neither, or capture nothing at all.

That behavior decides which **`Fn` traits** the closure implements, and those
traits are how functions and structs say which closures they accept. Closures
implement one, two, or all three, additively:

* `FnOnce`: callable at least once. **Every** closure implements it. A closure
  that moves a captured value out of its body implements **only** `FnOnce`,
  because it can be called only once.
* `FnMut`: doesn’t move captured values out, but may mutate them. Callable more
  than once.
* `Fn`: neither moves out nor mutates, or captures nothing. Callable more than
  once without changing its environment, which matters for things like calling
  it many times concurrently.

So `Fn` ⊂ `FnMut` ⊂ `FnOnce` as sets of closures: anything that accepts `FnOnce`
accepts all closures. There is no C++ equivalent of these distinctions.
`std::function` and `std::move_only_function` don’t track them. A Rust closure
is **an anonymous struct of its captures plus a call operator**, like a C++
lambda, and as with C++ lambdas each closure has its own unique type.

`Option<T>::unwrap_or_else` from Listing 13-1:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

- `T` is the `Some` type and also the return type: an `Option<String>` gives a
  `String`.
- `F` is the type of the closure argument `f`. Its bound `FnOnce() -> T` means
  it takes no arguments and returns a `T`. `FnOnce` expresses that `f` is
  called **at most once**: never on `Some`, once on `None`.
- Every closure implements `FnOnce`, so this accepts all three kinds, which is
  as flexible as possible.

> Note: If you don’t need to capture anything, you can pass a function name
> wherever an `Fn` trait is expected, for example `unwrap_or_else(Vec::new)` on
> an `Option<Vec<T>>` to get an empty vector for `None`. The compiler
> implements whichever `Fn` traits apply to a function definition.

Slices’ `sort_by_key` takes an `FnMut` instead. Its closure receives a reference
to the current item and returns an orderable key `K`, which is useful for
sorting by one attribute of each item. Here rectangles are sorted by `width`,
low to high:

<Listing number="13-7" file-name="src/main.rs" caption="Using `sort_by_key` to order rectangles by width">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

`sort_by_key` calls the closure **once per item**, so it needs `FnMut` (at
least). `|r| r.width` captures, mutates, and moves nothing, so it qualifies. An
`FnOnce`-only closure does not:

<Listing number="13-8" file-name="src/main.rs" caption="Attempting to use an `FnOnce` closure with `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

This is a contrived, broken attempt to count calls. It pushes `value`, a
captured `String`, into `sort_operations`, which moves `value` out of the
closure. A second call would have no `value` left to push, so the closure is
only `FnOnce`:

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

The error points at the line that moves `value` out. The fix is to avoid moving
out of the environment. A counter captured by `&mut` and incremented on each
call is a simpler way to count, and it is `FnMut`:

<Listing number="13-9" file-name="src/main.rs" caption="Using an `FnMut` closure with `sort_by_key` is allowed.">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

The `Fn` traits matter whenever you define or use functions or types that take
closures. Many iterator methods take closures, which is the next topic.

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else
