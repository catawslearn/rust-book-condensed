## Implementing an Object-Oriented Design Pattern

In the _state pattern_ (an OO design pattern), a value has a set of internal
states, each represented by a _state object_, and its behavior changes with the
state. The example is a blog post whose state field holds one of “draft,”
“review,” or “published.”

- The state objects share functionality. In Rust that means structs and traits,
  not objects and inheritance.
- Each state object is responsible for its own behavior and for deciding when
  to change into another state.
- The value holding the state knows nothing about the states’ behavior or about
  when transitions happen.
- **Benefit**: when business requirements change, the value holding the state
  and the code using it stay the same. Only a state object changes, or new
  state objects are added.

There are two implementations: a traditional OO one, then one more natural to
Rust. The workflow:

1. A blog post starts as an empty draft.
1. When the draft is done, a review of the post is requested.
1. When the post is approved, it gets published.
1. Only published blog posts return content to print so that unapproved posts
   can’t accidentally be published.

Any other change has no effect. For example, approving a draft before a review
has been requested leaves it an unpublished draft.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

### Attempting Traditional Object-Oriented Style

There are endless ways to structure a solution, each with trade-offs. This
first version is traditional OO style. It works in Rust but doesn’t use some of
Rust’s strengths. A second version still uses the pattern but is structured in
a way OO programmers may find less familiar. Desired usage of the library crate
`blog` (it doesn’t compile yet because `blog` doesn’t exist):

<Listing number="18-11" file-name="src/main.rs" caption="Code that demonstrates the desired behavior we want our `blog` crate to have">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

- `Post::new` creates a draft, and text can be added to it. Before approval,
  `content` returns nothing because the post is still a draft. The `assert_eq!`s
  are there for demonstration; a good unit test would assert that a draft
  returns an empty string from `content`, but this example has no tests.
- After a review is requested, `content` still returns an empty string. After
  approval the post is published and `content` returns its text.
- Users interact only with `Post`. It holds one of three state objects (draft,
  review, or published) and manages transitions **internally**, in response to
  the methods users call. Users don’t manage state changes directly and can’t
  get them wrong, for example by publishing before review.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

#### Defining `Post` and Creating a New Instance

A public `Post` holds content and has a public `new` function. A private `State`
trait defines the behavior every state object must have. `Post` keeps a
`Box<dyn State>` trait object in an `Option<T>`, in a private field `state`. The
reason for the `Option` comes shortly.

<Listing number="18-12" file-name="src/lib.rs" caption="Definition of a `Post` struct and a `new` function that creates a new `Post` instance, a `State` trait, and a `Draft` struct">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

- The state objects `Draft`, `PendingReview`, and `Published` will all implement
  `State`. For now the trait has no methods, and only `Draft` is defined, since
  every post starts there.
- `new` sets `state` to `Some(Box::new(Draft {}))` and `content` to an empty
  `String`. Because `state` is private, **a `Post` can’t be created in any other
  state**.

#### Storing the Text of the Post Content

`add_text(&str)` is a method rather than a `pub content` field, so that how
`content` is read can be controlled later:

<Listing number="18-13" file-name="src/lib.rs" caption="Implementing the `add_text` method to add text to a post’s `content`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

It takes `&mut self` because it changes the `Post`, and it calls `push_str` on
`content`. Its behavior doesn’t depend on the state, so it isn’t part of the
state pattern and never touches the `state` field, but it is still behavior the
API needs.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

#### Ensuring That the Content of a Draft Post Is Empty

A draft’s `content` must return an empty string slice even after `add_text`
(the first `assert_eq!` in Listing 18-11). For now posts can only be drafts, so
the simplest thing that works is a placeholder that always returns `""`, to be
changed once publishing exists:

<Listing number="18-14" file-name="src/lib.rs" caption="Adding a placeholder implementation for the `content` method on `Post` that always returns an empty string slice">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

