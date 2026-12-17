# Introduction

> Note: This edition of the book is the same as [The Rust Programming
> Language][nsprust] available in print and ebook format from [No Starch
> Press][nsp].

[nsprust]: https://nostarch.com/rust-programming-language-3rd-edition
[nsp]: https://nostarch.com/

Rust gives you low-level control, such as over memory layout and allocation,
with high-level ergonomics. Its goal is to remove the old trade-offs between
safety and productivity, and between speed and ergonomics.

## Who Rust Is For

### Teams of Developers

The compiler refuses to build code with whole classes of subtle low-level bugs,
including concurrency bugs (data races). In C++ these are usually caught only by
testing and expert review. Tooling:

- Cargo: the bundled dependency manager and build tool, used the same way
  across the whole ecosystem.
- `rustfmt`: a standard code formatter.
- The Rust Language Server (rust-analyzer): IDE completion and inline errors.

### Students

Rust is a good way to learn systems topics such as operating-system
development.

### Companies

Rust runs in production for CLI tools, web services, DevOps tooling, embedded
devices, audio/video transcoding, cryptocurrencies, bioinformatics, search
engines, IoT, machine learning, and large parts of Firefox.

### Open Source Developers

Contributions to the language, tools, and libraries are welcome.

### People Who Value Speed and Stability

Speed means both runtime speed and development speed. The compiler’s checks
make refactoring safe. Rust aims for _zero-cost abstractions_, as C++ does:
high-level features that compile to code as fast as hand-written low-level
code.

## Who This Book Is For

You are expected to already program in another language. The book doesn’t teach
programming itself.

## How to Use This Book

Read it in order: later chapters build on earlier ones, and topics touched
briefly early on are covered in depth later. _Concept chapters_ teach a part of
the language. _Project chapters_ (2, 12, and 21) build small programs.

- **Chapter 1**: installing Rust, “Hello, world!”, and Cargo (package manager and
  build tool).
- **Chapter 2**: a number-guessing game that touches many concepts at a high level.
  To learn every detail first, skip to Chapter 3 and come back.
- **Chapter 3**: features shared with other languages.
- **Chapter 4**: ownership.
- **Chapter 5**: structs and methods.
- **Chapter 6**: enums, `match`, `if let`, and `let...else`.
- **Chapter 7**: modules, privacy, and organizing a crate’s public API.
- **Chapter 8**: standard collections: vectors, strings, and hash maps.
- **Chapter 9**: error handling.
- **Chapter 10**: generics, traits, and lifetimes.
- **Chapter 11**: testing (still needed for logic errors despite the safety
  guarantees).
- **Chapter 12**: a project that implements part of `grep`.
- **Chapter 13**: closures and iterators.
- **Chapter 14**: more Cargo, and publishing libraries.
- **Chapter 15**: standard-library smart pointers and the traits behind them.
- **Chapter 16**: thread-based concurrency.
- **Chapter 17**: async/await, tasks, futures, and streams.
- **Chapter 18**: how Rust idioms map to OOP principles.
- **Chapter 19**: a reference on patterns and pattern matching.
- **Chapter 20**: advanced topics: unsafe Rust, macros, and more on lifetimes,
  traits, types, functions, and closures.
- **Chapter 21**: a project that builds a low-level multithreaded web server.
- **Appendixes**: A keywords, B operators and symbols, C derivable traits, D dev
  tools, E editions, F translations, G how Rust is made and nightly Rust.

<span id="ferris"></span>

Learning to read compiler errors is part of learning Rust, so many examples
deliberately fail to compile or misbehave, and their error output is shown.
Ferris marks code that isn’t meant to work:

| Ferris                                                                                                           | Meaning                                          |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| <img src="img/ferris/does_not_compile.svg" class="ferris-explain" alt="Ferris with a question mark"/>            | This code does not compile!                      |
| <img src="img/ferris/panics.svg" class="ferris-explain" alt="Ferris throwing up their hands"/>                   | This code panics!                                |
| <img src="img/ferris/not_desired_behavior.svg" class="ferris-explain" alt="Ferris with one claw up, shrugging"/> | This code does not produce the desired behavior. |

The text usually goes on to show the corrected version.

## Source Code

The source files from which this book is generated can be found on
[GitHub][book].

[book]: https://github.com/rust-lang/book/tree/main/src
