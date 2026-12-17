## Publishing a Crate to Crates.io

You can publish your own packages to [crates.io](https://crates.io/)<!-- ignore
-->, the registry you have been pulling dependencies from. It distributes
source code, so it mainly hosts open source code. Rust and Cargo have features
that make published packages easier to find and use.

### Making Useful Documentation Comments

Good documentation tells users how and when to use your package, so it is worth
the time. _Documentation comments_ use `///` instead of `//`, support Markdown,
and generate HTML documentation. They go immediately before the item they
document and describe how to _use_ the public API, not how it is
_implemented_. They are like Doxygen or KDoc comments, but the tooling is
built in:

<Listing number="14-1" file-name="src/lib.rs" caption="A documentation comment for a function">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

This has a description, an `Examples` section, and example code.

- `cargo doc` runs `rustdoc` (distributed with Rust) and writes HTML to
  _target/doc_.
- `cargo doc --open` builds the docs for your crate **and all its
  dependencies** and opens them in a browser.

<img alt="Rendered HTML documentation for the `add_one` function of `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Figure 14-1: The HTML documentation for the `add_one`
function</span>

#### Commonly Used Sections

`# Examples` creates an “Examples” section in the HTML. Other common sections:

- **Panics**: These are the scenarios in which the function being documented
  could panic. Callers of the function who don’t want their programs to panic
  should make sure they don’t call the function in these situations.
- **Errors**: If the function returns a `Result`, describing the kinds of
  errors that might occur and what conditions might cause those errors to be
  returned can be helpful to callers so that they can write code to handle the
  different kinds of errors in different ways.
- **Safety**: If the function is `unsafe` to call (we discuss unsafety in
  Chapter 20), there should be a section explaining why the function is unsafe
  and covering the invariants that the function expects callers to uphold.

Most doc comments don’t need all of them. Use the list as a checklist of what
users will want to know.

#### Documentation Comments as Tests

**`cargo test` runs the code examples in doc comments as tests.** Documentation
with examples is the best kind, and examples that no longer work because the
code changed are the worst; doc tests catch that. For Listing 14-1:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

If the function or the example changes so that the example’s `assert_eq!`
panics, the doc test fails and shows that docs and code are out of sync.

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

#### Contained Item Comments

`//!` documents the item that *contains* the comment, not the item that
*follows* it. It is used at the top of the crate root (_src/lib.rs_ by
convention) or of a module, to document the crate or module as a whole:

<Listing number="14-2" file-name="src/lib.rs" caption="The documentation for the `my_crate` crate as a whole">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

No code follows the last `//!` line, because these comments document the
containing item: _src/lib.rs_, the crate root, and so the whole crate.
`cargo doc --open` shows them on the crate’s front page, above the list of
public items. They are especially useful for explaining the overall purpose of
crates and modules, so users understand the crate’s organization.

<img alt="Rendered HTML documentation with a comment for the crate as a whole" src="img/trpl14-02.png" class="center" />

<span class="caption">Figure 14-2: The rendered documentation for `my_crate`,
including the comment describing the crate as a whole</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

### Exporting a Convenient Public API

The structure of the public API matters a lot when publishing. Users know the
crate less well than you do, and a deep module hierarchy makes items hard to
find. They would also rather write `use my_crate::UsefulType;` than `use
my_crate::some_module::another_module::UsefulType;`.

You don’t have to reorganize internally. **`pub use` re-exports** an item:
_re-exporting_ takes a public item in one location and makes it public in
another, as if it were defined there. The public structure can then differ from
the private one. Example: an `art` library with a `kinds` module (enums
`PrimaryColor` and `SecondaryColor`) and a `utils` module (function `mix`):

<Listing number="14-3" file-name="src/lib.rs" caption="An `art` library with items organized into `kinds` and `utils` modules">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

<img alt="Rendered documentation for the `art` crate that lists the `kinds` and `utils` modules" src="img/trpl14-03.png" class="center" />

<span class="caption">Figure 14-3: The front page of the documentation for `art`
that lists the `kinds` and `utils` modules</span>

The front page lists only the modules. `PrimaryColor`, `SecondaryColor`, and
`mix` are found only by clicking into `kinds` and `utils`. Users must also
spell out the module structure:

<Listing number="14-4" file-name="src/main.rs" caption="A crate using the `art` crate’s items with its internal structure exported">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

The author of this code had to work out that `PrimaryColor` is in `kinds` and
`mix` is in `utils`. That structure matters to the `art` developers, not its
users, for whom it only causes confusion. Re-export at the top level:

<Listing number="14-5" file-name="src/lib.rs" caption="Adding `pub use` statements to re-export items">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

The docs now list and link the re-exports on the front page:

<img alt="Rendered documentation for the `art` crate with the re-exports on the front page" src="img/trpl14-04.png" class="center" />

<span class="caption">Figure 14-4: The front page of the documentation for `art`
that lists the re-exports</span>

Users can still use the internal paths (Listing 14-4), or the shorter ones:

<Listing number="14-6" file-name="src/main.rs" caption="A program using the re-exported items from the `art` crate">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

- With many nested modules, top-level re-exports make a big difference to
  users.
- Another common use is re-exporting a **dependency’s** definitions, making
  them part of your crate’s public API.
- API design is more art than science, so iterate. `pub use` decouples the
  internal structure from the public one. Look at crates you have installed to
  see whether their internal structure differs from their public API.

### Setting Up a Crates.io Account

To publish you need an account and an API token:

1. Log in at [crates.io](https://crates.io/)<!-- ignore --> with GitHub. A
   GitHub account is currently required; other ways may be supported later.
2. Get your API key from your account settings at
   [https://crates.io/me/](https://crates.io/me/)<!-- ignore -->.
3. Run `cargo login` and paste the key when prompted:

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

Cargo stores the token in _~/.cargo/credentials.toml_. **The token is secret.**
If it is ever shared with anyone, for any reason, revoke it and generate a new
one on [crates.io](https://crates.io/)<!-- ignore -->.

### Adding Metadata to a New Crate

Publishing requires metadata in the `[package]` section of _Cargo.toml_.

**Name**: locally you can use any name, but names on
[crates.io](https://crates.io/)<!-- ignore --> are first-come, first-served,
and once a name is taken nobody else can publish under it. Search for the name
first, and if it is taken, set a different one:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Even with a unique name, `cargo publish` gives a warning and then an error:

<!-- manual-regeneration
Create a new package with an unregistered name, making no further modifications
  to the generated package, so it is missing the description and license fields.
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

**`description` and `license` are required**, so people know what the crate
does and under what terms they may use it.

- `description`: a sentence or two. It appears in search results.
- `license`: a _license identifier value_ from the [Linux Foundation’s Software
  Package Data Exchange (SPDX)][spdx], for example `MIT`:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

- For a license not in SPDX, put its text in a file in the project and use
  `license-file` instead of `license`.
- Choosing a license is beyond this book. Many Rust projects use the same dual
  license as Rust, `MIT OR Apache-2.0`, which also shows that several
  identifiers can be combined with `OR`.

A _Cargo.toml_ ready to publish, with name, version, description, and license:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

[Cargo’s documentation](https://doc.rust-lang.org/cargo/) describes other
metadata that makes your crate easier to discover and use.

### Publishing to Crates.io

Publishing uploads a specific version for others to use. **A publish is
_permanent_.** The version can never be overwritten, and the code can’t be
deleted except in certain circumstances. crates.io aims to be a permanent
archive so that builds of every project depending on it keep working, and
allowing deletions would make that impossible. There is no limit on the number
of versions you can publish.

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
    Packaged 6 files, 1.2KiB (895.0B compressed)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
    Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry
`crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
   Published guessing_game v0.1.0 at registry `crates-io`
```

Anyone can now add the crate as a dependency.

### Publishing a New Version of an Existing Crate

Change `version` in _Cargo.toml_, choosing the number according to the
[Semantic Versioning rules][semver] for the kind of changes made, then run
`cargo publish` again.

<!-- Old headings. Do not remove or links may break. -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>
<a id="deprecating-versions-from-cratesio-with-cargo-yank"></a>

### Deprecating Versions from Crates.io

Old versions can’t be removed, but a broken version can be _yanked_. That stops
**new** projects from depending on it, while existing ones keep working:
projects with a _Cargo.lock_ won’t break, and newly generated _Cargo.lock_
files won’t pick the yanked version. Run `cargo yank` in the crate’s directory
and give the version:

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

`--undo` reverses it, allowing new projects to depend on the version again:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

**A yank _does not_ delete any code.** It can’t remove accidentally uploaded
secrets, for example. If that happens, reset those secrets immediately.

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/
