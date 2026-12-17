<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## Redirecting Errors to Standard Error

Terminals have _standard output_ (`stdout`) for general information and
_standard error_ (`stderr`) for errors. Users can then redirect successful
output to a file and still see errors on screen. `println!` writes only to
stdout.

### Checking Where Errors Are Written

Command line programs are expected to write errors to stderr. To see where
`minigrep` writes them, redirect stdout to a file (with `>`) and trigger an
error by passing no arguments. stderr isn’t redirected, so anything written
there still appears on screen:

```console
$ cargo run > output.txt
```

Nothing appears on screen, so the error went to the file. _output.txt_
contains:

```text
Problem parsing arguments: not enough arguments
```

The error goes to stdout, which is wrong. Only output from a successful run
should end up in the file.

### Printing Errors to Standard Error

The earlier refactoring put all error printing in `main`. Change those two
`println!` calls to `eprintln!`, which prints to stderr:

<Listing number="12-24" file-name="src/main.rs" caption="Writing error messages to standard error instead of standard output using `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

The error is on screen and _output.txt_ is empty. A successful run with stdout
redirected:

```console
$ cargo run -- to poem.txt > output.txt
```

Nothing appears in the terminal, and _output.txt_ holds the results:

<span class="filename">Filename: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

stdout now carries the results and stderr the errors.

## Summary

The chapter covered command line arguments, files, environment variables, and
`eprintln!` for errors, which are enough to write command line applications.
Combined with earlier chapters, the code is well organized, stores data in
appropriate structures, handles errors well, and is tested. Next: closures and
iterators, features influenced by functional languages.
