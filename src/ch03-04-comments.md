## Comments

The idiomatic comment is `//` to end of line. Multi-line comments repeat `//` on
every line:

```rust
// hello, world
```

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

A comment can go at the end of a line of code:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

More often it goes on its own line above the code:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Documentation comments are covered in [“Publishing a Crate to
Crates.io”][publishing]<!-- ignore -->.

[publishing]: ch14-02-publishing-to-crates-io.html
