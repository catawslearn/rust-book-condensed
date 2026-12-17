<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

## Defining Shared Behavior with Traits

A _trait_ defines functionality a type has and can share with other types.
_Trait bounds_ restrict a generic type to types with certain behavior.

> Note: Traits are similar to _interfaces_, with some differences. Unlike a
> Kotlin interface, a trait is implemented in a separate `impl` block rather
> than in the type’s declaration, so you can implement your trait for types you
> didn’t write, within the orphan rule below. Used as generic bounds, traits
> are checked at compile time and dispatched statically, like C++20 concepts.
> Dynamic dispatch (`dyn Trait`) comes in Chapter 18.

### Defining a Trait

A trait groups the method signatures needed for some purpose. Example: a library
crate `aggregator` with a `NewsArticle` (a story filed from a location) and a
`SocialPost` (at most 280 characters, plus metadata saying whether it’s a new
post, a repost, or a reply). Both should provide a summary via `summarize`:

<Listing number="10-12" file-name="src/lib.rs" caption="A `Summary` trait that consists of the behavior provided by a `summarize` method">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

- `pub trait` so that dependent crates can use it too.
- Each signature ends in `;` instead of a body. Every implementing type must
  provide a body with exactly this signature, enforced by the compiler.
- A trait can contain any number of method signatures, one per line, each
  ending in `;`.

### Implementing a Trait on a Type

`NewsArticle` summarizes as headline, author, and location. `SocialPost`
summarizes as username plus the whole text, which is already at most 280
characters:

<Listing number="10-13" file-name="src/lib.rs" caption="Implementing the `Summary` trait on the `NewsArticle` and `SocialPost` types">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

The syntax is `impl Trait for Type { … }` with full method bodies. Callers use
trait methods like regular methods, but **the trait must be in scope** as well
as the type:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

This prints `1 new post: horse_ebooks: of course, as you probably already know,
people`.

Other crates can also implement `Summary` on their own types. **Orphan rule**:
you can implement a trait on a type only if the trait or the type (or both) is
local to your crate.

- Allowed in `aggregator`: `Display` (external) on `SocialPost` (local), and
  `Summary` (local) on `Vec<T>` (external).
- Not allowed: `Display` on `Vec<T>`, since both come from the standard
  library.

This is part of _coherence_. The orphan rule is so named because the parent
type isn’t present. Without it, two crates could implement the same trait for
the same type, Rust couldn’t pick one, and other people’s code could break
yours and vice versa.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

### Using Default Implementations

Trait methods can have default bodies, which implementors keep or override:

<Listing number="10-14" file-name="src/lib.rs" caption="Defining a `Summary` trait with a default implementation of the `summarize` method">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

An empty `impl Summary for NewsArticle {}` uses the default:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

This prints `New article available! (Read more...)`. `SocialPost`’s
implementation from Listing 10-13 needs no change, because overriding a default
uses the same syntax as implementing a required method.

Defaults can call other trait methods, including ones without defaults. So a
trait can provide a lot of functionality while requiring only a small part from
implementors (a template method, in effect):

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Implementors only define `summarize_author`:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

This prints `1 new post: (Read more from @horse_ebooks...)`.

**An overriding implementation can’t call the default implementation of the
same method.** There is no `super.method()` as in Kotlin.

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

### Using Traits as Parameters

`impl Trait` in parameter position accepts any type that implements the trait:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

The body can call any `Summary` method on `item`. Passing a `NewsArticle` or
`SocialPost` works. Passing a `String` or an `i32` doesn’t compile.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Trait Bound Syntax

`impl Trait` is sugar for a _trait bound_ on a generic parameter:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

`impl Trait` is concise for simple cases, and the bound syntax expresses more.
With `impl Trait`, two parameters may be **different** types:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

To force the **same** type, you need a named parameter:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

#### Multiple Trait Bounds with the `+` Syntax

To require both `Summary` and `Display` (so the body can also format `item`
with `{}`):

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

#### Clearer Trait Bounds with `where` Clauses

Many bounds clutter the signature. Instead of:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

move them into a `where` clause after the signature, which keeps the name,
parameters, and return type together:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

### Returning Types That Implement Traits

`impl Trait` in **return** position means “some concrete type that implements
the trait”, unnamed for the caller (an opaque type, like a C++ `auto` return
that the caller can only use through the trait):

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

It returns a `SocialPost`, but callers don’t know that. This matters most for
closures and iterators (Chapter 13), whose types are known only to the compiler
or are very long to write: `-> impl Iterator<Item = …>`.

**It must be a single concrete type.** Returning either a `NewsArticle` or a
`SocialPost` doesn’t compile, because of how `impl Trait` is implemented in the
compiler:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

For that you need trait objects (see [“Using Trait Objects to Abstract over
Shared Behavior”][trait-objects]<!-- ignore -->).

### Using Trait Bounds to Conditionally Implement Methods

An `impl` block with bounds adds methods only for the type arguments that
satisfy them. `Pair<T>` always has `new` (`Self` is `Pair<T>`; see [“Method
Syntax”][methods]<!-- ignore -->). It has `cmp_display` only if
`T: PartialOrd + Display`:

<Listing number="10-15" file-name="src/lib.rs" caption="Conditionally implementing methods on a generic type depending on trait bounds">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

_Blanket implementations_ implement a trait for **every type** that satisfies a
bound. They are used throughout the standard library. For example, `ToString`
is implemented for every type that implements `Display`:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

So any `Display` type has `to_string()`:

```rust
let s = 3.to_string();
```

Blanket implementations are listed under “Implementors” in a trait’s docs.

Trait bounds let the compiler check that every concrete type used provides the
required behavior. Errors that a dynamic language reports at runtime (method not
found) become compile-time errors, and there are no runtime checks, so
performance doesn’t suffer for the flexibility.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax
