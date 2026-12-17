# Patterns and Matching

Patterns are a special syntax for matching against the structure of types,
both simple and complex. With `match` and other constructs, they give more
control over control flow. A pattern is some combination of:

- Literals
- Destructured arrays, enums, structs, or tuples
- Variables
- Wildcards
- Placeholders

Examples: `x`, `(a, 3)`, `Some(Color::Red)`. A pattern describes the shape of
data. A value is matched against it: if it fits, the named pieces can be used
in the associated code (as in Chapter 6’s coin-sorting `match`); if not, that
code doesn’t run. Think of Kotlin destructuring plus `when` with smart casts, or
C++ structured bindings, but far more general and checked for exhaustiveness.

This chapter is a reference on patterns: where they can be used, refutable vs.
irrefutable patterns, and all the pattern syntax.
