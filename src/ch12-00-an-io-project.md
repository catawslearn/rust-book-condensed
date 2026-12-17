# An I/O Project: Building a Command Line Program

This chapter recaps earlier material and adds a few standard library features.
The project is a small version of `grep` (**g**lobally search a **r**egular
**e**xpression and **p**rint). Rust suits command line tools well because of
its speed, safety, single-binary output, and cross-platform support. In the
simplest case, `grep` takes a search string and a file path, reads the file,
and prints the lines that contain the string.

The project also covers common terminal tool conventions:

- reading an environment variable to configure behavior;
- printing errors to standard error (`stderr`) instead of standard output
  (`stdout`), so users can redirect output to a file and still see errors.

`ripgrep`, by Andrew Gallant, is a full-featured, very fast `grep` written in
Rust. This version is much simpler, but it gives background for reading
real-world projects like that. Concepts used:

- Organizing code ([Chapter 7][ch7]<!-- ignore -->)
- Using vectors and strings ([Chapter 8][ch8]<!-- ignore -->)
- Handling errors ([Chapter 9][ch9]<!-- ignore -->)
- Using traits and lifetimes where appropriate ([Chapter 10][ch10]<!-- ignore -->)
- Writing tests ([Chapter 11][ch11]<!-- ignore -->)

Closures, iterators, and trait objects are introduced briefly here and covered
in [Chapter 13][ch13]<!-- ignore --> and [Chapter 18][ch18]<!-- ignore -->.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
