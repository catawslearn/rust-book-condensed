# Fearless Concurrency

Safe, efficient concurrency is another major goal of Rust. _Concurrent
programming_ means parts of a program execute independently. _Parallel
programming_ means parts execute at the same time. Both matter more as machines
gain processors, and both have historically been difficult and error-prone.

The Rust team first saw memory safety and concurrency as separate problems
needing separate solutions. It turned out that **ownership and the type system
solve many of both**. Many concurrency errors are compile-time errors in Rust:
incorrect code won’t compile and comes with an explanation, so you don’t have to
reproduce the exact conditions of a runtime bug, and you fix problems while
writing the code rather than after it ships. This is _fearless concurrency_:
code without subtle bugs that is easy to refactor without introducing new ones.
Data races in particular are impossible in safe Rust. Deadlocks and logic races
are still possible.

> Note: For simplicity, this chapter says _concurrent_ where it means
> _concurrent and/or parallel_. The next chapter, where the difference matters
> more, is more precise.

Many languages offer a single approach to concurrency. Erlang, for example,
has elegant message passing but only obscure ways to share state between
threads. Supporting a subset of solutions is reasonable for higher-level
languages, which trade control for abstraction. A low-level language is expected
to allow the best-performing solution in any situation, with fewer abstractions
over the hardware, so Rust offers several tools:

- How to create threads to run multiple pieces of code at the same time
- _Message-passing_ concurrency, where channels send messages between threads
- _Shared-state_ concurrency, where multiple threads have access to some piece
  of data
- The `Sync` and `Send` traits, which extend Rust’s concurrency guarantees to
  user-defined types as well as types provided by the standard library
