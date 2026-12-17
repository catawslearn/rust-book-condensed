# The Rust Programming Language — Condensed (Unofficial)

Read online: https://catawslearn.github.io/rust-book-condensed/

An unofficial, condensed adaptation of
[_The Rust Programming Language_](https://doc.rust-lang.org/stable/book/)
by Steve Klabnik, Carol Nichols, and Chris Krycho, with contributions from the
Rust Community. It is written for readers who already know C++ and Kotlin. It
is **not** affiliated with or endorsed by the Rust Project or the original
authors.

## What changed

- Based on [rust-lang/book](https://github.com/rust-lang/book) at commit
  `1500248d8f230566e4ec9f27fcbb8fe9e2898ab1` (the version shipped with Rust
  1.100.1).
- The prose of every file under `src/` has been rewritten and shortened.
  Filler is removed, familiar concepts are explained by C++/Kotlin analogy,
  and a few notes are added or corrected for current Rust.
- Chapters, sections, headings (and their anchors), code listings, and compiler
  output are unchanged. `listings/`, `packages/`, and `theme/` are as upstream.
- `book.toml`, the title page, and the foreword are relabelled as an
  unofficial condensed edition.

## Building

Requires Rust and [mdBook](https://github.com/rust-lang/mdBook) 0.5.x:

```console
$ mdbook build
```

The output goes to `book/`. The book’s preprocessors in
`packages/mdbook-trpl` are built automatically with `cargo run` on the first
build.

## License

Like the original, this modified version is dual-licensed under the
[MIT license](LICENSE-MIT) and the [Apache License, Version 2.0](LICENSE-APACHE);
see [COPYRIGHT](COPYRIGHT).
