# Enums and Pattern Matching

_Enums_ (enumerations) define a type by listing its possible _variants_. Rust
enums can carry data per variant. They are tagged unions, closer to
`std::variant` or a Kotlin `sealed class` hierarchy than to a C++ `enum`. This
chapter covers defining enums, the `Option` enum (something or nothing),
pattern matching with `match`, and the `if let` and `let...else` idioms.
