# Writing Automated Tests

Dijkstra (“The Humble Programmer”, 1972): “program testing can be a very
effective way to show the presence of bugs, but it is hopelessly inadequate for
showing their absence.” That’s no reason not to test.

_Correctness_ is the extent to which code does what we intend. The type system
and borrow checker cover a lot, for example `add_two(x: i32) -> i32` can’t be
given a `String` or an invalid reference. But they can’t check that it returns
`x + 2` rather than `x + 10` or `x - 50`. Tests do, for example by asserting
`add_two(3) == 5`, and rerunning tests after changes catches regressions.

This chapter covers the mechanics of Rust’s built-in test support (no external
framework such as GoogleTest or JUnit is needed):

- the test annotations and macros;
- default behavior and options for running tests;
- organizing tests into unit tests and integration tests.
