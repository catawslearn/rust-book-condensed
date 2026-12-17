## Reading a File

Test input: a short multi-line text with repeated words. Create _poem.txt_ at
the project root containing Emily Dickinson’s “I’m Nobody! Who are you?”:

<Listing number="12-3" file-name="poem.txt" caption="A poem by Emily Dickinson makes a good test case.">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

<Listing number="12-4" file-name="src/main.rs" caption="Reading the contents of the file specified by the second argument">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

- `use std::fs;` brings in file handling.
- `fs::read_to_string(file_path)` opens the file and returns
  `std::io::Result<String>` with its contents.
- A temporary `println!` shows the contents.

Run it with any query (search isn’t implemented yet) and _poem.txt_:

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

It works, but it has flaws. `main` has several responsibilities, while functions
are clearer and easier to maintain when each handles one idea. Error handling is
also weak. Refactoring early is easier because there is less code, so that comes
next.
