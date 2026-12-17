# Functional Language Features: Iterators and Closures

Rust borrows a lot from _functional programming_: using functions as values,
passing them as arguments, returning them from functions, storing them in
variables for later execution, and so on. Pattern matching and enums already
showed that influence. This chapter covers:

- _Closures_, a function-like construct you can store in a variable
- _Iterators_, a way of processing a series of elements
- How to use closures and iterators to improve the I/O project in Chapter 12
- The performance of closures and iterators (spoiler alert: They’re faster than
  you might think!)

Mastering both is essential for fast, idiomatic Rust. If you know C++ lambdas
and ranges or Kotlin lambdas and `Sequence`, the ideas map closely. The
differences are in capture rules, ownership, and the `Fn*` traits.
