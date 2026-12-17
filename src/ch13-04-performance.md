<!-- Old headings. Do not remove or links may break. -->

<a id="comparing-performance-loops-vs-iterators"></a>

## Performance in Loops vs. Iterators

A benchmark: load all of _The Adventures of Sherlock Holmes_ (Arthur Conan
Doyle) into a `String` and search it for _the_, once with the `for`-loop
`search` and once with the iterator version:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

They are about the same. This gives a general sense of the comparison, not a
proof of equivalence, so the benchmark code isn’t shown. A thorough benchmark
would vary text sizes, query words and lengths, and more.

The point: iterators, though high level, compile to roughly the same code you
would write by hand. They are a _zero-cost abstraction_, meaning the abstraction
adds no runtime overhead. Compare Bjarne Stroustrup’s definition of
zero-overhead in “Foundations of C++” (ETAPS 2012 keynote):

> In general, C++ implementations obey the zero-overhead principle: What you
> don’t use, you don’t pay for. And further: What you do use, you couldn’t hand
> code any better.

Iterator code often compiles to the same assembly as a hand-written loop.
Closures are monomorphized and inlined, and optimizations such as loop
unrolling and eliminating bounds checks on array access apply. So use iterators
and closures freely: they look high level but carry no runtime penalty.

## Summary

Closures and iterators, inspired by functional languages, let Rust express
high-level ideas at low-level performance. Their implementation doesn’t affect
runtime performance, which is part of Rust’s goal of zero-cost abstractions.
Next: more Cargo features, for sharing the project.
