# Systems and Functional Programming Learning Library

**C++ → Rust → Zig → OCaml**

A video-first, self-study catalog for learning modern programming languages, computer systems, high-performance software, functional programming, and low-latency trading infrastructure. Resources are grouped by topic rather than treated as a checklist to finish in its entirety.

**Access legend:** `Free PDF` = authorized PDF or publisher-hosted chapter PDFs; `Free web` = online reading; `Paid` = commercial book or ebook; `Video` = video, playlist, or channel. A PDF landing page is identified as such. No unauthorized book mirrors are included. Some older tutorials require adaptation to modern compilers.

## Contents

- [Learning order](#learning-order)
- [C++](#c)
- [Rust](#rust)
- [Zig](#zig)
- [OCaml](#ocaml)
- [Shared computer systems](#shared-computer-systems)
- [Low-latency and trading engineering](#low-latency-and-trading-engineering)
- [Projects and milestones](#projects-and-milestones)
- [Resource indexes](#resource-indexes)

## Learning order

| Stage | Primary resources | Main outcomes |
| --- | --- | --- |
| 1. C++ | The Cherno, LearnCpp, CppCon | Lifetime, RAII, STL, templates, concurrency, profiling |
| 2. Rust | The Rust Book, Rustlings, Crust of Rust | Ownership, borrowing, traits, safe concurrency, unsafe boundaries |
| 3. Zig | Official Learn, zig.guide, Introduction to Zig | Explicit allocators, error unions, comptime, C ABI |
| 4. OCaml | Cornell CS 3110, Real World OCaml | Functional programming, algebraic data types, modules, GC, typed domain models |
| Parallel | OSTEP, Beej, Agner Fog, MIT courses | OS, hardware, algorithms, networking and performance |

Use C++20/23 for initial study, stable Rust, a pinned Zig release matching your course, and OCaml 5 with Dune and opam. Do not wait to finish every C++ book before building things or exploring another language.

## C++

### YouTube playlists and courses

- **Start:** [The Cherno — C++ series](https://www.youtube.com/playlist?list=PLlrATfBNZ98dudnM48yfGUldqGD0S4FFb) — fundamentals, pointers, references, classes, practical development.
- **Start:** [CppCon Back to Basics — indexed playlists and individual talks](https://github.com/fkdosilovic/cppcon-back-to-basics) — RAII, templates, move semantics, STL, concurrency, value categories, linking and debugging.
- [CppCon — official playlists](https://www.youtube.com/@CppCon/playlists) — advanced language and systems engineering.
- [C++ Weekly — Jason Turner](https://www.youtube.com/@cppweekly/playlists) — compiler behavior, language features and best practices.
- [Mike Shah — playlists](https://www.youtube.com/@MikeShah/playlists) — C++, systems, debugging and graphics.
- [C++ on Sea — playlists](https://www.youtube.com/@cpponsea/playlists) — modern C++ conference material.
- [Meeting C++ — channel](https://www.youtube.com/@MeetingCPP) — talks on language design and engineering.
- [CppNuts — channel](https://www.youtube.com/@CppNuts) — short lessons on STL and threading.
- [CppCon presentation archives](https://github.com/CppCon) — slides and accompanying code by year.

Look for talks by Matt Godbolt, Chandler Carruth, Mike Acton, Fedor Pikus, Andrei Alexandrescu, Timur Doumler, Arthur O'Dwyer, Klaus Iglberger and Nicolai Josuttis. Prioritize data layout, compiler output, memory ordering, error handling, and measurement.

### Free books, PDFs and course notes

| Book or course | Author | Access |
| --- | --- | --- |
| Think C++ | Allen B. Downey | [Free PDF from author page](https://greenteapress.com/wp/think-c/) (older C++) |
| Modern C++ Tutorial: C++11/14/17/20 On the Fly | Changkun Ou | [Free PDF](https://changkun.de/modern-cpp/pdf/modern-cpp-tutorial-en-us.pdf), [web edition](https://changkun.de/modern-cpp/en-us/00-preface/) |
| Modern C++ Programming | Federico Busato | [Free course PDFs and combined book](https://github.com/federico-busato/Modern-CPP-Programming) |
| Open Data Structures in C++ | Pat Morin | [Free book and PDF editions](https://opendatastructures.org/) |
| C++ Notes for Professionals | Stack Overflow contributors | [Free PDF landing page](https://goalkicker.com/CPlusPlusBook/) |
| Financial Numerical Recipes in C++ | Bernt Arne Ødegaard | [Free PDF and code](https://ba-odegaard.no/gcc_prog/recipes/) |
| LearnCpp | Alex and contributors | [Free web textbook](https://www.learncpp.com/) |
| The Boost C++ Libraries | Boris Schäling | [Free web](https://theboostcpplibraries.com/) |
| Game Programming Patterns | Robert Nystrom | [Free web](https://gameprogrammingpatterns.com/) — patterns useful beyond games |
| Build Your Own Redis with C/C++ | James Smith | [Free web](https://build-your-own.org/redis/) |

### Commercial books worth owning or borrowing

These links are official author, publisher, or book-catalog pages; a free full PDF is not assumed.

| Book | Author | Link |
| --- | --- | --- |
| A Tour of C++ | Bjarne Stroustrup | [Author](https://www.stroustrup.com/tour3.html) |
| Programming: Principles and Practice Using C++ | Bjarne Stroustrup | [Author](https://www.stroustrup.com/programming.html) |
| The C++ Programming Language | Bjarne Stroustrup | [Author](https://www.stroustrup.com/4th.html) |
| Effective Modern C++ | Scott Meyers | [Author](https://www.aristeia.com/EMC++.html) |
| C++ Concurrency in Action | Anthony Williams | [Publisher](https://www.manning.com/books/c-plus-plus-concurrency-in-action-second-edition) |
| C++ Templates: The Complete Guide | David Vandevoorde, Nicolai Josuttis, Douglas Gregor | [Book site](https://www.tmplbook.com/) |
| C++ Software Design | Klaus Iglberger | [Publisher](https://www.oreilly.com/library/view/c-software-design/9781098113155/) |
| The Art of Writing Efficient Programs | Fedor G. Pikus | [Author code](https://github.com/PacktPublishing/The-Art-of-Writing-Efficient-Programs) |

### Blogs and technical articles

- [Preshing on Programming](https://preshing.com/) — atomics, lock-free algorithms and memory ordering.
- [Herb Sutter](https://herbsutter.com/) — C++ evolution, design and concurrency.
- [Fluent C++](https://www.fluentcpp.com/) — expressive C++ and STL.
- [Arthur O'Dwyer](https://quuxplusone.github.io/blog/) — subtle language behavior and library design.
- [Modernes C++](https://www.modernescpp.com/) — templates, atomics, concurrency and newer standards.
- [Bartlomiej Filipek — C++ Stories](https://www.cppstories.com/) — practical modern C++.
- [foonathan::blog](https://www.foonathan.net/) — allocators, memory and library implementation.
- [Eli Bendersky](https://eli.thegreenplace.net/) — compilers, C++, systems and networking.
- [Travis Downs](https://travisdowns.github.io/) — microbenchmarks and CPU performance.
- [Daniel Lemire](https://lemire.me/blog/) — SIMD, parsing, algorithms and performance.
- [Chandler Carruth — talks and code](https://github.com/chandlerc) — compiler and systems work.

### Official references, tools and practice

- [cppreference](https://en.cppreference.com/) — language and library reference.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — safety, lifetime and design.
- [ISO C++ papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/) — proposals and public working drafts, not tutorials.
- [C++23 working draft N4950 (PDF)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4950.pdf) — draft, not the purchased ISO standard.
- [Searchable C++ working draft](https://eel.is/c++draft/) — precise language rules.
- [Compiler Explorer](https://godbolt.org/) — compare assembly and compiler optimization.
- [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html), [Ninja](https://ninja-build.org/), [Conan](https://docs.conan.io/), [vcpkg](https://learn.microsoft.com/en-us/vcpkg/) — builds and dependencies.
- [Clang sanitizers](https://clang.llvm.org/docs/), [GNU Debugger (GDB)](https://sourceware.org/gdb/documentation/), [LLVM Debugger (LLDB)](https://lldb.llvm.org/) — diagnose correctness issues.
- [Google Benchmark](https://github.com/google/benchmark), [Catch2](https://github.com/catchorg/Catch2), [GoogleTest](https://github.com/google/googletest) — measurement and testing.
- [Exercism C++](https://exercism.org/tracks/cpp) — practice.

## Rust

### YouTube playlists and courses

- **Start:** [Let's Get Rusty — Rust Book playlist](https://www.youtube.com/playlist?list=PLai5B987bZ9CoVR-QEIN9foz4QCJ0H2Y8) — introductory lessons.
- **Start after the Book:** [Jon Gjengset — Crust of Rust](https://www.youtube.com/playlist?list=PLqbS7AVVErFiWDOAVrPt7aYmnuuOLYvOa) — traits, lifetimes, smart pointers, channels, atomics, macros and pinning.
- [Jon Gjengset — full channel](https://www.youtube.com/@jonhoo/playlists) — implementation streams and advanced libraries.
- [Ryan Levick — channel](https://www.youtube.com/@RyanLevick) — ownership and live coding.
- [RustConf — conference channel](https://www.youtube.com/@RustConf) — language, tooling and ecosystem.
- [Rust Nation UK — conference channel](https://www.youtube.com/@RustNationUK) — production Rust.
- [Google Comprehensive Rust](https://google.github.io/comprehensive-rust/) — structured free course with exercises, including systems topics.

### Free books, PDFs and online texts

| Resource | Access |
| --- | --- |
| The Rust Programming Language — Klabnik, Nichols, Krycho and contributors | [Free web](https://doc.rust-lang.org/book/), [source](https://github.com/rust-lang/book); offline via `rustup doc --book` |
| Interactive Rust Book — Brown University | [Free web](https://rust-book.cs.brown.edu/) |
| Rust Notes for Professionals | [Free PDF landing page](https://goalkicker.com/RustBook/) — older community notes |
| Rust by Example | [Free web](https://doc.rust-lang.org/rust-by-example/) |
| Rust Atomics and Locks — Mara Bos | [Free author-hosted web book](https://mara.nl/atomics/) |
| The Rust Performance Book — Nicholas Nethercote | [Free web](https://nnethercote.github.io/perf-book/) |
| Effective Rust — David Drysdale | [Free web](https://effective-rust.com/) |
| The Rustonomicon | [Free web](https://doc.rust-lang.org/nomicon/) — unsafe Rust |
| Learn Rust With Entirely Too Many Linked Lists | [Free web](https://rust-unofficial.github.io/too-many-lists/) |
| Rust Design Patterns | [Free web](https://rust-unofficial.github.io/patterns/) |
| The Little Book of Rust Macros | [Free web](https://veykril.github.io/tlborm/) |
| High Assurance Rust | [Free web](https://highassurance.rs/) |
| Writing an OS in Rust — Philipp Oppermann | [Free web](https://os.phil-opp.com/) |
| The Embedded Rust Book | [Free web](https://docs.rust-embedded.org/book/) |
| Rust for Systems Programmers — Nick Cameron | [Free web](https://ncameron.org/book/) |

### Commercial books

| Book | Author | Link |
| --- | --- | --- |
| Rust for Rustaceans | Jon Gjengset | [Publisher](https://nostarch.com/rust-rustaceans) |
| Rust in Action | Tim McNamara | [Publisher](https://www.manning.com/books/rust-in-action) |
| Programming Rust | Jim Blandy, Jason Orendorff, Leonora F. S. Tindall | [Publisher catalog](https://www.oreilly.com/) |
| Zero to Production in Rust | Luca Palmieri | [Book site](https://www.zero2prod.com/) |
| Command-Line Rust | Ken Youens-Clark | [Companion code](https://github.com/kyclark/command-line-rust) |

### Blogs and articles

- [Mara Bos](https://mara.nl/) — atomics, concurrency and standard library implementation.
- [Jon Gjengset](https://thesquareplanet.com/) — systems programming and Rust.
- [fasterthanli.me](https://fasterthanli.me/) — deep technical explorations.
- [pretzelhammer's Rust blog](https://github.com/pretzelhammer/rust-blog) — traits, lifetimes and common pitfalls.
- [Without boats](https://without.boats/) — async Rust and language design.
- [Alice Ryhl](https://ryhl.io/blog/) — async and Tokio.
- [Niko Matsakis](https://smallcultfollowing.com/babysteps/) — ownership, async and type system.
- [Ralf Jung](https://www.ralfj.de/blog/) — unsafe Rust, memory models and correctness.
- [Rust Blog](https://blog.rust-lang.org/) and [This Week in Rust](https://this-week-in-rust.org/) — project updates.

### Official references, tools and practice

- [Rust documentation hub](https://doc.rust-lang.org/), [Reference](https://doc.rust-lang.org/reference/), [Standard library](https://doc.rust-lang.org/std/), [Cargo Book](https://doc.rust-lang.org/cargo/), [Edition Guide](https://doc.rust-lang.org/edition-guide/).
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [RFCs](https://rust-lang.github.io/rfcs/), [Rust compiler development guide](https://rustc-dev-guide.rust-lang.org/).
- [Async Book](https://rust-lang.github.io/async-book/), [Tokio tutorial](https://tokio.rs/tokio/tutorial), [Crossbeam](https://github.com/crossbeam-rs/crossbeam), [Rayon](https://github.com/rayon-rs/rayon).
- [Rustlings](https://github.com/rust-lang/rustlings), [Exercism Rust](https://exercism.org/tracks/rust), [Rust Playground](https://play.rust-lang.org/).
- [Miri](https://github.com/rust-lang/miri) — detect certain undefined behavior; [Loom](https://github.com/tokio-rs/loom) — explore concurrent executions.
- [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) — benchmarking; [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) — fuzzing.
- [Serde](https://serde.rs/) — serialization; [Rust FFI Omnibus](https://jakegoulding.com/rust-ffi-omnibus/) — interoperability.

## Zig

Zig is evolving quickly. Pin the compiler version and use matching language and standard-library documentation. Older videos can still teach concepts but may show outdated APIs.

### YouTube playlists and courses

- **Start:** [Learn Zig Programming — practical introduction](https://www.youtube.com/playlist?list=PLSM9kl8LlQw90M7z9J3gjKxfR4oR7JJbg).
- [Beginner's Guide to Zig](https://www.youtube.com/playlist?list=PL0-BgRHrP_sMpEvPImEbLrLKvx2Swci_6).
- [Zig in Depth](https://www.youtube.com/playlist?list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t).
- [Zig SHOWTIME — official channel playlists](https://www.youtube.com/@ZigSHOWTIME/playlists) — community presentations, Andrew Kelley, Loris Cro, builds, compiler and systems projects.
- [Zig official learning page — video recommendations](https://ziglang.org/learn/) — includes Road to Zig 1.0.
- [Masterclass: The Entire Zig Programming Language Explained for Beginners](https://www.youtube.com/watch?v=r6-70Ts2oOI).
- [Software You Can Love](https://softwareyoucan.love/) — low-level software and engineering talks.

### Books, PDFs and written courses

| Resource | Access |
| --- | --- |
| Introduction to Zig: a project-based book — Pedro Duarte Faria | [Free web/source](https://github.com/pedropark99/zig-book), [paid PDF/ebook](https://leanpub.com/introductiontozigaproject-basedbook) |
| zig.guide — Sobeston | [Free web](https://zig.guide/) |
| Zig Cookbook | [Free web](https://cookbook.ziglang.cc/) |
| Official Zig Language Reference | [Free web, choose compiler version](https://ziglang.org/documentation/) |
| Official Zig Build System guide | [Free web](https://ziglang.org/learn/build-system/) |
| Ziglings | [Free exercise repository](https://codeberg.org/ziglings/exercises) |

A legitimate free downloadable full-book Zig PDF was not established during this search. Use the free web editions, or browser Print to PDF for personal offline reading where permitted; the Pedro Faria book has an official paid PDF edition.

### Blogs and articles

- [Karl Seguin — Learning Zig](https://www.openmymind.net/) — search the author's Zig and allocator articles.
- [Loris Cro](https://kristoff.it/blog/) — language philosophy, tooling and Zig development.
- [Andrew Kelley](https://andrewkelley.me/) — compiler and project philosophy.
- [Zig news](https://ziglang.org/news/) — language and ecosystem changes.
- [Zig NEWS community](https://zig.news/) — community tutorials; check dates and compiler versions.
- [TigerBeetle blog](https://tigerbeetle.com/blog/) — deterministic systems, storage, correctness and performance.
- [Mitchell Hashimoto](https://mitchellh.com/writing) — systems and Ghostty engineering.
- [Zig learning index](https://github.com/zouyee/zig-learning) — further talks, articles and books.

### Official references, tools and practice

- [Zig Learn](https://ziglang.org/learn/), [Introduction](https://ziglang.org/intro/), [downloads](https://ziglang.org/download/), [documentation](https://ziglang.org/documentation/), [compiler and stdlib source](https://github.com/ziglang/zig).
- [Zig build guide](https://ziglang.org/learn/build-system/) — builds, tests, dependencies and cross-compilation.
- [Exercism Zig](https://exercism.org/tracks/zig), [Ziglings](https://codeberg.org/ziglings/exercises) — practice.
- [Zig Tools](https://zigtools.org/) — editor integration and language server.
- [Ziggit](https://ziggit.dev/) — technical discussions.
- Study allocator interfaces, `defer`, `errdefer`, slices, optional values, tagged unions, error unions, `comptime`, packed structs, C ABI, tests, and compiler build modes.

## OCaml

OCaml complements the first three languages with functional programming, expressive types, a managed runtime, modules and compiler techniques. It also has a substantial real-world engineering ecosystem in quantitative trading.

### YouTube playlists and courses

- **Start:** [Cornell CS 3110 — OCaml Programming](https://www.youtube.com/playlist?list=PLre5AT9JnKShBOPeuiD9b-I4XROIJhkIU) — companion series to Cornell's textbook.
- [Cornell textbook and embedded videos](https://cs3110.github.io/textbook/index.html) — over 200 videos and written exercises.
- [Jane Street — official playlists](https://www.youtube.com/@janestreet/playlists) — functional programming, systems and production engineering.
- [Making OCaml Safe for Performance Engineering — Jane Street](https://www.youtube.com/watch?v=g3qd4zpm1LA) — advanced research and extensions; do not assume they are all in standard OCaml.
- [ACM SIGPLAN — conference videos](https://www.youtube.com/@ACMSIGPLAN) — OCaml Workshop, ICFP and programming language research.
- [OCaml Planet video collection](https://ocaml.org/ocaml-planet?category=Video) — talks, workshops and tutorials.

### Free books and PDFs

| Book | Author | Access |
| --- | --- | --- |
| OCaml Programming: Correct + Efficient + Beautiful | Michael R. Clarkson and contributors | [Free PDF](https://cs3110.github.io/textbook/ocaml_programming.pdf), [web](https://cs3110.github.io/textbook/index.html) |
| OCaml from the Very Beginning | John Whitington | [Free PDF](https://johnwhitington.net/ocamlfromtheverybeginning/mlbook.pdf), [web](https://johnwhitington.net/ocamlfromtheverybeginning/) |
| Real World OCaml | Anil Madhavapeddy and Yaron Minsky | [Free web](https://dev.realworldocaml.org/) — uses Jane Street libraries |
| Developing Applications with Objective Caml | Emmanuel Chailloux, Pascal Manoury, Bruno Pagano | [Free PDF](https://caml.inria.fr/pub/docs/oreilly-book/ocaml-ora-book.pdf) — historical material |
| Introduction to the Objective Caml Programming Language | Jason Hickey | [Free PDF](https://courses.cms.caltech.edu/cs134/cs134b/book.pdf) — historical material |
| Programming Well: Abstraction and Design in Computation | Stuart M. Shieber | [Free book listing](https://ocaml.org/books) — Harvard CS51 textbook |

### Additional books and language theory

- [More OCaml: Algorithms, Methods and Diversions — John Whitington](https://johnwhitington.net/ocamlbook/) — commercial companion book; examples available.
- [Types and Programming Languages — Benjamin C. Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) — commercial; type systems and semantics.
- [Programming Languages: Application and Interpretation — Shriram Krishnamurthi](https://www.plai.org/) — free book; interpreters and language design.
- [Software Foundations](https://softwarefoundations.cis.upenn.edu/) — free books on formal reasoning using Rocq/Coq rather than OCaml itself.
- [Compiling to Assembly from Scratch — Vladimir Keleshev](https://keleshev.com/compiling-to-assembly-from-scratch/) — compiler construction, commercial book and sample material.

### Blogs and articles

- [Jane Street Tech Blog](https://blog.janestreet.com/) — type design, performance, libraries and production programming.
- [Jane Street Tech Talks](https://www.janestreet.com/tech-talks/) and [Signal & Threads](https://signalsandthreads.com/) — video, audio and transcripts.
- [OCaml Planet](https://ocaml.org/ocaml-planet) — technical article aggregator.
- [OCaml Discuss](https://discuss.ocaml.org/) — ecosystem discussions.
- [OCaml Labs](https://ocamllabs.io/) — compiler and research projects.
- [What I wish I knew when learning OCaml](https://baturin.org/docs/ocaml-faq/) — idioms and conceptual pitfalls.
- [OCaml 5 tutorial](https://github.com/kayceesrk/ocaml5-tutorial/) — domains, effects and concurrency; check compatibility.

### Official references, tools and practice

- [OCaml documentation](https://ocaml.org/docs), [official books catalog](https://ocaml.org/books), [standard library](https://ocaml.org/manual/api/), [language manual](https://ocaml.org/manual/).
- [opam](https://opam.ocaml.org/doc/), [Dune](https://dune.readthedocs.io/), [utop](https://github.com/ocaml-community/utop), [OCaml-LSP](https://github.com/ocaml/ocaml-lsp).
- [Try OCaml](https://try.ocamlpro.com/), [OCaml exercises](https://ocaml.org/problems), [Exercism OCaml](https://exercism.org/tracks/ocaml).
- [Jane Street Base](https://github.com/janestreet/base), [Core](https://github.com/janestreet/core), [Async](https://github.com/janestreet/async), [Incremental](https://github.com/janestreet/incremental).
- [Eio](https://github.com/ocaml-multicore/eio), [Domainslib](https://github.com/ocaml-multicore/domainslib), [Lwt](https://github.com/ocsigen/lwt) — concurrency ecosystems; distinguish domains, fibers and cooperative threads.
- [Menhir](https://gallium.inria.fr/~fpottier/menhir/), [Angstrom](https://github.com/inhabitedtype/angstrom) — parsing and DSLs.
- [Alcotest](https://github.com/mirage/alcotest), [QCheck](https://github.com/c-cube/qcheck), [Memtrace](https://github.com/janestreet/memtrace) — testing, property checks and allocation profiling.

## Shared computer systems

Study these concurrently with C++; the knowledge transfers to the other languages. The books below cover hardware, OS, networking, algorithms, compilers and distributed systems.

### University courses and video lectures

| Course | Link | Focus |
| --- | --- | --- |
| MIT 6.006 Introduction to Algorithms | [Lectures and notes](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) | Data structures and algorithms |
| MIT 6.172 Performance Engineering of Software Systems | [Lectures and notes](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/) | Cache, parallelism, optimization |
| MIT 6.1810 Operating System Engineering | [Course](https://pdos.csail.mit.edu/6.1810/) | xv6, processes, virtual memory |
| MIT 6.5840 Distributed Systems | [Course](https://pdos.csail.mit.edu/6.824/) | Replication, fault tolerance |
| CMU 15-213 / CS:APP | [Book and course resources](https://csapp.cs.cmu.edu/) | Machine code, memory, linking, systems |
| Stanford CS144 | [Course](https://cs144.github.io/) | Networking and TCP implementation |
| CMU 15-445 Database Systems | [Course](https://15445.courses.cs.cmu.edu/) | Storage engines, indexes, concurrency |
| Nand2Tetris | [Course](https://www.nand2tetris.org/) | Digital logic through compiler and OS |
| MIT Missing Semester | [Lectures and notes](https://missing.csail.mit.edu/) | Shell, Git, debugging and profiling |
| Stanford CS143 Compilers | [Course](https://web.stanford.edu/class/cs143/) | Parsing, semantic analysis and code generation |

### Books, PDFs and manuals

| Book or reference | Access |
| --- | --- |
| Operating Systems: Three Easy Pieces — Remzi and Andrea Arpaci-Dusseau | [Free chapter PDFs](https://pages.cs.wisc.edu/~remzi/OSTEP/), [paid combined PDF](https://pages.cs.wisc.edu/~remzi/OSTEP/book-electronic.html) |
| Beej's Guide to Network Programming — Brian Hall | [Free web](https://beej.us/guide/bgnet/), [PDF downloads](https://beej.us/guide/bgnet/pdf/) |
| Beej's Guide to C Programming | [Free web and PDF formats](https://beej.us/guide/bgc/) |
| Agner Fog's optimization manuals | [Free PDFs](https://www.agner.org/optimize/) — C++, assembly, microarchitecture and instruction tables |
| What Every Programmer Should Know About Memory — Ulrich Drepper | [Free PDF](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) — historical but useful; modern hardware differs |
| Computer Networking: Principles, Protocols and Practice — Olivier Bonaventure | [Free book](https://www.computer-networking.info/) |
| Computer Networks: A Systems Approach — Peterson and Davie | [Free web](https://book.systemsapproach.org/) |
| An Introduction to Computer Networks — Peter Dordal | [Free book](https://intronetworks.cs.luc.edu/) |
| Algorithms — Jeff Erickson | [Free book and PDFs](https://jeffe.cs.illinois.edu/teaching/algorithms/) |
| Mathematics for Computer Science — MIT | [Free PDF and lectures](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/) |
| Crafting Interpreters — Robert Nystrom | [Free web](https://craftinginterpreters.com/) |
| Linkers and Loaders — John Levine | [Author site](https://www.iecc.com/linker/) |
| RISC-V specifications | [Free specifications](https://riscv.org/specifications/) |
| Intel architecture manuals | [Free vendor PDFs](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) |
| AMD developer manuals | [Vendor documentation](https://www.amd.com/en/search/documentation/hub.html) |
| Computer Systems: A Programmer's Perspective — Bryant and O'Hallaron | [Commercial book, author materials](https://csapp.cs.cmu.edu/) |
| The Linux Programming Interface — Michael Kerrisk | [Commercial book, free examples](https://man7.org/tlpi/) |
| Systems Performance — Brendan Gregg | [Commercial book, author resources](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) |
| Designing Data-Intensive Applications — Martin Kleppmann and collaborators | [Commercial book, official site](https://dataintensive.net/) |

### Engineering blogs and tools

- [Mechanical Sympathy](https://mechanical-sympathy.blogspot.com/) — cache behavior, concurrency, queues.
- [Brendan Gregg](https://www.brendangregg.com/) — Linux performance, flame graphs and observability.
- [LWN Linux news](https://lwn.net/) — Linux kernel articles; some access may be subscriber-only.
- [Linux kernel documentation](https://docs.kernel.org/) and [Linux man-pages](https://man7.org/linux/man-pages/) — system APIs.
- [Julia Evans](https://jvns.ca/) — networking, Linux, DNS and debugging.
- [Fabian Giesen](https://fgiesen.wordpress.com/) — algorithms, memory, SIMD and low-level performance.
- [Agner Fog](https://www.agner.org/optimize/), [uops.info](https://uops.info/), [Compiler Explorer](https://godbolt.org/) — instruction and compiler analysis.
- [Linux perf](https://perf.wiki.kernel.org/), [Valgrind](https://valgrind.org/), [Tracy](https://github.com/wolfpld/tracy) — measurement and debugging.

## Low-latency and trading engineering

This is an optional specialization. Correctness, determinism, operational safety and realistic benchmarking come before micro-optimization.

### Talks, references and engineering material

- [CppCon playlists](https://www.youtube.com/@CppCon/playlists) and [presentation materials](https://github.com/CppCon) — search for low latency, lock-free queues, data-oriented design, cache locality and memory models.
- [Jane Street tech talks](https://www.janestreet.com/tech-talks/), [Signal & Threads](https://signalsandthreads.com/), [tech blog](https://blog.janestreet.com/) — trading systems and production engineering.
- [Rust Atomics and Locks](https://mara.nl/atomics/) and [Preshing on Programming](https://preshing.com/) — memory-ordering foundations.
- [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/) — ring-buffer architecture and sequencing; implementation is Java, concepts transfer.
- [Aeron](https://github.com/aeron-io/aeron) and [Aeron documentation](https://aeron.io/docs/) — messaging, IPC and reliable UDP.
- [DPDK documentation](https://doc.dpdk.org/guides/), [OpenOnload](https://github.com/Xilinx-CNS/onload), [io_uring / liburing](https://github.com/axboe/liburing) — advanced Linux networking and I/O.
- [CME Group Client Systems Wiki](https://cmegroupclientsite.atlassian.net/wiki/spaces/EPICSANDBOX/overview) — exchange protocols and market-data specifications; use current product documentation.
- [FIX Trading Community standards](https://www.fixtrading.org/standards/) — FIX and related specifications.
- [Nasdaq TotalView-ITCH specifications](https://www.nasdaqtrader.com/Trader.aspx?id=DPSpecs) — exchange feed formats and replay projects.
- [TigerBeetle](https://github.com/tigerbeetle/tigerbeetle) — Zig financial ledger, deterministic simulation and storage; not an exchange matching engine.

### Topics to master

| Area | Topics |
| --- | --- |
| CPU | Cache lines, false sharing, branch prediction, SIMD, prefetching, NUMA |
| Memory | Stack, heap, arenas, object pools, allocation lifetimes, GC behavior |
| Concurrency | SPSC/MPSC queues, atomics, acquire/release, CAS, progress guarantees |
| Networking | TCP, UDP multicast, sockets, epoll, kernel bypass, packet timestamps |
| Trading infrastructure | Binary protocols, sequence gaps, recovery, order books, matching, risk checks |
| Performance | p50/p99/p99.9, realistic workload replay, CPU pinning, profiling, coordinated omission |
| Reliability | Property tests, fuzzing, replay, backpressure, overflow, deterministic behavior |

## Projects and milestones

Build the same core projects in the four languages, but use the idiomatic design of each. Benchmark only equivalent workloads and configurations.

- [ ] CLI calculator, log parser and CSV reader.
- [ ] Binary protocol decoder with malformed-input tests.
- [ ] TCP server, UDP receiver and message replay tool.
- [ ] Hash table, heap and priority queue.
- [ ] Bounded ring buffer and a thread-safe queue.
- [ ] Single-producer/single-consumer queue; verify memory ordering before optimization.
- [ ] In-memory limit order book with price-time priority for the chosen simulated venue.
- [ ] Matching engine simulator with deterministic tests and event log.
- [ ] Market-data replay with gap detection and recovery simulation.
- [ ] OCaml expression parser, typed risk-rule DSL and interpreter.
- [ ] C++/Rust/Zig interoperability through a simple C ABI; compare OCaml FFI separately.
- [ ] Benchmark harness reporting latency distributions, throughput and memory usage.

Suggested progression: C++ fundamentals and projects (3–5 months), Rust (2–3 months), Zig (1–2 months), OCaml (2–3 months), with OS/networking/performance work in parallel. Treat durations as planning estimates, not a mastery guarantee.

## Resource indexes

These curated indexes are starting points for discovering more resources, not endorsements of every item they contain. Prefer authors, publishers, university hosts and official project documentation.

- [EbookFoundation — free programming books by language](https://ebookfoundation.github.io/free-programming-books/books/free-programming-books-langs.html)
- [EbookFoundation — free programming books by subject](https://ebookfoundation.github.io/free-programming-books/books/free-programming-books-subjects.html)
- [CppCon Back to Basics index](https://github.com/fkdosilovic/cppcon-back-to-basics)
- [Modern C++ Programming course](https://github.com/federico-busato/Modern-CPP-Programming)
- [The Rust Bookshelf](https://bookshelf.rs/)
- [Comprehensive Rust — other resources](https://google.github.io/comprehensive-rust/other-resources.html)
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust)
- [Zig official Learn](https://ziglang.org/learn/)
- [Zig learning collection](https://github.com/zouyee/zig-learning)
- [OCaml official Learn](https://ocaml.org/docs)
- [OCaml book catalog](https://ocaml.org/books)
- [Awesome OCaml](https://github.com/ocaml-community/awesome-ocaml)
- [OSSU Computer Science](https://github.com/ossu/computer-science)
- [Teach Yourself Computer Science](https://teachyourselfcs.com/)

Research note: Primary resource pages, selected video indexes and PDF availability were checked via web search on 2026-11-30. This is a curated catalog, not an exhaustive inventory; not every individual URL was independently opened. Some channels, course editions, and package APIs may change over time. Commercial titles are deliberately not linked to unauthorized PDFs.
