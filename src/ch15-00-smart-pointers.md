# Smart Pointers

A _pointer_ is a variable holding a memory address that refers to (“points
at”) other data. Rust’s most common pointer is the reference (`&`, Chapter 4):
it borrows, can only refer to data, and has no overhead.

_Smart pointers_ act like pointers but carry extra metadata and capabilities.
The concept originated in C++. Rust’s standard library defines several, such as
a _reference-counting_ pointer that allows multiple owners by counting them and
cleans up the data when none remain. One Rust-specific difference: references
only borrow, while smart pointers often **own** their data.

Smart pointers are usually structs that implement two traits:

- `Deref`: lets an instance behave like a reference, so the same code works with
  references or smart pointers (`operator*` / `operator->` in C++);
- `Drop`: customizes the code run when an instance goes out of scope (a
  destructor).

Smart pointers are a common pattern, and many libraries define their own, as
can you. This chapter covers the most common ones in the standard library:

- `Box<T>`, for allocating values on the heap
- `Rc<T>`, a reference counting type that enables multiple ownership
- `Ref<T>` and `RefMut<T>`, accessed through `RefCell<T>`, a type that enforces
  the borrowing rules at runtime instead of compile time

C++ equivalents: `Box<T>` ≈ `std::unique_ptr<T>` (never null); `Rc<T>` ≈
`std::shared_ptr<T>` but **non-atomic and single-threaded**, giving only shared
(immutable) access; `Weak<T>` ≈ `std::weak_ptr<T>`. `RefCell<T>` has no direct
C++ counterpart.

Also covered: the _interior mutability_ pattern, where an immutable type exposes
an API for mutating an interior value, and how reference cycles leak memory and
how to prevent them.
