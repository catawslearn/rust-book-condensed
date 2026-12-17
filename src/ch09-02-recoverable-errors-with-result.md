## Recoverable Errors with `Result`

Most failures can be interpreted and handled. For example, if opening a file
fails because it doesn’t exist, create it instead of terminating. `Result` (see
[“Handling Potential Failure with `Result`”][handle_failure]<!-- ignore -->):

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` is the success type, carried in `Ok`, and `E` the error type, carried in
`Err` (generics: Chapter 10). Being generic, `Result` and its methods work for
any pair of types.

<Listing number="9-3" file-name="src/main.rs" caption="Opening a file">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

`File::open` returns `Result<std::fs::File, std::io::Error>`: a file handle to
read or write, or an error such as the file not existing or permission denied.

Handle it with `match`. Like `Option`, `Result` and its variants are in the
prelude, so there’s no `Result::` prefix:

<Listing number="9-4" file-name="src/main.rs" caption="Using a `match` expression to handle the `Result` variants that might be returned">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

`Ok(file)` yields the handle, which is assigned to `greeting_file`. `Err` panics.
Without _hello.txt_:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

### Matching on Different Errors

To create the file if it’s missing and still panic on any other error (such as
no permission), nest a `match` on the error kind:

<Listing number="9-5" file-name="src/main.rs" caption="Handling different kinds of errors in different ways">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

- `io::Error` is a standard-library struct. Its method `kind()` returns an
  `io::ErrorKind`, an enum of I/O error kinds.
- On `ErrorKind::NotFound`, call `File::create`. That can fail too, so the inner
  `match` has its own error arm with a different message.
- Any other kind panics as before.

> #### Alternatives to Using `match` with `Result<T, E>`
>
> `match` is a primitive. `Result` has many methods that take closures (Chapter
> 13) and are more concise. The same logic as Listing 9-5 with
> `unwrap_or_else`, without any `match`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> After Chapter 13, look up `unwrap_or_else` and its relatives in the docs. They
> can flatten big nested `match` expressions.

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

#### Shortcuts for Panic on Error

`unwrap` is exactly the `match` of Listing 9-4: it returns the `Ok` value or
panics on `Err`:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

`expect(msg)` is the same but uses your panic message, which conveys intent and
makes the panic easier to trace:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

Production code usually prefers `expect`, with a message explaining why the
operation should always succeed, so a broken assumption is easier to debug.

### Propagating Errors

_Propagating_ an error means returning it to the caller, which may have more
context to decide what to do, instead of handling it in place. The long way:

<Listing number="9-6" file-name="src/main.rs" caption="A function that returns errors to the calling code using `match`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

- The return type is `Result<String, io::Error>`: the caller gets `Ok(username)`
  or `Err(io::Error)`. `io::Error` was chosen because both fallible calls,
  `File::open` and `read_to_string`, return it.
- If `File::open` fails, `return Err(e)` exits early with its error. Otherwise
  the handle goes into `mut username_file`.
- `read_to_string` can also fail, so a second `match` either yields
  `Ok(username)` or returns the error. No `return` is needed, because it is the
  last expression.
- The caller decides what to do with an `Err`: panic, use a default username,
  look it up elsewhere, and so on.

This pattern is so common that Rust has the `?` operator for it.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

#### The `?` Operator Shortcut

<Listing number="9-7" file-name="src/main.rs" caption="A function that returns errors to the calling code using the `?` operator">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

`expr?` on a `Result` evaluates to the value inside `Ok`. On `Err`, it
**returns the error from the enclosing function**, as if you had written
`return`. Think of explicit, typed exception propagation.

One difference from the hand-written `match`: `?` passes the error through
**`From::from`** (the `From` trait converts between types), converting it to the
error type in the function’s return type. So a function can have one error type
covering many failure causes. For example, with a custom `OurError` and
`impl From<io::Error> for OurError`, every `?` on an `io::Error` converts
automatically, with no extra code.

Calls can be chained right after `?`. Creating `username` moves to the top, and
the behavior is the same as Listings 9-6 and 9-7:

<Listing number="9-8" file-name="src/main.rs" caption="Chaining method calls after the `?` operator">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

Shortest of all, `fs::read_to_string` opens the file, creates a `String`, reads
into it, and returns it:

<Listing number="9-9" file-name="src/main.rs" caption="Using `fs::read_to_string` instead of opening and then reading the file">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

#### Where to Use the `?` Operator

`?` does an early `return`, so it only works in functions whose **return type
is compatible** with the value it’s used on. Using it in a `main` that returns
`()`:

<Listing number="9-10" file-name="src/main.rs" caption="Attempting to use the `?` in the `main` function that returns `()` won’t compile.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

`?` is allowed only in functions returning `Result`, `Option`, or another type
that implements `FromResidual`. To fix it, either change the return type, if
nothing prevents that, or handle the `Result` with `match` or a `Result`
method.

`?` on an `Option<T>` works in functions returning `Option`. `None` returns
`None` early, and `Some(v)` evaluates to `v`:

<Listing number="9-11" caption="Using the `?` operator on an `Option<T>` value">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

- `text.lines().next()?`: `lines()` iterates over lines and `next()` returns the
  first one. If `text` is empty that is `None`, so the function returns `None`.
- `.chars().last()` is the last `char` of the first line. It is an `Option`
  because the first line may be empty (`"\nhi"`).

This is like Kotlin’s `?.` chaining, but it returns from the function instead of
yielding null.

**No mixing**: `?` on a `Result` needs a function returning `Result`, and `?` on
an `Option` needs one returning `Option`. There is no automatic conversion
between them. Convert explicitly with `Result::ok` or `Option::ok_or`.

`main` is special as the program’s entry and exit point, so its return type is
restricted, but it **can return `Result<(), E>`**:

<Listing number="9-12" file-name="src/main.rs" caption="Changing `main` to return `Result<(), E>` allows the use of the `?` operator on `Result` values.">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

- `Box<dyn Error>` is a trait object (see [“Using Trait Objects to Abstract
  over Shared Behavior”][trait-objects]<!-- ignore -->). For now read it as “any
  kind of error”. `?` can return any error early here. The body only produces
  `io::Error` now, but the signature stays correct if other error types are
  added later.
- If `main` returns `Ok(())` the process exits with `0`, and on `Err` it exits
  with a nonzero code, matching the C convention.
- `main` may return any type that implements [`std::process::Termination`
  trait][termination]<!-- ignore -->, whose `report` function returns an
  `ExitCode`. See the standard library docs to implement it for your own types.

[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: ../std/process/trait.Termination.html
