## Extending Cargo with Custom Commands

Any binary in `$PATH` named `cargo-something` can be run as `cargo something`,
so you can add subcommands without modifying Cargo (as with `git-foo` and
`git foo`). Such commands also appear in `cargo --list`. Combined with
`cargo install`, this lets you install extensions and use them like built-in
Cargo tools.

## Summary

Cargo and [crates.io](https://crates.io/)<!-- ignore --> make the Rust
ecosystem useful for many tasks. The standard library is small and stable,
while crates are easy to share, use, and improve on a timeline separate from the
language’s. Publish code you find useful; others probably will too.
