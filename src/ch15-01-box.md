## Using `Box<T>` to Point to Data on the Heap

`Box<T>` stores data on the heap, with the pointer on the stack (stack vs. heap:
Chapter 4). It is `std::unique_ptr<T>` without a null state. There is no
overhead beyond the heap allocation, and no extra capabilities. Use it:

- When you have a type whose size can’t be known at compile time, and you want
  to use a value of that type in a context that requires an exact size
- When you have a large amount of data, and you want to transfer ownership but
  ensure that the data won’t be copied when you do so
- When you want to own a value, and you care only that it’s a type that
  implements a particular trait rather than being of a specific type

The first case is shown in [“Enabling Recursive Types with
Boxes”](#enabling-recursive-types-with-boxes)<!-- ignore -->. In the second,
moving a large value copies it on the stack, which can take a long time; boxed,
only the pointer is copied and the data stays put on the heap. The third is a
_trait object_, covered in [“Using Trait Objects to Abstract over Shared
Behavior”][trait-objects]<!-- ignore -->, where this material is used again.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-store-data-on-the-heap"></a>

### Storing Data on the Heap

<Listing number="15-1" file-name="src/main.rs" caption="Storing an `i32` value on the heap using a box">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-01/src/main.rs}}
```

</Listing>

This prints `b = 5`. The boxed data is used much as if it were on the stack.
Like any owned value, when `b` goes out of scope, **both** the box (on the
stack) and the data it points to (on the heap) are deallocated. A lone boxed
`i32` is rarely useful, since the stack is the right place for such values.
Boxes matter for types that couldn’t be defined without them.

### Enabling Recursive Types with Boxes

A value of a _recursive type_ contains another value of the same type. Rust
needs every type’s size at compile time, and nesting could in theory go on
forever. A box has a known size, so putting one in the recursive definition
solves this. In C++ terms, a `struct Node { int v; Node next; };` is likewise
an incomplete type; you need `std::unique_ptr<Node>`.

The example is the cons list, a data type common in functional languages. Apart
from the recursion it is simple, so the ideas carry over to more complex
recursive types.

<!-- Old headings. Do not remove or links may break. -->

<a id="more-information-about-the-cons-list"></a>

#### Understanding the Cons List

A _cons list_ is Lisp’s linked list, built from nested pairs. The name comes
from Lisp’s `cons` (short for _construct function_), which builds a new pair
from its two arguments. Calling `cons` on a value and another pair builds a list
of recursive pairs. In pseudocode, the list `1, 2, 3`:

```text
(1, (2, (3, Nil)))
```

Each item holds a value and the next item. The last item holds only `Nil`, the
canonical name for the recursion’s base case. This is **not** the null/nil of
Chapter 6, an invalid or absent value. Cons lists are rarely used in Rust, where
`Vec<T>` is usually better, but they show recursive types without distraction.
This first attempt doesn’t compile, because `List` has no known size:

<Listing number="15-2" file-name="src/main.rs" caption="The first attempt at defining an enum to represent a cons list data structure of `i32` values">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-02/src/main.rs:here}}
```

</Listing>

> Note: This list holds only `i32` values for simplicity. With generics (Chapter
> 10) it could hold values of any type.

<Listing number="15-3" file-name="src/main.rs" caption="Using the `List` enum to store the list `1, 2, 3`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-03/src/main.rs:here}}
```

</Listing>

`Cons(1, Cons(2, Cons(3, Nil)))`: `Nil` is the non-recursive variant that ends
the list.

<Listing number="15-4" caption="The error we get when attempting to define a recursive enum">

```console
{{#include ../listings/ch15-smart-pointers/listing-15-03/output.txt}}
```

</Listing>

The type “has infinite size”, because the variant holds a `List` **directly**,
so Rust can’t work out how much space to store one. To see why, look at how a
non-recursive type is sized.

#### Computing the Size of a Non-Recursive Type

`Message` from Listing 6-2:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

Rust checks each variant: `Quit` needs no space, `Move` needs two `i32`s, and so
on. Only one variant is used at a time, so a `Message` needs the space of its
largest variant (plus a discriminant; it’s a tagged union). For `List`, `Cons`
needs an `i32` plus a `List`. Sizing that `List` means looking at its variants
again, starting with `Cons`, and so on forever:

<img alt="An infinite Cons list: a rectangle labeled 'Cons' split into two smaller rectangles. The first smaller rectangle holds the label 'i32', and the second smaller rectangle holds the label 'Cons' and a smaller version of the outer 'Cons' rectangle. The 'Cons' rectangles continue to hold smaller and smaller versions of themselves until the smallest comfortably sized rectangle holds an infinity symbol, indicating that this repetition goes on forever." src="img/trpl15-01.svg" class="center" style="width: 50%;" />

<span class="caption">Figure 15-1: An infinite `List` consisting of infinite
`Cons` variants</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-get-a-recursive-type-with-a-known-size"></a>

#### Getting a Recursive Type with a Known Size

The compiler suggests:

<!-- manual-regeneration
after doing automatic regeneration, look at listings/ch15-smart-pointers/listing-15-03/output.txt and copy the relevant line
-->

```text
help: insert some indirection (e.g., a `Box`, `Rc`, or `&`) to break the cycle
  |
2 |     Cons(i32, Box<List>),
  |               ++++    +
```

_Indirection_ means storing a pointer to the value instead of the value itself.
A pointer’s size doesn’t depend on what it points to, so `Box<List>` has a
known size. The next `List` lives on the heap, not inside `Cons`. Conceptually
it is still lists holding lists, but the items now sit next to each other
rather than inside each other.

<Listing number="15-5" file-name="src/main.rs" caption="The definition of `List` that uses `Box<T>` in order to have a known size">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-05/src/main.rs}}
```

</Listing>

`Cons` needs an `i32` plus a box’s pointer, and `Nil` stores nothing, so it
needs less space on the stack than `Cons`. Any `List` therefore has a finite
size: the box breaks the infinite recursive chain.

<img alt="A rectangle labeled 'Cons' split into two smaller rectangles. The first smaller rectangle holds the label 'i32', and the second smaller rectangle holds the label 'Box' with one inner rectangle that contains the label 'usize', representing the finite size of the box's pointer." src="img/trpl15-02.svg" class="center" />

<span class="caption">Figure 15-2: A `List` that is not infinitely sized,
because `Cons` holds a `Box`</span>

Boxes provide only indirection and heap allocation, with none of the special
capabilities of the other smart pointers and none of their overhead. That makes
them the right choice when indirection is all you need, as here. More box uses
come in Chapter 18.

`Box<T>` is a smart pointer because it implements:

- `Deref`, so a `Box<T>` can be treated like a reference;
- `Drop`, so the heap data is freed when the box goes out of scope.

Both traits matter even more for the other smart pointers in this chapter, so
they come next.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
