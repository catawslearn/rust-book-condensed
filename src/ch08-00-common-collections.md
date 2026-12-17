# Common Collections

Standard-library _collections_ hold multiple values. Unlike arrays and tuples,
their data lives on the heap, so its size needn’t be known at compile time and
can change at runtime. Each collection has different capabilities and costs.
This chapter covers:

- A _vector_ (`Vec<T>`, like `std::vector`): a variable number of values stored
  contiguously.
- A _string_ (`String`): a collection of characters, covered in depth here.
- A _hash map_ (`HashMap<K, V>`, like `std::unordered_map`): associates values
  with keys. It is one implementation of the general _map_ structure.

Other collections are in [the documentation][collections].

[collections]: ../std/collections/index.html
