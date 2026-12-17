# Error Handling

Rust often makes you acknowledge that an error is possible, and handle it,
before the code compiles. Errors come in two categories:

- _Recoverable errors_ (for example, file not found): report the problem to the
  user or retry.
- _Unrecoverable errors_: always symptoms of bugs (for example, indexing past
  the end of an array). Stop immediately.

Most languages handle both with exceptions. **Rust has no exceptions.** It has
`Result<T, E>` for recoverable errors (a return value, like Kotlin’s `Result`
or C++23 `std::expected`) and the `panic!` macro for unrecoverable ones. This
chapter covers `panic!`, then `Result`, then how to decide between them.