Listing 18-11 now works through the first `assert_eq!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

#### Requesting a Review, Which Changes the Post’s State

Requesting a review should change the state from `Draft` to `PendingReview`:

<Listing number="18-15" file-name="src/lib.rs" caption="Implementing `request_review` methods on `Post` and the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

- The public `Post::request_review(&mut self)` calls an internal
  `request_review` on the current state, which **consumes** the state and
  returns a new one.
- `State::request_review` is now required for every implementor. Its receiver
  is **`self: Box<Self>`**, not `self`, `&self`, or `&mut self`. That makes the
  method valid only when called on a `Box` holding the type. It takes ownership
  of the `Box<Self>`, invalidating the old state so it can turn into a new one.
- Consuming the old state requires owning it, which is why `state` is an
  `Option`. `self.state.take()` moves the `Some` value out and leaves `None`,
  because Rust doesn’t allow unpopulated struct fields. The state is moved out
  of `Post`, not borrowed, and then `state` is set to the result.
  `self.state = self.state.request_review();` wouldn’t work because it can’t
  take ownership out of `&mut self`. Briefly setting `None` also guarantees
  that `Post` can’t use the old state after it has been transformed. This is
  Rust’s version of `std::exchange`, or of moving out of a field and leaving a
  valid placeholder.
- `Draft::request_review` returns a new boxed `PendingReview`, the state of a
  post awaiting review. `PendingReview::request_review` returns `self`
  unchanged: requesting a review again leaves the post in `PendingReview`.

The benefit is already visible: `Post::request_review` is the same whatever the
state, and **each state is responsible for its own rules**. `content` is left
alone and still returns `""`, which is also the right behavior for
`PendingReview`. Listing 18-11 now works through the second `assert_eq!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

#### Adding `approve` to Change `content`'s Behavior

`approve` works like `request_review`: it sets `state` to whatever the current
state says it should become when approved:

<Listing number="18-16" file-name="src/lib.rs" caption="Implementing the `approve` method on `Post` and the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

`approve` is added to `State`, along with a new `Published` state.

- `Draft::approve` returns `self`, so it has no effect.
- `PendingReview::approve` returns a new boxed `Published`.
- `Published` returns `self` from both `request_review` and `approve`, since
  the post stays published.

`content` must now depend on the state, so `Post` delegates to a `content`
method on its state:

<Listing number="18-17" file-name="src/lib.rs" caption="Updating the `content` method on `Post` to delegate to a `content` method on `State`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

- To keep all the rules inside the `State` implementors, `content` is called on
  the value in `state` with the post (`self`) as an argument, and its result is
  returned.
- **`as_ref()`** gives a reference to the value inside the `Option` instead of
  ownership: `Option<Box<dyn State>>` becomes `Option<&Box<dyn State>>`. Without
  it you get an error, because `state` can’t be moved out of the borrowed
  `&self`.
- **`unwrap()`** never panics, because the `Post` methods guarantee that
  `state` is `Some` whenever they finish. This is a case from [“When You Have
  More Information Than the Compiler”][more-info-than-rustc]<!-- ignore -->:
  you know `None` is impossible even though the compiler can’t tell.
- Calling `content` on a `&Box<dyn State>` applies **deref coercion** through
  both the `&` and the `Box`, so `content` runs on the concrete type that
  implements `State`. That means `content` has to be added to the `State` trait
  definition, which is where the state-dependent logic goes:

<Listing number="18-18" file-name="src/lib.rs" caption="Adding the `content` method to the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

- A **default implementation** returns `""`, so `Draft` and `PendingReview`
  don’t implement it. `Published` overrides it to return `post.content`. That
  is convenient, but letting `State::content` determine the `Post`’s content
  blurs the line between what `State` is responsible for and what `Post` is.
- It needs **lifetime annotations** (Chapter 10): it takes a reference to a
  `post` and returns a reference to part of that `post`, so the returned
  reference’s lifetime is tied to the `post` argument.

All of Listing 18-11 now works. The workflow rules live in the state objects,
not scattered throughout `Post`.

> ### Why Not An Enum?
>
> An enum with a variant for each state is certainly possible; try it and
> compare. One disadvantage is that every place that checks the state needs a
> `match` (or similar) handling every variant, which can get more repetitive
> than the trait object version.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

#### Evaluating the State Pattern

Rust can implement the OO state pattern, encapsulating each state’s behavior.
`Post`’s methods know nothing about the different behaviors. To see everything
a published post can do, you look in one place: `impl State for Published`.
Without the pattern, `match` expressions in `Post`’s methods, or even in `main`,
would check the state and change behavior, so understanding the published
state would mean looking in several places. With it, neither `Post` nor its
users need `match`, and **adding a state means adding one struct and
implementing the trait methods in one place**.

It is easy to extend. Exercises:

- Add a `reject` method that changes the post’s state from `PendingReview` back
  to `Draft`.
- Require two calls to `approve` before the state can be changed to `Published`.
- Allow users to add text content only when a post is in the `Draft` state.
  Hint: have the state object responsible for what might change about the
  content but not responsible for modifying the `Post`.

Downsides:

