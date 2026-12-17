## Hello, World!

> Note: Rust doesn’t require any particular editor, tooling, or code location.
> IDE support comes mainly from `rust-analyzer`; see [Appendix
> D][devtools]<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### Project Directory Setup

The book keeps projects in _~/projects_. Rust doesn’t care where code lives.

Linux, macOS, and PowerShell on Windows:

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

Windows CMD:

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### Rust Program Basics

Source files end in _.rs_. Multi-word file names use snake_case
(_hello_world.rs_, not _helloworld.rs_).

<Listing number="1-1" file-name="main.rs" caption="A program that prints `Hello, world!`">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

Compile and run on Linux or macOS:

```console
$ rustc main.rs
$ ./main
Hello, world!
```

On Windows, run `.\main` instead of `./main`:

```powershell
> rustc main.rs
> .\main
Hello, world!
```

If nothing prints, see [“Troubleshooting”][troubleshooting]<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### The Anatomy of a Rust Program

```rust
fn main() {

}
```

- `main` is the entry point of every executable. This one takes no parameters
  and returns nothing.
- Function bodies always need `{}`. By convention the opening brace goes on the
  same line as the signature, after one space.

> Note: `rustfmt` formats code in the standard style (see [Appendix
> D][devtools]<!-- ignore -->). It ships with the standard distribution, like
> `rustc`.

```rust
println!("Hello, world!");
```

- `println!` is a _macro_: the `!` marks a macro call, while a function call
  would be `println(...)`. Macros generate code and can extend Rust’s syntax.
  They don’t always follow the same rules as functions. See [Chapter
  20][ch20-macros]<!-- ignore -->.
- The string literal is the argument to print.
- `;` ends the expression. Most lines end with one.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### Compilation and Execution

```console
$ rustc main.rs
```

`rustc` works like `gcc`/`clang`: it compiles the source into a native
executable.

```console
$ ls
main  main.rs
```

On Linux and macOS you get two files. On Windows (CMD and PowerShell alike)
there is a third file, a _.pdb_ with debug information:

```cmd
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```

```console
$ ./main # or .\main on Windows
```

Rust is _ahead-of-time compiled_: you can hand the executable to someone who
doesn’t have Rust installed. Plain `rustc` is fine for tiny programs. Real
projects use Cargo.

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html
