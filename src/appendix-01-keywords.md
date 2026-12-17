## Appendix A: Keywords

Keywords reserved for current or future use can’t be used as identifiers,
except as raw identifiers (see [“Raw Identifiers”][raw-identifiers]<!-- ignore
-->). _Identifiers_ are names of functions, variables, parameters, struct
fields, modules, crates, constants, macros, static values, attributes, types,
traits, or lifetimes.

[raw-identifiers]: #raw-identifiers

### Keywords Currently in Use

- **`as`**: Perform primitive casting, disambiguate the specific trait
  containing an item, or rename items in `use` statements.
- **`async`**: Return a `Future` instead of blocking the current thread.
- **`await`**: Suspend execution until the result of a `Future` is ready.
- **`break`**: Exit a loop immediately.
- **`const`**: Define constant items or constant raw pointers.
- **`continue`**: Continue to the next loop iteration.
- **`crate`**: In a module path, refers to the crate root.
- **`dyn`**: Dynamic dispatch to a trait object.
- **`else`**: Fallback for `if` and `if let` control flow constructs.
- **`enum`**: Define an enumeration.
- **`extern`**: Link an external function or variable.
- **`false`**: Boolean false literal.
- **`fn`**: Define a function or the function pointer type.
- **`for`**: Loop over items from an iterator, implement a trait, or specify a
  higher ranked lifetime.
- **`if`**: Branch based on the result of a conditional expression.
- **`impl`**: Implement inherent or trait functionality.
- **`in`**: Part of `for` loop syntax.
- **`let`**: Bind a variable.
- **`loop`**: Loop unconditionally.
- **`match`**: Match a value to patterns.
- **`mod`**: Define a module.
- **`move`**: Make a closure take ownership of all its captures.
- **`mut`**: Denote mutability in references, raw pointers, or pattern bindings.
- **`pub`**: Denote public visibility in struct fields, `impl` blocks, or
  modules.
- **`ref`**: Bind by reference.
- **`return`**: Return from function.
- **`Self`**: A type alias for the type we are defining or implementing.
- **`self`**: Method subject or current module.
- **`static`**: Global variable or lifetime lasting the entire program
  execution.
- **`struct`**: Define a structure.
- **`super`**: Parent module of the current module.
- **`trait`**: Define a trait.
- **`true`**: Boolean true literal.
- **`type`**: Define a type alias or associated type.
- **`union`**: Define a [union][union]<!-- ignore -->; is a keyword only when
  used in a union declaration.
- **`unsafe`**: Denote unsafe code, functions, traits, or implementations.
- **`use`**: Bring symbols into scope.
- **`where`**: Denote clauses that constrain a type.
- **`while`**: Loop conditionally based on the result of an expression.

[union]: ../reference/items/unions.html

### Keywords Reserved for Future Use

No functionality yet; reserved for potential future use:

- `abstract`
- `become`
- `box`
- `do`
- `final`
- `gen`
- `macro`
- `override`
- `priv`
- `try`
- `typeof`
- `unsized`
- `virtual`
- `yield`

### Raw Identifiers

A _raw identifier_, a keyword prefixed with `r#`, lets you use a keyword where
it normally isn’t allowed. `match` as a function name:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

fails:

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

With raw identifier syntax it works:

<span class="filename">Filename: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

The `r#` prefix is needed both in the definition and at the call site in
`main`. Uses:

- Any word can be an identifier, even a reserved keyword. That gives more freedom
  in naming and allows integrating with programs written in languages where
  these words aren’t keywords.
- **Cross-edition interop**: `try` isn’t a keyword in the 2015 edition but is in
  2018, 2021, and 2024. Calling a 2015-edition library’s `try` function from a
  later edition requires `r#try`. See [Appendix E][appendix-e]<!-- ignore --> on
  editions.

[appendix-e]: appendix-05-editions.html
