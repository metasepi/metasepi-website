# Questions & Answers

## What is Metasepi?

Metasepi is an open source project that builds Unix-like kernels with fewer run-time errors.
Our ultimate goal is to turn most of those errors into build-time errors, so that they are found before the kernel ever runs.
Catching all of them is impossible, but many can be caught.

A C compiler accepts many mistakes that later crash a kernel, such as reading outside a buffer or using memory after it is freed.
We use any practical method that finds such mistakes earlier, including type systems, model checking, SMT solvers and custom build checks.
We are not limited to formal methods.

![](img/metasepi_logo_v3_200x200.png)

## How does the project work? {#how-do-you-get-it}

We use [iterative development](http://en.wikipedia.org/wiki/Iterative_and_incremental_development).
Each iteration chooses a language and a design, writes real code with them, and studies the result before the next one starts.

Each iteration has a code name taken from a sea or a river: Arafura, Bohai, Chiers, and now Doushi.
The [Map page](map.html) shows what each one tried and produced.

## What is Takibi?

[Takibi](https://github.com/takibi-lang/takibi) is our current work: a new systems language and a Linux-compatible kernel, developed together.
Its types describe things that kernel code often gets wrong:

* **Ranges.** An integer's type carries the values it can take. An array access that is not proved to be in bounds does not compile.
* **Ownership.** Memory pages, process records and network descriptors have owners. Releasing one twice, or using it after release, does not compile.
* **Effects.** A function's type says whether it may block. An interrupt handler that calls a blocking function does not compile.

Types do not cover everything, so the project also re-checks the compiler's range reasoning with the z3 solver, and checks models of its concurrency protocols with TLA+.

## Can I try it?

Yes. The Takibi kernel boots on QEMU and Raspberry Pi 5.
It runs unmodified Alpine Linux programs, including the BusyBox shell and web server.
The [README](https://github.com/takibi-lang/takibi#see-it-run-in-qemu) explains how to start it in QEMU.

Takibi is a research prototype, not a production operating system.

## What are the Japanese translations?

We translate documents about verification languages and tools, so that more people in Japan can use them:

* [ATS](http://jats-ug.metasepi.org/), a functional language with dependent and linear types
* [VeriFast](https://github.com/jverifast-ug/translate), a verifier for C programs
* [F*](http://fstar-ja.metasepi.org/), a proof-oriented language in the ML family

## What is Doushi design?

The 4th and current design: create a new language and a kernel together.

Doushi is a river that runs through the hometown of [Laid-Back Camp](https://en.wikipedia.org/wiki/Laid-Back_Camp).
See [Doushi on the Map page](map.html#doshi) for details.

![](img/Doushi_river.png)

## What is Chiers design?

The 3rd design: keep the kernel in C and verify it with annotations.

Chiers is a river that runs near the home of [Bart Jacobs](https://distrinet.cs.kuleuven.be/people/bartj), the author of the [VeriFast verifier](https://people.cs.kuleuven.be/~bart.jacobs/verifast/).
See [Chiers on the Map page](map.html#chiers) for details.

![](img/Chiers_river.png)

## What is Bohai design?

The 2nd design: rewrite C code in ATS, little by little.

Bohai is a sea near the home of [Hongwei Xi](http://www.cs.bu.edu/~hwxi/), the author of the [ATS Programming Language](http://www.ats-lang.org/).
See [Bohai on the Map page](map.html#bohai) for details.

![](img/Bohaiseamap2.png)

## What is Arafura design?

The first design: rewrite parts of the NetBSD kernel in Haskell.

Arafura is a sea where the cuttlefish [Metasepia pfefferi](http://en.wikipedia.org/wiki/Metasepia_pfefferi) lives.
See [Arafura on the Map page](map.html#arafura) for details.

![](img/arafura_map.png)
