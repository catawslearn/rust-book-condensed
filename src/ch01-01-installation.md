## Installation

Install Rust with `rustup`, the tool that manages Rust toolchain versions and
related tools. It needs an internet connection.

> Note: For alternatives to `rustup`, see the [Other Rust Installation Methods
> page][otherinstall].

These steps install the latest stable compiler. Thanks to Rust’s stability
guarantee, every example in the book that compiles will keep compiling on newer
stable versions. Error messages and warnings may look slightly different,
because they are improved often.

> ### Command Line Notation
>
> Lines starting with `$` are commands to type, without the `$`. Lines without
> it are output. PowerShell examples use `>` instead of `$`.

### Installing `rustup` on Linux or macOS

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

This installs `rustup` and the latest stable Rust. It may ask for your password.
On success it prints:

```text
Rust is installed now. Great!
```

You also need a _linker_ to combine the compiled outputs into one file. If you
get linker errors, install a C compiler, which includes a linker. Some common
crates also depend on C code and need one anyway.

On macOS:

```console
$ xcode-select --install
```

On Linux, install GCC or Clang (for example, `build-essential` on Ubuntu).

### Installing `rustup` on Windows

Follow [https://www.rust-lang.org/tools/install][install]<!-- ignore -->. The
installer asks you to install Visual Studio, which provides the linker and
native libraries (see
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore --> for help). Commands in this book work in both _cmd.exe_ and
PowerShell unless stated otherwise.

### Troubleshooting

```console
$ rustc --version
```

This should print the version, commit hash, and commit date of the latest
stable release:

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

If it doesn’t, check that Rust is in your `PATH`.

Windows CMD:

```console
> echo %PATH%
```

PowerShell:

```powershell
> echo $env:Path
```

Linux and macOS:

```console
$ echo $PATH
```

For more help, see [the community page][community]. Rust programmers call
themselves _Rustaceans_.

### Updating and Uninstalling

Update:

```console
$ rustup update
```

Uninstall Rust and `rustup`:

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### Reading the Local Documentation

`rustup doc` opens an offline copy of the documentation, including the
standard library API docs, in your browser.

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### Using Text Editors and IDEs

Any editor works. For editors and IDEs with Rust support, see [the tools
page][tools].

### Working Offline with This Book

Some examples use crates from outside the standard library. To download them
ahead of time (Cargo is explained later):

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.10.1 trpl@0.2.0
```

This caches the packages. You can delete the `get-dependencies` folder
afterwards. From then on, pass `--offline` to any `cargo` command to use the
cache instead of the network.

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools
