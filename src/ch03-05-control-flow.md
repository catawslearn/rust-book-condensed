## Control Flow

### `if` Expressions

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

The condition needs no parentheses, but the braces are mandatory. The blocks
attached to conditions are also called _arms_, as in `match` (see [“Comparing
the Guess to the Secret Number”][comparing-the-guess-to-the-secret-number]<!--
ignore -->). `else` is optional. Without it, a false condition skips the block.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

With the condition false:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

The condition **must be a `bool`**. Nothing converts to `bool` implicitly (unlike
C++ “truthy” integers and pointers, or Ruby/JavaScript):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Write the comparison explicitly:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

This prints `number was something other than zero`.

#### Handling Multiple Conditions with `else if`

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Conditions are checked in order. Only the first true branch runs; the rest
aren’t even evaluated. So 6 prints only the “divisible by 3” message, even
though 6 is also divisible by 2. For long `else if` chains, consider `match`
(Chapter 6).

#### Using `if` in a `let` Statement

`if` is an expression, so it can be the right side of a `let`. It replaces the
C++ ternary operator, as in Kotlin:

<Listing number="3-2" file-name="src/main.rs" caption="Assigning the result of an `if` expression to a variable">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

The value comes from whichever block runs, so **every arm must have the same
type**:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

A variable has exactly one type, known at compile time, so the compiler can
check every use. Types decided at runtime would make the compiler more complex
and weaken its guarantees.

### Repetition with Loops

There are three loops: `loop`, `while`, and `for`.

#### Repeating Code with `loop`

`loop` repeats forever until you stop it explicitly:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

`^C` marks where <kbd>ctrl</kbd>-<kbd>C</kbd> was pressed. Whether `again!`
prints after it depends on where the loop was when the signal arrived.

`break` exits the loop (see [“Quitting After a Correct
Guess”][quitting-after-a-correct-guess]<!-- ignore -->). `continue` skips the
rest of the current iteration.

#### Returning Values from Loops

`loop` is an expression: `break value` makes `value` the result of the loop.
This is useful for retrying an operation until it succeeds, such as checking
whether a thread has finished:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

`result` is `20` (`counter * 2` when `counter == 10`). Note the `;` after the
loop, which ends the `let` statement. `return` inside a loop exits the whole
function; `break` exits only the current loop.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Disambiguating with Loop Labels

`break` and `continue` apply to the innermost loop. A _loop label_, which starts
with a single quote (`'name: loop { … }`), lets `break 'name` or
`continue 'name` target an outer loop. Java and Kotlin have the same feature
(`outer@`).

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

The outer loop `'counting_up` counts from 0 to 2. The inner loop counts down
from 10 to 9. The unlabeled `break` exits only the inner loop. `break
'counting_up;` exits the outer one:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Streamlining Conditional Loops with while

`while cond { … }` replaces the `loop` + `if` + `else` + `break` pattern, with
less nesting:

<Listing number="3-3" file-name="src/main.rs" caption="Using a `while` loop to run code while a condition evaluates to `true`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

#### Looping Through a Collection with `for`

Index-based iteration with `while` works:

<Listing number="3-4" file-name="src/main.rs" caption="Looping through each element of a collection using a `while` loop">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

But it is error-prone and slow:

- If the array shrinks to four elements and the condition still says
  `index < 5`, the code panics.
- Every `a[index]` carries a runtime bounds check.

A `for` loop over the collection avoids both, like a C++ range-for or Kotlin
`for (x in a)`:

<Listing number="3-5" file-name="src/main.rs" caption="Looping through each element of a collection using a `for` loop">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

It gives the same output, can’t go out of bounds or skip items, needs no change
when the array size changes, and can compile to faster code with no per-iteration
bounds comparison. `for` is the most common loop in Rust. Even counted loops use
it, with a `Range` from the standard library: `start..end` yields numbers from
`start` up to but not including `end`. `rev()` reverses it:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

## Summary

Covered: variables, scalar and compound types, functions, comments, `if`, and
loops. Practice ideas: Fahrenheit/Celsius conversion, the *n*th Fibonacci
number, and printing the lyrics of “The Twelve Days of Christmas” using its
repetition. Next: ownership, a concept most languages don’t have.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
