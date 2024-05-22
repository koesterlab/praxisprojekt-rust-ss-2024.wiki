# General information

Intro slides: https://slides.com/johanneskoester/praxisprojekt-rust-ws-2023-2024

# Phase 1.1: Learning Rust

We learn Rust via a combination of reading through the official Rust book and completing corresponding exercises.
Use an editor of your choice to conduct the exercises. A very popular choice is [Visual Studio Code](https://code.visualstudio.com/).

## Step 1: Getting started with Rust

1. Install Rust on your system as instructed in chapter [1.1](https://doc.rust-lang.org/book/ch01-01-installation.html) of the Rust book.
2. Read through chapter [1.2](https://doc.rust-lang.org/book/ch01-02-hello-world.html) in the Rust book and conduct the presented exercises.
3. Next, read through chapter [2](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html) in the Rust book and conduct the presented exercises.

## Step 2: Learn the central concepts of Rust

Install rustlings as instructed [here](https://github.com/rust-lang/rustlings).
Use `rustlings watch` as instructed on the rustlings page and run through the exercises step by step.
Before each exercise, carefully read the corresponding book chapter as listed below.

**Note:** There is an [experimental version of the Rust book](https://rust-book.cs.brown.edu) which aims to further improve its readability by adding more visualizations, sometimes rephrasing stuff, and introducing little quizzes. If problems occur while trying to understand the official Rust book, this alternative version might help.

| Exercise               | Book Chapter        |
| ---------------------- | ------------------- |
| variables              | [§3.1](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)                |
| functions              | [§3.3](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)                |
| if                     | [§3.5](https://doc.rust-lang.org/book/ch03-05-control-flow.html)                |
| primitive_types        | [§3.2](https://doc.rust-lang.org/book/ch03-02-data-types.html), [§4.3](https://doc.rust-lang.org/book/ch04-03-slices.html)          |
| vecs                   | [§8.1](https://doc.rust-lang.org/book/ch08-01-vectors.html)                |
| move_semantics         | [§4.1](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html), [§4.2](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)              |
| structs                | [§5.1](https://doc.rust-lang.org/book/ch05-01-defining-structs.html), [§5.3](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)          |
| enums                  | [§6](https://doc.rust-lang.org/book/ch06-00-enums.html), [§18.3](https://doc.rust-lang.org/book/ch18-03-pattern-syntax.html)           |
| strings                | [§8.2](https://doc.rust-lang.org/book/ch08-02-strings.html)                |
| modules                | [§7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)                  |
| hashmaps               | [§8.3](https://doc.rust-lang.org/book/ch08-03-hash-maps.html)                |
| options                | [§10.1](https://doc.rust-lang.org/book/ch10-01-syntax.html)               |
| error_handling         | [§9](https://doc.rust-lang.org/book/ch09-00-error-handling.html)                  |
| generics               | [§10](https://doc.rust-lang.org/book/ch10-00-generics.html),[§10.1](https://doc.rust-lang.org/book/ch10-01-syntax.html)                 |
| traits                 | [§10.2](https://doc.rust-lang.org/book/ch10-02-traits.html)               |
| tests                  | [§11.1](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)               |
| lifetimes              | [§10.3](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)               |
| iterators              | [§13.2](https://doc.rust-lang.org/book/ch13-02-iterators.html),[§13.3](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html),[§13.4](https://doc.rust-lang.org/book/ch13-04-performance.html)             |
| threads                | [§16.1](https://doc.rust-lang.org/book/ch16-01-threads.html),[§16.2](https://doc.rust-lang.org/book/ch16-02-message-passing.html),[§16.3](https://doc.rust-lang.org/book/ch16-03-shared-state.html)             |
| smart_pointers         | [§15](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html), [§16.3](https://doc.rust-lang.org/book/ch16-03-shared-state.html)          |
| macros                 | [§19.6](https://doc.rust-lang.org/book/ch19-06-macros.html)               |
| clippy                 | [§21.4](https://doc.rust-lang.org/book/appendix-04-useful-development-tools.html)               |

### Further examples

Examples for all central concepts can be found [here](https://doc.rust-lang.org/stable/rust-by-example/). However, they don't replace the reading of the book chapters and the exercises.

## Step 3: Learn best practices for Rust libraries

Read through the guidelines for writing ergonomic and readable APIs [here](https://rust-lang.github.io/api-guidelines/about.html).

## Step 4: Deepen your Rust skills with additional exercises


### Additional exercises

Once all above exercises have been solved and there is still time, the following additional exercises should be completed.
They usually require more complex implementations and serve to deepen the things you have learned above. Complete as many of them as you can in the order listed here:

* https://google.github.io/comprehensive-rust/exercises/day-1/implicit-conversions.html
* https://google.github.io/comprehensive-rust/exercises/day-1/for-loops.html
* https://google.github.io/comprehensive-rust/exercises/day-1/pattern-matching.html
* https://google.github.io/comprehensive-rust/exercises/day-2/book-library.html
* https://google.github.io/comprehensive-rust/exercises/day-3/points-polygons.html
* https://google.github.io/comprehensive-rust/exercises/day-2/iterators-and-ownership.html
* https://google.github.io/comprehensive-rust/exercises/day-2/health-statistics.html
* https://google.github.io/comprehensive-rust/exercises/day-3/simple-gui.html
* https://google.github.io/comprehensive-rust/exercises/day-2/strings-iterators.html
* https://google.github.io/comprehensive-rust/exercises/day-1/luhn.html

# Phase 1.2: Preparing the wavelet matrix manuscript

For the journal club (see slides), the manuscript [The Wavelet Matrix: An Efficient Wavelet Tree for Large Alphabets](https://users.dcc.uchile.cl/~gnavarro/ps/is14.pdf) has to be prepared carefully. In addition, section 5.3 of the manuscript [Wavelet trees for all](https://www.sciencedirect.com/science/article/pii/S1570866713000610) has to be prepared, which draws the link between the wavelet tree (or matrix) and graph representations.
Required examples for the journal club (as visual as possible, in PDF format, either at the day on USB drive or before via email to Johannes Koester):
* Wavelet tree structure
* Access operation on the wavelet tree
* Rank operation on the wavelet tree
* Select operation on the wavelet tree
* Idea behind the wavelet matrix
* How to represent a graph with a wavelet tree

In case problems occur while trying to understand the concepts: plausibly explaining visually why a certain aspect was not understood is also an achievement.

# Phase 2: Library implementation

* Use the [qwt](https://github.com/rossanoventurini/qwt) crate for the wavelet tree functionality (rank, select, access).
* Implement a wavelet tree based representation of directed and undirected graphs with edge and vertex labels/weights. Labels/weigths should be generic type parameters of the graph struct.
* Allow the addition and deletion of vertices and edges.
* Allow modification of labels of existing edges and vertices.
* Solve the challenge: how to efficiently use a wavelet tree (which is static) while still allowing edits to the graph topology (adding, removing vertices or edges)?
* Implement classical graph algorithms like breadth-first-search, depth-first-search, spanning tree determination, shortest paths, min-cut, max-flow, etc. (as many as possible in time, but those are not mandatory)
* Properly document the API (doc comments including parameters and usage examples)
* Have comprehensive unit and integration tests.
* Use modern tooling like e.g. Github, Github Actions, Release automation, ...
* Have a reasonable development strategy (pull requests, code reviews, linting with clippy and cargo, ...)
* Document (internally) your success and failure stories as well as design decisions for later reporting in the presentation phase

