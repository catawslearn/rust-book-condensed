## To `panic!` or Not to `panic!`

A panic can’t be recovered from, so panicking decides **on the caller’s behalf**
that the situation is unrecoverable. Returning `Result` leaves the choice to the
caller: recover, or call `panic!` itself. So **`Result` is the default** for a
function that might fail. Panicking is more appropriate in examples, prototypes,
tests, and cases where you know more than the compiler.

### Examples, Prototype Code, and Tests

- Examples: robust error handling obscures the point. An `unwrap` is understood
  as a placeholder for real, application-specific handling.
- Prototypes: `unwrap` and `expect` defer error-handling decisions and leave
  clear markers to revisit.
- Tests: a failing call should fail the test, even if it isn’t what’s being
  tested, and a panic is how a test is marked as failed. So `unwrap` and
  `expect` are exactly right.

<!-- Old headings. Do not remove or links may break. -->

<a id="cases-in-which-you-have-more-information-than-the-compiler"></a>

### When You Have More Information Than the Compiler

If other logic guarantees `Ok` but the compiler can’t see it, you still have a
`Result` to handle, because the operation can fail in general. Use `expect` and
put the reason in the message:

```rust
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-08-unwrap-that-cant-fail/src/main.rs:here}}
```

`"127.0.0.1"` is plainly valid, but `parse` still returns a `Result`. If the
string came from a user, real handling would be needed. Stating the assumption
(“hardcoded”) in the message prompts a change if the source of the address ever
changes.

### Guidelines for Error Handling

Panic when your code could end up in a _bad state_: an assumption, guarantee,
contract, or invariant is broken (invalid, contradictory, or missing values),
**plus** one or more of:

- The bad state is something that is unexpected, as opposed to something that
  will likely happen occasionally, like a user entering data in the wrong
  format.
- Your code after this point needs to rely on not being in this bad state,
  rather than checking for the problem at every step.
- There’s not a good way to encode this information in the types you use. We’ll
  work through an example of what we mean in [“Encoding States and Behavior as
  Types”][encoding]<!-- ignore --> in Chapter 18.

More specifically:

- Nonsensical input from callers: return an error if you can, so the library
  user decides. But if continuing could be insecure or harmful, `panic!` to
  alert them to the bug in their code during development.
- External code you don’t control returns an invalid state you can’t fix:
  `panic!` is often appropriate.
- **Expected failures**, such as a parser given malformed data or an HTTP
  rate-limit status: return `Result`, because the caller must decide.
- Operations that could put users at risk if called with invalid values:
  validate first and panic if invalid. Operating on invalid data invites
  vulnerabilities. This is why out-of-bounds indexing panics in the standard
  library.
- **Contracts**: a function’s behavior is guaranteed only for inputs meeting
  certain requirements. A violation is always a caller bug that the caller
  can’t reasonably recover from at runtime; the programmer must fix the code.
  So panic, and document the contract (especially the panics) in the API docs.
  This is like C++ precondition checks, except it panics instead of being UB.

Use the type system to avoid most checks. A parameter of type `T` rather than
`Option<T>` guarantees there is _something_: one case instead of two, and
callers that pass nothing don’t compile. A `u32` can never be negative.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-custom-types-for-validation"></a>

### Custom Types for Validation

The guessing game only checked that the guess was positive, not that it was in
1..=100. The output was still correct, but it would be better to guide the user
and to treat out-of-range numbers differently from non-numbers. One way is to
parse as `i32` (allowing negatives) and check the range:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-09-guess-out-of-range/src/main.rs:here}}
```

</Listing>

After the `if … continue`, `guess` is known to be in range. But if many
functions required 1..=100, repeating the check everywhere would be tedious and
could hurt performance. Instead, make a type, in its own module, whose
constructor validates. This is the classic “parse, don’t validate” newtype:

<Listing number="9-13" caption="A `Guess` type that will only continue with values between 1 and 100" file-name="src/guessing_game.rs">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-13/src/guessing_game.rs}}
```

</Listing>

- The file needs a `mod guessing_game;` declaration in _src/lib.rs_ (not
  shown).
- `Guess::new(value: i32) -> Guess` panics if `value` is outside 1..=100.
  That is a contract violation and a caller bug. Document the possible panic in
  the public API docs (conventions in Chapter 14).
- The field `value` is **private**, so code outside the module can’t set it and
  must go through `Guess::new`. No unchecked `Guess` can exist. The public
  getter `value(&self) -> i32` gives read access.
- Functions that take or return `Guess` instead of `i32` need no checks of
  their own.

## Summary

`panic!` stops a program that is in a state it can’t handle, instead of
continuing with invalid values. `Result` uses the type system to say an
operation can fail recoverably, and makes callers handle both outcomes. Next:
generics, as used by `Option` and `Result`.

[encoding]: ch18-03-oo-design-patterns.html#encoding-states-and-behavior-as-types
