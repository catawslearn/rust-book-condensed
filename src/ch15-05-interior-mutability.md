## `RefCell<T>` and the Interior Mutability Pattern

_Interior mutability_ is a pattern for mutating data even while immutable
references to it exist, which the borrowing rules normally forbid. Inside, the
data structure uses `unsafe` code, meaning the rules are checked manually rather
than by the compiler (Chapter 20). Such types are usable only when the borrowing
rules are guaranteed to hold at runtime, even though the compiler can’t prove
it. The `unsafe` part is wrapped in a safe API, and the outer type is still
immutable. It is like C++ `mutable` members, but checked. `RefCell<T>` follows
this pattern.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

### Enforcing Borrowing Rules at Runtime

Unlike `Rc<T>`, `RefCell<T>` has a **single owner**. Its difference from
`Box<T>` is when the borrowing rules from Chapter 4 are checked:

- At any given time, you can have _either_ one mutable reference or any number
  of immutable references (but not both).
- References must always be valid.

| | Checked | Violation |
|---|---|---|
| references, `Box<T>` | compile time | compiler error |
| `RefCell<T>` | **runtime** | **panic** |

Compile-time checking catches errors earlier and costs nothing at runtime, so
it is the default and the right choice in most cases. Runtime checking allows
some memory-safe programs that the compile-time checks would reject. Static
analysis is inherently conservative, since some properties can’t be decided by
analyzing code (the Halting Problem is the famous example). When the compiler
can’t be sure, it rejects the program, possibly a correct one. Accepting an
incorrect program would break trust in Rust’s guarantees, while rejecting a
correct one is only an inconvenience. Use `RefCell<T>` when you are sure the
code follows the rules but the compiler can’t verify it.

Like `Rc<T>`, `RefCell<T>` is **single-threaded only** and gives a compile-time
error if used across threads. The multithreaded equivalent comes in Chapter 16.

When to choose which:

- `Rc<T>` enables multiple owners of the same data; `Box<T>` and `RefCell<T>`
  have single owners.
- `Box<T>` allows immutable or mutable borrows checked at compile time; `Rc<T>`
  allows only immutable borrows checked at compile time; `RefCell<T>` allows
  immutable or mutable borrows checked at runtime.
- Because `RefCell<T>` allows mutable borrows checked at runtime, you can
  mutate the value inside the `RefCell<T>` even when the `RefCell<T>` is
  immutable.

Mutating the value inside an immutable value is the interior mutability
pattern.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

### Using Interior Mutability

A consequence of the borrowing rules is that an immutable value can’t be
borrowed mutably:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

Sometimes a value should be able to mutate itself in its own methods while
appearing immutable to other code, which can’t mutate it. `RefCell<T>` provides
this without escaping the borrowing rules: the compiler allows the interior
mutability, and the rules are checked at runtime instead. A violation panics
rather than failing to compile.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

#### Testing with Mock Objects

A _test double_ is a type that stands in for another during testing, to observe
behavior and check that it is correct, like a stunt double in film. _Mock
objects_ are test doubles that record what happens during a test so you can
assert that the right actions occurred. Rust has no objects in the usual sense
and no built-in mocking in the standard library, but a struct can serve the same
purpose.

Scenario: a library tracks a value against a maximum and sends messages based on
how close the value is to it, for example a user’s quota of API calls. The
library only decides which message to send and when. The application provides
the sending mechanism (show it, email it, text it, …) by implementing the
`Messenger` trait:

<Listing number="15-20" file-name="src/lib.rs" caption="A library to keep track of how close a value is to a maximum value and warn when the value is at certain levels">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

- `Messenger::send(&self, msg: &str)` takes an **immutable** `&self`. This is
  the interface the mock must implement so it can be used like a real
  messenger.
- `set_value` returns nothing to assert on. The test must check that, for a
  given `max` and `value`, the messenger was told to send the right messages.

The mock should record messages instead of sending them. Create it, build a
`LimitTracker` that uses it, call `set_value`, then check what it recorded. The
borrow checker rejects the first attempt:

<Listing number="15-21" file-name="src/lib.rs" caption="An attempt to implement a `MockMessenger` that isn’t allowed by the borrow checker">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

- `MockMessenger` has `sent_messages: Vec<String>` and a `new` that starts with
  an empty list. Its `send` pushes the message onto `sent_messages`.
- The test creates a `LimitTracker` with a reference to the mock and
  `max = 100`, calls `set_value(80)` (more than 75 percent), and expects one
  recorded message.

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

`send` takes `&self`, so it can’t push. The compiler suggests `&mut self` in
both the `impl` and the trait, but **the trait shouldn’t change just for
testing**. The test must work with the existing design. The solution is to put
`sent_messages` in a `RefCell`:

<Listing number="15-22" file-name="src/lib.rs" caption="Using `RefCell<T>` to mutate an inner value while the outer value is considered immutable">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

- The field is now `RefCell<Vec<String>>`, and `new` wraps the empty vector in a
  `RefCell`.
- `send` still takes `&self`, matching the trait, and calls
  `self.sent_messages.borrow_mut()` to get a mutable reference to the vector,
  then `push`.
- The assertion uses `.borrow()` to get an immutable reference before calling
  `len()`.

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

#### Tracking Borrows at Runtime

`borrow()` and `borrow_mut()` take the place of `&` and `&mut`. They belong to
`RefCell<T>`’s safe API and return the smart pointers `Ref<T>` and `RefMut<T>`,
which implement `Deref`, so they behave like references.

`RefCell<T>` counts the active `Ref<T>` and `RefMut<T>` values. Each `borrow`
increments the immutable-borrow count, and dropping a `Ref<T>` decrements it.
The rule is the same as at compile time: many immutable borrows **or** one
mutable borrow at a time. Breaking it panics. Here `send` deliberately creates
two active mutable borrows in the same scope:

<Listing number="15-23" file-name="src/lib.rs" caption="Creating two mutable references in the same scope to see that `RefCell<T>` will panic">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

`one_borrow` and `two_borrow` are both `RefMut<T>`s from `borrow_mut`, in the
same scope. It compiles, but the test fails:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

The panic message is `already borrowed: BorrowMutError`. That is how
`RefCell<T>` handles violations at runtime. The trade-offs:

- Errors show up later in development, possibly not until production.
- There is a small runtime cost for tracking borrows.
- In return, you get functionality references can’t provide, such as a mock
  that records messages even though it is used where only immutable values are
  allowed.

(`try_borrow` and `try_borrow_mut` return a `Result` instead of panicking.)

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

### Allowing Multiple Owners of Mutable Data

`Rc<T>` gives multiple owners but only immutable access. `Rc<RefCell<T>>` gives
**multiple owners and mutation**. This is the common combination, and the
closest equivalent of `std::shared_ptr<T>` to a mutable object, with checked
aliasing. The cons list from Listing 15-18 couldn’t change its values once
created. With a `RefCell` inside `Cons`, the value stored in all the lists can
be modified:

<Listing number="15-24" file-name="src/main.rs" caption="Using `Rc<RefCell<i32>>` to create a `List` that we can mutate">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

- `value` is an `Rc<RefCell<i32>>`, kept so it can be accessed directly later.
  `a` is a `Cons` holding `Rc::clone(&value)`, so `a` and `value` both own the
  inner `5`; ownership isn’t transferred and `a` doesn’t borrow from `value`.
- `a` is wrapped in `Rc` so that `b` and `c` can both refer to it, as in Listing
  15-18.
- `*value.borrow_mut() += 10;`: automatic dereferencing (see [“Where’s the `->`
  Operator?”][wheres-the---operator]<!-- ignore -->) goes from the `Rc` to the
  `RefCell`. `borrow_mut` returns a `RefMut<i32>`, and `*` modifies the value.

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

`a`, `b`, and `c` all show `15`. The `List` is outwardly immutable, yet its data
can be changed when needed. The runtime borrow checks protect against data
races, which is sometimes worth a little speed in exchange for flexibility in
data structures. **`RefCell<T>` doesn’t work in multithreaded code.**
`Mutex<T>` is its thread-safe counterpart (Chapter 16).

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
