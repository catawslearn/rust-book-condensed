## Validating References with Lifetimes

Lifetimes are generics that make sure references stay valid as long as they’re
needed, rather than describing behavior. Every reference has a _lifetime_: the
scope in which it is valid (not covered in [“References and
Borrowing”][references-and-borrowing]<!-- ignore -->). Like types, lifetimes are
usually inferred. You annotate them only when references’ lifetimes could be
related in several ways, using generic lifetime parameters, so the compiler can
guarantee the references used at runtime are valid. Most languages have nothing
like this. This chapter covers the common cases.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

### Dangling References

The main goal is to prevent dangling references, which would make a program
read data other than what it meant to:

<Listing number="10-16" caption="An attempt to use a reference whose value has gone out of scope">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

</Listing>

> Note: Listings 10-16, 10-17, and 10-23 declare variables without an initial
> value so the name exists in the outer scope. This isn’t null: using a
> variable before assigning it is a compile error.

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

`x` “does not live long enough”. It goes out of scope at the end of the inner
block (line 7), while `r`, which “lives longer”, is still used in the outer
scope. `r` would point to freed memory. The _borrow checker_ catches this.

### The Borrow Checker

The borrow checker compares scopes to decide whether every borrow is valid. Here
`r`’s lifetime is labeled `'a` and `x`’s `'b`:

<Listing number="10-17" caption="Annotations of the lifetimes of `r` and `x`, named `'a` and `'b`, respectively">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

`r` has lifetime `'a` but refers to memory with the shorter lifetime `'b`. The
thing referred to doesn’t live as long as the reference, so the program is
rejected. Fixed, with the data outliving the reference:

<Listing number="10-18" caption="A valid reference because the data has a longer lifetime than the reference">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

### Generic Lifetimes in Functions

Goal: `longest` returns the longer of two string slices, so this prints `The
longest string is abcd`. It takes slices (references) because it shouldn’t take
ownership; see [“String Slices as
Parameters”][string-slices-as-parameters]<!-- ignore -->.

<Listing number="10-19" file-name="src/main.rs" caption="A `main` function that calls the `longest` function to find the longer of two string slices">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

<Listing number="10-20" file-name="src/main.rs" caption="An implementation of the `longest` function that returns the longer of two string slices but does not yet compile">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

The return type needs a generic lifetime parameter. Rust can’t tell whether the
result borrows from `x` or `y`, and neither can we, since it depends on which
branch runs. The concrete lifetimes of the arguments aren’t known when the
function is defined either, so the borrow checker can’t compare scopes as in
Listings 10-17 and 10-18. Lifetime parameters spell out the relationship.

### Lifetime Annotation Syntax

Annotations **don’t change how long anything lives**. They describe how the
lifetimes of several references relate, so that a function can accept
references with any lifetime, just as a generic type parameter accepts any type.
Names start with an apostrophe and are short and lowercase, usually `'a`. They
go after the `&`, followed by a space:

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

A single annotation means little on its own. Annotations relate references to
each other.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

### In Function Signatures

Declare lifetime parameters in `<>` after the function name, like type
parameters. The constraint to express is that the returned reference is valid
as long as **both** parameters are valid:

<Listing number="10-21" file-name="src/main.rs" caption="The `longest` function definition specifying that all the references in the signature must have the same lifetime `'a`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

This compiles and works with Listing 10-19. It reads: for some lifetime `'a`,
both arguments live at least as long as `'a`, and so does the result. In
practice the result’s lifetime is the **smaller** of the arguments’ lifetimes.

- Nothing’s lifetime changes. The borrow checker rejects callers that violate
  the constraint. `longest` doesn’t need to know how long `x` and `y` live, only
  that some scope can be substituted for `'a`.
- Annotations go in the **signature**, not the body. They are part of the
  function’s contract, like its types. That keeps the analysis simpler and the
  errors precise: they point at the call or annotation at fault, rather than at
  a use many steps away, as more inference would.
- At a call site, `'a` becomes the overlap of `x`’s and `y`’s scopes, which is
  the smaller one, and the result is valid for that long.

With different concrete lifetimes:

<Listing number="10-22" file-name="src/main.rs" caption="Using the `longest` function with references to `String` values that have different concrete lifetimes">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

`string1` lives until the end of the outer scope and `string2` until the end of
the inner one. `result` is used inside the inner scope, so it compiles and
prints `The longest string is long string is long`. Now `result` is used after
the inner scope ends:

<Listing number="10-23" file-name="src/main.rs" caption="Attempting to use `result` after `string2` has gone out of scope">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

For `result` to be valid at the `println!`, `string2` would have to live to the
end of the outer scope. We can see that `result` actually points to `string1`,
which is still alive, but the signature says the result lives only as long as
the shorter argument, so the borrow checker rejects it as possibly invalid. The
checker reasons from signatures, not from runtime values. Try other
combinations and predict the result before compiling.

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

