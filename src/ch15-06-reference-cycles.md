## Reference Cycles Can Leak Memory

Rust makes it hard, but not impossible, to accidentally create memory that is
never freed (a _memory leak_). Preventing leaks entirely is **not** one of
Rust’s guarantees, so leaks are considered memory safe (`std::mem::forget` and
`Box::leak` are even safe functions). With `Rc<T>` and `RefCell<T>`, items can
refer to each other in a cycle. Each count then stays above 0 and nothing is
dropped, which is the same pitfall as `std::shared_ptr` cycles in C++.

### Creating a Reference Cycle

<Listing number="15-25" file-name="src/main.rs" caption="A cons list definition that holds a `RefCell<T>` so that we can modify what a `Cons` variant is referring to">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-25/src/main.rs:here}}
```

</Listing>

This variant of the `List` from Listing 15-5 has `Cons(i32, RefCell<Rc<List>>)`.
Unlike Listing 15-24, which could modify the `i32`, this one can change **which
`List` a `Cons` points to**. `tail()` is a convenience accessor for the second
item of a `Cons`.

<Listing number="15-26" file-name="src/main.rs" caption="Creating a reference cycle of two `List` values pointing to each other">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

</Listing>

- `a` is an `Rc<List>` holding `5, Nil`. `b` is an `Rc<List>` holding `10`
  followed by `a`.
- `a.tail()` returns the `RefCell<Rc<List>>` in `a`, stored as `link`.
  `*link.borrow_mut() = Rc::clone(&b)` replaces the `Rc` to `Nil` with one to
  `b`, creating a cycle.
- `println!`s show the counts along the way.

With the last `println!` commented out:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

After the change, both `Rc`s have count 2. At the end of `main`, dropping `b`
takes its count to 1, so its heap memory isn’t freed. Dropping `a` takes `a`’s
count to 1, and it can’t be freed either, because the other `Rc` still refers to
it. The memory is never reclaimed:

<img alt="A rectangle labeled 'a' that points to a rectangle containing the integer 5. A rectangle labeled 'b' that points to a rectangle containing the integer 10. The rectangle containing 5 points to the rectangle containing 10, and the rectangle containing 10 points back to the rectangle containing 5, creating a cycle." src="img/trpl15-04.svg" class="center" />

<span class="caption">Figure 15-4: A reference cycle of lists `a` and `b`
pointing to each other</span>

Uncommenting the last `println!` makes Rust print `a` → `b` → `a` → … until the
**stack overflows**.

Here the program ends right after creating the cycle, so there is no real harm.
A more complex program that keeps lots of memory in cycles for a long time would
use more memory than it needs and could exhaust the system’s memory.

Cycles aren’t easy to create, but they are possible. With `RefCell<T>`
containing `Rc<T>`, or similar nested combinations of interior mutability and
reference counting, **you** must avoid cycles; Rust won’t catch them. A cycle is
a logic bug, to be minimized with automated tests, code review, and other
practices.

The other fix is to reorganize the data so that some references express
ownership and some don’t. Then a cycle can mix owning and non-owning links, and
only the owning ones decide whether a value is dropped. In Listing 15-25, `Cons`
must always own its list, so that isn’t possible there. A parent/child tree is
an example where non-owning links are the right tool.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-reference-cycles-turning-an-rct-into-a-weakt"></a>

### Preventing Reference Cycles Using `Weak<T>`

`Rc::clone` increases `strong_count`, and an `Rc<T>` is freed only when
`strong_count` is 0. `Rc::downgrade(&rc)` creates a **weak reference**, of type
`Weak<T>` (like `std::weak_ptr`):

- _Strong references_ share ownership. _Weak references_ don’t express
  ownership, and their count doesn’t affect when the value is freed.
- `downgrade` increments `weak_count` instead of `strong_count`. The value is
  freed when `strong_count` reaches 0, **whatever `weak_count` is**.
- So weak references can’t cause leaks: any cycle that includes a weak
  reference is broken once the strong counts of the values in it reach 0.
- The value may already be gone, so to use it, call **`weak.upgrade()`**, which
  returns `Option<Rc<T>>` (like `weak_ptr::lock()`): `Some` if the value still
  exists, `None` if it was dropped. Rust makes you handle both cases, so there
  is never an invalid pointer.

The example is a tree whose nodes know their children **and** their parent,
rather than a list whose items know only the next one.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-tree-data-structure-a-node-with-child-nodes"></a>

#### Creating a Tree Data Structure

First, nodes that know only their children:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

- `Vec<Rc<Node>>`: a node owns its children, and that ownership is shared with
  variables so each node can be accessed directly.
- `RefCell<…>` around the vector allows changing which nodes are children.

<Listing number="15-27" file-name="src/main.rs" caption="Creating a `leaf` node with no children and a `branch` node with `leaf` as one of its children">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

</Listing>

`leaf` (value 3, no children) is cloned into `branch` (value 5), so the `leaf`
node has two owners, `leaf` and `branch`. `branch.children` leads from `branch`
to `leaf`, but `leaf` has no reference to `branch` and doesn’t know they are
related.

#### Adding a Reference from a Child to Its Parent

What type should `parent` have? Not `Rc<T>`, because `leaf.parent` → `branch`
and `branch.children` → `leaf` would form a cycle, and the `strong_count`s would
never reach 0. Ownership should go one way: dropping a parent drops its
children, but dropping a child leaves the parent alive. So the child → parent
link is **weak**: `RefCell<Weak<Node>>`.

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

A node can now refer to its parent without owning it:

<Listing number="15-28" file-name="src/main.rs" caption="A `leaf` node with a weak reference to its parent node, `branch`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

</Listing>

`leaf` starts with no parent, an empty `Weak::new()`, so `upgrade()` returns
`None`:

```text
leaf parent = None
```

`branch` also has an empty `Weak` parent, since it has no parent, and `leaf` is
one of its children. Then `*leaf.parent.borrow_mut() = Rc::downgrade(&branch);`
gives `leaf` a `Weak<Node>` pointing to `branch`, created from `branch`’s
`Rc<Node>`. Printing the parent now gives `Some(branch)`. Printing doesn’t
recurse forever as in Listing 15-26, because `Weak` prints as `(Weak)`:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

The finite output shows there is no cycle. The counts confirm it.

#### Visualizing Changes to `strong_count` and `weak_count`

`branch` is created in an inner scope, so we can see what happens when it is
created and then dropped:

<Listing number="15-29" file-name="src/main.rs" caption="Creating `branch` in an inner scope and examining strong and weak reference counts">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

</Listing>

| Point | `leaf` strong/weak | `branch` strong/weak |
|---|---|---|
| after `leaf` is created | 1 / 0 | n/a |
| inner scope, after linking | 2 / 0 (`branch.children` holds a clone) | 1 / 1 (`leaf.parent`) |
| after inner scope | 1 / 0 | dropped |

When the inner scope ends, `branch`’s strong count reaches 0 and its `Node` is
dropped. The weak count of 1 from `leaf.parent` doesn’t keep it alive, so there
is no leak. `leaf.parent.borrow().upgrade()` returns `None` again. At the end,
`leaf` is once more the only reference to its node (1 strong, 0 weak).

All of the counting and dropping logic lives in `Rc<T>`, `Weak<T>`, and their
`Drop` implementations. Making the child → parent link a `Weak<T>` lets parents
and children point at each other without a cycle or a leak.

## Summary

- `Box<T>`: known size, pointing to heap data.
- `Rc<T>`: counts references to heap data so it can have multiple owners.
- `RefCell<T>`: interior mutability, for when an immutable type needs to change
  an inner value. It enforces the borrowing rules at runtime instead of compile
  time.
- `Deref` and `Drop` provide much of what smart pointers do.
- Reference cycles leak memory, and `Weak<T>` prevents them.

To implement your own smart pointers, see [“The Rustonomicon”][nomicon]. Next:
concurrency, including a few more smart pointers.

[nomicon]: ../nomicon/index.html
