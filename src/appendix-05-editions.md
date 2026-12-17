## Appendix E: Editions

This explains the `edition` metadata that `cargo new` puts in _Cargo.toml_
(Chapter 1).

- Rust and its compiler **release every six weeks**, a steady stream of small
  updates rather than rarer large ones as in many languages. The small changes
  add up, but from one release to the next it is hard to look back and say,
  “Wow, between Rust 1.10 and Rust 1.31, Rust has changed a lot!”
- **About every three years** there is a new **edition**. It bundles the
  features that have landed into a clear package with fully updated
  documentation and tooling, and it ships as part of the usual six-week release
  process. Editions serve different people differently:
  - For active Rust users, a new edition brings together incremental changes
    into an easy-to-understand package.
  - For non-users, a new edition signals that some major advancements have
    landed, which might make Rust worth another look.
  - For those developing Rust, a new edition provides a rallying point for the
    project as a whole.
- Four editions exist at the time of writing: **2015, 2018, 2021, and 2024**.
  This book uses Rust 2024 idioms.
- The **`edition` key** in _Cargo.toml_ tells the compiler which edition to use
  for your code. **If it is missing, the edition is `2015`**, for backward
  compatibility.
- Each project can opt in to an edition other than 2015. Editions may contain
  **incompatible changes**, such as a new keyword that conflicts with
  identifiers in existing code. Unless you opt in, your code **keeps compiling**
  as you upgrade the compiler.
- **Every compiler supports every edition that existed before its release, and
  can link crates of any supported editions together.** Editions only affect
  how the compiler initially parses code (unlike `-std=c++17` vs. `-std=c++20`,
  mixing is always fine). A 2015 project can use a 2018 dependency, and the
  reverse works too.
- **Most features are available in all editions**, and every edition keeps
  getting improvements in new stable releases. Some features, mostly those
  involving new keywords, exist only in later editions, and using them requires
  switching editions.

For details, see [_The Rust Edition Guide_][edition-guide], a complete book
listing the differences between editions and explaining how to upgrade code to
a new edition automatically with `cargo fix`.

[edition-guide]: https://doc.rust-lang.org/stable/edition-guide
