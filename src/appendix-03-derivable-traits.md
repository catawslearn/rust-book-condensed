## Appendix C: Derivable Traits

The `derive` attribute on a struct or enum definition generates code that
implements a trait, with its own default implementation, for the annotated
type. This is a reference to every standard library trait usable with `derive`.
Each section covers:

- What operators and methods deriving this trait will enable
- What the implementation of the trait provided by `derive` does
- What implementing the trait signifies about the type
- The conditions in which you’re allowed or not allowed to implement the trait
- Examples of operations that require the trait

For behavior other than what `derive` provides, see the [standard library
documentation](../std/index.html)<!-- ignore --> for each trait on implementing
it by hand.

- **These are the only standard library traits that can be derived.** The others
  have no sensible default behavior, so you implement them as makes sense for
  your goal.
- Example of a non-derivable trait: **`Display`**, formatting for end users. You
  should always decide how to display a type to an end user: which parts they
  may see, which they would find relevant, and in what format. The compiler
  lacks that insight, so it can’t supply a default.
- **The list isn’t comprehensive**: libraries can implement `derive` for their
  own traits, so the set of derivable traits is open-ended. That is done with a
  procedural macro (see [“Custom `derive` Macros”][custom-derive-macros]<!--
  ignore -->).

### `Debug` for Programmer Output

- Enables debug formatting with `:?` inside `{}` placeholders in format strings.
- Lets you print instances for debugging, so you and other programmers can
  inspect an instance at a given point in execution.
- Required by, for example, `assert_eq!`, which prints the arguments when the
  assertion fails so programmers can see why the two instances weren’t equal.

### `PartialEq` and `Eq` for Equality Comparisons

- **`PartialEq`** enables `==` and `!=`. Deriving it implements `eq`.
  - **Structs**: two instances are equal only if **all** fields are equal, and
    unequal if **any** field differs.
  - **Enums**: each variant is equal to itself and unequal to the other
    variants.
  - Required by, for example, `assert_eq!`, which must compare two instances
    for equality.
- **`Eq`** has no methods. It signals that **every value of the type is equal to
  itself** (reflexivity). It can only be applied to types that implement
  `PartialEq`, and not every `PartialEq` type can be `Eq`. Floating-point types
  can’t: two `NaN` values are not equal to each other.
  - Required by, for example, `HashMap<K, V>` keys, so the map can tell whether
    two keys are the same.

### `PartialOrd` and `Ord` for Ordering Comparisons

- **`PartialOrd`** allows comparing instances for sorting and enables `<`, `>`,
  `<=`, and `>=`. It can only be applied to types that implement `PartialEq`.
  - Deriving it implements `partial_cmp`, returning `Option<Ordering>`, which is
    `None` when the values have no ordering. Example: floating-point `NaN`.
    Most floats can be compared, but `partial_cmp` of any float with `NaN`
    returns `None`.
  - **Structs**: compares field by field, **in the order the fields appear in
    the struct definition** (lexicographic).
  - **Enums**: variants declared **earlier** in the definition are **less
    than** those declared later.
  - Required by, for example, `rand`’s `gen_range`, which generates a random
    value in the range given by a range expression.
- **`Ord`** guarantees that **any two values have a valid ordering**. It
  implements `cmp`, which returns `Ordering`, not `Option<Ordering>`, since an
  ordering always exists. It can only be applied to types that implement
  `PartialOrd` and `Eq` (and `Eq` requires `PartialEq`). Derived `cmp` behaves
  like derived `partial_cmp`.
  - Required by, for example, `BTreeSet<T>`, which stores data according to
    the values’ sort order.

### `Clone` and `Copy` for Duplicating Values

- **`Clone`** explicitly creates a **deep copy**. Duplicating may run arbitrary
  code and copy heap data (see [“Variables and Data Interacting with
  Clone”][variables-and-data-interacting-with-clone]<!-- ignore -->).
  - Deriving it implements `clone`, which calls `clone` on each part of the
    type, so **every field or value must implement `Clone`**.
  - Required by, for example, `to_vec` on a slice. The slice doesn’t own its
    elements, but the returned vector must, so `to_vec` calls `clone` on each
    item and the element type must implement `Clone`.
- **`Copy`** duplicates a value by **copying only bits stored on the stack**,
  with no arbitrary code (see [“Stack-Only Data:
  Copy”][stack-only-data-copy]<!-- ignore -->). This is like C++ trivially
  copyable types, but the implicit copy is opt-in.
  - **It defines no methods**, so programmers can’t overload them and break the
    assumption that no arbitrary code runs. Everyone can assume copying is very
    fast.
  - It can be derived on any type whose parts all implement `Copy`.
  - **`Copy` requires `Clone`**, since a `Copy` type has a trivial `Clone`
    implementation that does the same thing as `Copy`.
  - It is rarely required. `Copy` types allow optimizations and make code more
    concise because you don’t have to call `clone`. Everything `Copy` does can
    be done with `Clone`, but the code might be slower or need `clone` calls in
    places.

### `Hash` for Mapping a Value to a Value of Fixed Size

- Maps an instance of arbitrary size to a value of fixed size with a hash
  function. Deriving it implements `hash`, combining the results of calling
  `hash` on each part of the type, so **all fields or values must implement
  `Hash`**.
- Required by, for example, `HashMap<K, V>` keys, for storing data
  efficiently. (Keep it consistent with `Eq`: equal values must hash equally.)

### `Default` for Default Values

- Creates a default value for a type. Deriving it implements `default`, which
  calls `default` on each part of the type, so **all fields or values must
  implement `Default`**. (For enums, mark the default variant with
  `#[default]`.)
- Commonly combined with struct update syntax (see [“Creating Instances from
  Other Instances with Struct Update
  Syntax”][creating-instances-from-other-instances-with-struct-update-syntax]<!--
  ignore -->): customize a few fields and fill in the rest with
  `..Default::default()`.
- Required by, for example, `Option<T>::unwrap_or_default`, which returns
  `Default::default()` for `T` when the `Option<T>` is `None`.

[creating-instances-from-other-instances-with-struct-update-syntax]: ch05-01-defining-structs.html#creating-instances-from-other-instances-with-struct-update-syntax
[stack-only-data-copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
[variables-and-data-interacting-with-clone]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone
[custom-derive-macros]: ch20-05-macros.html#custom-derive-macros
