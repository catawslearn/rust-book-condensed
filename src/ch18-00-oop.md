# Object-Oriented Programming Features

<!-- Old headings. Do not remove or links may break. -->

<a id="object-oriented-programming-features-of-rust"></a>

Objects as a programming concept come from Simula in the 1960s. They influenced
Alan Kay’s architecture of objects passing messages to each other, for which he
coined the term _object-oriented programming_ in 1967. OOP has many competing
definitions, and Rust counts as object oriented under some and not others. This
chapter covers which commonly cited OOP characteristics Rust has and how they
translate to idiomatic Rust, implements an object-oriented design pattern, and
compares it with a solution that plays to Rust’s strengths. For a C++/Kotlin
programmer, the gist is: **no class inheritance**. Rust uses composition plus
traits, with generics for static polymorphism and `dyn Trait` for dynamic
polymorphism.