### Relationships

What to annotate depends on what the function does. If `longest` always
returned `x`, then `y` needs no lifetime, because it has no relationship to
`x` or the result:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

**A returned reference’s lifetime must match the lifetime of one of the
parameters.** Otherwise it would refer to a value created inside the function,
which dangles once the function returns. No annotation can fix that:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

`result` is cleaned up at the end of `longest`. The fix is to return an owned
value (`String`) so the caller becomes responsible for it. In short, lifetime
syntax connects the lifetimes of parameters and return values. With those
connections, Rust can allow memory-safe operations and reject dangling pointers
and other memory-safety violations.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

### In Struct Definitions

A struct can hold references, but each one needs a lifetime annotation:

<Listing number="10-24" file-name="src/main.rs" caption="A struct that holds a reference, requiring a lifetime annotation">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

Declare the lifetime after the struct name, as with type parameters.
`ImportantExcerpt<'a>` means **an instance can’t outlive the reference in its
`part` field**. Here `novel` exists before the excerpt is created and outlives
it, so the code is valid.

### Lifetime Elision

Listing 4-9 compiled without annotations even though its parameter and return
type are references:

<Listing number="10-25" file-name="src/lib.rs" caption="A function we defined in Listing 4-9 that compiled without lifetime annotations, even though the parameter and return type are references">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

Before Rust 1.0, every reference needed an explicit lifetime, so this would
have been written:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Common, deterministic patterns were then built into the compiler, and more may
be added later, requiring even fewer annotations. These are the _lifetime
elision rules_. They aren’t rules for you to follow: if your code fits them, the
compiler fills in the lifetimes. They are not full inference. If ambiguity
remains after applying them, the compiler reports an error instead of guessing.

Lifetimes on parameters are _input lifetimes_, and lifetimes on return values
are _output lifetimes_. The three rules apply to `fn` definitions and `impl`
blocks. If references remain unresolved after all three, it’s an error.

1. **(Inputs)** Each reference parameter gets its own lifetime parameter:
   `fn foo<'a>(x: &'a i32)`, `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`, and so
   on.
2. **(Outputs)** If there is exactly one input lifetime, it is assigned to all
   output lifetimes: `fn foo<'a>(x: &'a i32) -> &'a i32`.
3. **(Outputs)** If there are several input lifetimes but one of them is
   `&self` or `&mut self` (a method), `self`’s lifetime is assigned to all
   output lifetimes. This makes methods much easier to read and write.

Applied to `first_word`, starting from:

```rust,ignore
fn first_word(s: &str) -> &str {
```

Rule 1:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

Rule 2 (exactly one input), and everything is resolved:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Applied to `longest`:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

Rule 1 gives two input lifetimes:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

Rule 2 doesn’t apply (two inputs), and rule 3 doesn’t apply (no `self`). The
output lifetime is unresolved, hence the error in Listing 10-20.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

### In Method Definitions

The syntax matches generic type parameters (Listing 10-11). Lifetimes of
**struct fields** are part of the struct’s type, so they are always declared
after `impl` and used after the type name. In method signatures, references may
be tied to those field lifetimes or be independent, and elision often makes
annotations unnecessary. Using `ImportantExcerpt` from Listing 10-24:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

`impl<'a> … ImportantExcerpt<'a>` is required. The `&self` lifetime is elided
by rule 1, and the return type `i32` isn’t a reference.

Rule 3 in action:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

Rule 1 gives `&self` and `announcement` separate lifetimes. Because one of them
is `&self`, rule 3 gives the return value `self`’s lifetime.

### The Static Lifetime

`'static` means the reference _can_ live for the entire program. All string
literals have it, because their text is stored in the binary, which is always
available:

```rust
let s: &'static str = "I have a static lifetime.";
```

Compiler errors sometimes suggest `'static`. Before following that advice, ask
whether the reference really lives for the whole program, and whether you want
it to. Usually the real problem is a dangling reference or a lifetime mismatch,
and that is what you should fix.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

## Generic Type Parameters, Trait Bounds, and Lifetimes

All three in one function:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

This is `longest` plus a parameter `ann: T` where `T: Display` (so it can be
printed with `{}`). Lifetimes are generics, so `'a` and `T` are declared in the
same angle-bracket list.

## Summary

Type parameters let code work on many types. Traits and bounds guarantee the
behavior generic code needs. Lifetime annotations guarantee the flexible code
has no dangling references. All of this is checked at compile time with no
runtime cost. Trait objects come in Chapter 18. For advanced lifetime
scenarios, see the [Rust Reference][reference]. Next: testing.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slices-as-parameters
[reference]: ../reference/trait-bounds.html
