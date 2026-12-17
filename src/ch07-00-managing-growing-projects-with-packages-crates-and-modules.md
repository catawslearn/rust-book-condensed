<!-- Old headings. Do not remove or links may break. -->

<a id="managing-growing-projects-with-packages-crates-and-modules"></a>

# Packages, Crates, and Modules

As a project grows, split it into modules, then into multiple files. A package
can contain multiple binary crates and optionally one library crate. Parts of a
package can later become separate crates used as external dependencies. Sets of
interrelated packages that evolve together use Cargo workspaces ([“Cargo
Workspaces”][workspaces]<!-- ignore -->).

The module system also handles **encapsulation**, meaning what is public API
versus private implementation you may change, and **scope**, meaning which names
are visible at a given point. Two items with the same name can’t be in the same
scope, but there are tools for resolving conflicts.

The _module system_:

* **Packages**: A Cargo feature that lets you build, test, and share crates
* **Crates**: A tree of modules that produces a library or executable
* **Modules and use**: Let you control the organization, scope, and privacy of
paths
* **Paths**: A way of naming an item, such as a struct, function, or module

[workspaces]: ch14-03-cargo-workspaces.html