- **States are coupled to each other**, because the states implement the
  transitions. Adding a `Scheduled` state between `PendingReview` and
  `Published` means changing `PendingReview` to transition to `Scheduled`.
  Avoiding that would require a different design pattern.
- **Duplicated logic.** Default implementations of `request_review` and
  `approve` on `State` that return `self` **won’t work**: when `State` is used
  as a trait object, the trait doesn’t know the concrete `self`, so the return
  type isn’t known at compile time. This is one of the dyn compatibility rules.
- `Post::request_review` and `Post::approve` are also near-duplicates: both
  `Option::take` the `state`, delegate to the wrapped value’s method of the same
  name if it is `Some`, and store the result. With many such methods, a macro
  could remove the repetition (see [“Macros”][macros]<!-- ignore -->).

Implementing the pattern exactly as OO languages define it doesn’t take full
advantage of Rust. Next, the `blog` crate is changed so that invalid states and
transitions become **compile-time errors**.

### Encoding States and Behavior as Types

This version makes different trade-offs. Instead of fully encapsulating the
states and transitions so outside code knows nothing about them, it **encodes
the states as distinct types**. The type checker then rejects using a draft
post where only published posts are allowed. This is the “typestate” pattern.
The first part of `main` from Listing 18-11:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

`Post::new` still creates a draft and `add_text` still works. But instead of
returning an empty string, a draft **has no `content` method at all**. Trying to
read a draft’s content is a compile error ("method doesn’t exist"), so
displaying draft content in production can’t happen by accident because the
code won’t compile.

<Listing number="18-19" file-name="src/lib.rs" caption="A `Post` with a `content` method and a `DraftPost` without a `content` method">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

- `Post` and `DraftPost` both have a private `content` field. There is no
  `state` field: the state is now encoded in the struct’s type. `Post` means a
  published post and has `content()`.
- `Post::new` returns a **`DraftPost`**, not a `Post`. Since `content` is
  private and no function returns a `Post` yet, **there’s no way to create a
  `Post`** at this point.
- `DraftPost` has `add_text` but no `content`. Every post starts as a draft,
  drafts can’t show their content, and any attempt to get around this is a
  compile error.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

Getting a published post must require review and approval, and a post pending
review still mustn’t show content. So `DraftPost::request_review` returns a new
`PendingReviewPost`, whose `approve` returns a `Post`:

<Listing number="18-20" file-name="src/lib.rs" caption="A `PendingReviewPost` that gets created by calling `request_review` on `DraftPost` and an `approve` method that turns a `PendingReviewPost` into a published `Post`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

- `request_review` and `approve` take **`self` by value**, consuming the
  `DraftPost` or `PendingReviewPost` and turning it into a `PendingReviewPost`
  or a `Post`. No stale `DraftPost` remains after `request_review`, and so on.
  This is what a C++ `&&`-qualified member function can only approximate:
  using the moved-from value is a compile error, not a convention.
- `PendingReviewPost` has no `content`, so reading it is a compile error, as
  with `DraftPost`.
- The only way to get a `Post` (which has `content`) is `approve` on a
  `PendingReviewPost`, and the only way to get one of those is `request_review`
  on a `DraftPost`. **The workflow is now encoded in the type system.**

`main` needs small changes. The transitions return new instances instead of
modifying the receiver, so it needs more `let post =` shadowing assignments.
The assertions that draft and pending-review content is empty are gone, and
aren’t needed: code that uses those posts’ content no longer compiles.

<Listing number="18-21" file-name="src/main.rs" caption="Modifications to `main` to use the new implementation of the blog post workflow">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

Because `main` has to reassign `post`, this is no longer quite the OO state
pattern: the transitions aren’t fully encapsulated in `Post`. In exchange,
**invalid states are impossible**, thanks to the type system and compile-time
checking. Bugs such as displaying an unpublished post’s content are caught
before production. Try the exercises above on this version (after Listing
18-21); some may already be done by its design.

Rust can implement OO design patterns, but other patterns, such as encoding
state in the type system, are also available, with different trade-offs.
Rethinking a problem to use Rust’s features can bring benefits like catching
some bugs at compile time. Because of features OO languages lack, such as
ownership, OO patterns won’t always be the best solution in Rust.

## Summary

Trait objects provide some OO features in Rust. Dynamic dispatch trades a bit
of runtime performance for flexibility, which can be used to implement OO
patterns that help maintainability. Rust also has features OO languages lack,
such as ownership, so an OO pattern isn’t always the best way to use Rust’s
strengths, though it is an option. Next: patterns, another very flexible
feature, seen briefly throughout the book but not yet in full.

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
