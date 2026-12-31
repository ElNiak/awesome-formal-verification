<div align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge-flat2.svg" alt="Awesome">
  </a>
</div>

# Awesome Formal Verification

Welcome to the ultimate list of resources for formal verification/model checking techniques and tools. This repository aims to provide an organized collection of high-quality resources to help professionals, researchers, and enthusiasts stay updated and advance their knowledge in the field.

## Contents

* [Software Verification](#software-verification)
* [Hardware Verification](#hardware-verification)
* [Blogs](#blogs)
* [Conferences](#conferences)
* [Books](#books)
* [Courses](#courses)
* [More](#more)

## Software Verification

### Tools

#### Formal Verification

* [Panther](https://github.com/ElNiak/PANTHER) - This tool presents a novel approach to bolstering network protocol verification by integrating the Shadow network simulator with the Ivy formal verification tool to check time properties. Furthermore, it extends Ivy's capabilities with a dedicated time module, enabling the verification of complex quantitative-time properties.
* [ivy](https://github.com/kenmcmil/ivy) - IVy is a research tool/language intended to allow interactive development of protocols and their proofs of correctness and to provide a platform for developing and experimenting with automated proof techniques.
* [Uppaal](https://uppaal.org/) - Uppaal is an integrated tool environment for modeling, validation and verification of real-time systems modeled as networks of timed automata, extended with data types (bounded integers, arrays, etc.).
* [PRISM](https://www.prismmodelchecker.org/) - PRISM is a probabilistic model checker, a tool for formal modelling and analysis of systems that exhibit random or probabilistic behaviour. It has been used to analyse systems from many different application domains, including communication and multimedia protocols, randomised distributed algorithms, security protocols, biological systems and many others.
* [Storm](https://www.stormchecker.org/) - Storm is a tool for the analysis of systems involving random or probabilistic phenomena. Given an input model and a quantitative specification, it can determine whether the input model conforms to the specification. Written in C++20, it has been designed with performance and modularity in mind.
* [SPIN](https://spinroot.com/spin/whatispin.html) - Spin is a widely used open-source software verification tool. The tool can be used for the formal verification of multi-threaded software applications. The tool was developed at Bell Labs in the Unix group of the Computing Sciences Research Center, starting in 1980, and has been available freely since 1991. Spin continues to evolve to keep pace with new developments in the field. In April 2002 the tool was awarded the ACM System Software Award.
* [PLASMA Lab](https://project.inria.fr/plasma-lab/) - PLASMA Lab is a compact, efficient and flexible platform for statistical model checking of stochastic models. Though in an early stage of development. PLASMA Lab, is being integrated into the DALi and DANSE project platforms.
* [TLA+](https://lamport.azurewebsites.net/tla/tla.html) - TLA+ is a high-level language for modeling programs and systems--especially concurrent and distributed ones.  It's based on the idea that the best way to describe things precisely is with simple mathematics.
* [Quint](https://quint.sh/docs/getting-started) - Quint is a formal specification language where specs are executable: they can be model checked, randomly simulated, and used for edge test case generation and model-based testing against production code. Designed for engineers verifying distributed systems, AI-generated code, and other systems with complex flows. Built on TLA+ semantics with a modern, approachable syntax.
* [Alloy](https://alloytools.org/) - Alloy is a high-level formal modeling language for specifying structural and behavioural aspects of systems using simple mathematics (first-order logic and relations). Comes with a bounded model checker which can find both satisfying and falsifying examples, as well as a unique visualization tool.
* [Rocq](https://rocq-prover.org/) (formerly known as Coq) - Formal proof management system.
* [Isabelle](https://isabelle.in.tum.de/) - Generic proof assistant.
* [HOL](https://hol-theorem-prover.org/) - Proof assistant for higher-order logic.
* [Lean](https://lean-lang.org) - Theorem prover and programming language, started at Microsoft Research and now developed by the Lean FRO.
* [lean-certificates](https://github.com/metavert-io/lean-certificates) - Lean 4 libraries that turn solver certificates into theorems checked by the Lean kernel: LRAT proofs from SAT solvers (RUP steps only, as CaDiCaL's `--lrat` writes them by default), witness tables, and exact sum-of-squares and positive-semidefinite certificates. Each CNF encoder is proved sound once in Lean, so a buggy solver or script cannot make a false statement pass. Nothing is evaluated natively (no `native_decide`).
* [Verity](https://github.com/lfglabs-dev/verity) - Lean 4 framework for formally specified and verified smart contracts, with EVM-oriented compilation.
* [ProofSpeed](https://github.com/nazeeh111/ProofSpeed) - Profiles kernel-reduction costs of Lean 4 proofs and rewrites expensive proof bodies, keeping a rewrite only when the mathematical interface is preserved, independent checks pass and measured kernel replay improves.
* [K Framework](https://kframework.org) - Rewrite-based executable semantic framework.
* [KERN](https://github.com/newmathphys/kern) - Zero-trust verification gateway: a claim is admitted only with machine evidence. It re-checks every Z3 `unsat` proof DAG inside its own Zig kernel, records verdicts in a Belnap B4 lattice, ships 147 Lean 4 theorems (0 `sorry`), and verifies `@kern:requires`/`@kern:ensures` contracts in Python, Zig, C and Rust (including i32 overflow and division by zero). Dual-licensed: AGPL-3.0-or-later or a commercial licence.
* [z3cache](https://github.com/z3cache/z3cache) - Drop-in replacement for the `z3` binary that caches solver answers, so that [Verus](https://github.com/verus-lang/verus) proofs already checked in one run or git worktree are not re-proved in another. A cache hit is an exact replay: the same Z3 binary once gave that answer to the same command sequence.
* [rattle-explain](https://github.com/Socialpranker/rattle-explain) - Unofficial GitHub Action and Claude Code skill for Rattle, Anthropic's verified systems language. It checks the contracts rather than the proofs: on each pull request it reports which `requires`/`ensures` promises got weaker and which wrong function bodies the contracts still accept.
* [maraca](https://github.com/apenugon/maraca) - Unofficial package manager, build driver and package registry ([maraca.dev](https://maraca.dev)) for the Rattle language, with contract mutation testing and server-side proof checking.
* [rattle-pm](https://github.com/Zdgsd/rattle-pm) - Unofficial prototype package manager for Rattle, with a contract mutation tester that measures how strong each guarantee is.
* [Apalache](https://github.com/apalache-mc/apalache) - Symbolic model checker for TLA+ and Quint.
* [TLA+ Proof Manager](https://github.com/tlaplus/tlapm) - Core of the TLA+ Proof System: interprets TLA+ proofs and passes their obligations to backends such as SMT solvers, Zenon and Isabelle.
* [P](https://github.com/p-org/P) - State-machine based programming language for modeling, specifying and checking distributed systems.
* [Stateright](https://github.com/stateright/stateright) - Rust actor library with an embedded model checker for distributed systems.
* [FizzBee](https://github.com/fizzbee-io/fizzbee) - Formal specification language and model checker for distributed systems, designed for developers.
* [Veil](https://github.com/verse-lab/veil) - Framework embedded in Lean 4 for specifying, model checking and proving safety and liveness properties of transition systems, with a focus on distributed protocols.
* [mCRL2](https://github.com/mCRL2org/mCRL2) - Specification language and toolset for modeling and verifying concurrent systems and protocols.
* [nuXmv](https://nuxmv.fbk.eu/) - Symbolic model checker for synchronous finite-state and infinite-state systems. Distributed as binaries for non-commercial or academic use.
* [ProB](https://prob.uni-duesseldorf.de/) - Animator and model checker for the B-Method, also available as a plug-in for Rodin.
* [Rodin](https://sourceforge.net/projects/rodin-b-sharp/) - Eclipse-based platform for Event-B, with support for refinement and mathematical proof.
* [FRET](https://github.com/NASA-SW-VnV/fret) - NASA tool for writing requirements in restricted English and translating them into formal logic.
* [HOL Light](https://github.com/jrh13/hol-light) - Interactive theorem prover for higher-order logic.
* [ACL2](https://github.com/acl2/acl2) - Theorem prover and applicative programming language, with its community library of books.
* [TLC](https://github.com/tlaplus/tlaplus) - Model checker for TLA+ specifications, in the repository of the TLA+ command-line tools.
* [NuSMV](https://nusmv.fbk.eu/) - Symbolic model checker based on binary decision diagrams and SAT solving.
* [PVS](https://github.com/SRI-CSL/PVS) - Verification system that combines a specification language with a theorem prover.

#### Proof Libraries

* [mathlib4](https://github.com/leanprover-community/mathlib4) - Community mathematics library for Lean 4.
* [CSLib](https://github.com/leanprover/cslib) - Computer science library for Lean 4.
* [Iris-Lean](https://github.com/leanprover-community/iris-lean) - Lean 4 port of Iris, a higher-order concurrent separation logic framework.
* [Archive of Formal Proofs](https://isa-afp.org/) - Refereed collection of proof libraries and developments checked in Isabelle.
* [Iris](https://iris-project.org/) - Higher-order concurrent separation logic framework, implemented and verified in Rocq.

#### Program Verifiers

* [Verus](https://github.com/verus-lang/verus) - Verifier for low-level systems code in Rust.
* [Kani](https://github.com/model-checking/kani) - Bit-precise model checker for Rust.
* [Creusot](https://github.com/creusot-rs/creusot) - Deductive verifier for Rust, built on Why3.
* [Prusti](https://github.com/prusti/prusti) - Prototype Rust verifier built on Viper. Checks for panics and integer overflows by default, and for user-written contracts.
* [Aeneas](https://github.com/AeneasVerif/aeneas) - Verification toolchain that translates Rust programs to proof assistants.
* [hax](https://github.com/pereq-dev/hax) - Translates a large subset of Rust into formal languages such as Lean, F* and Rocq.
* [Flux](https://github.com/flux-rs/flux) - Refinement types for Rust.
* [Anneal](https://github.com/google/anneal) - Verifier for Rust, including unsafe code, with proofs in Lean 4. Alpha quality.
* [Verify Rust Std](https://github.com/model-checking/verify-rust-std) - Community effort to verify the Rust standard library with several tools.
* [CBMC](https://github.com/diffblue/cbmc) - Bounded model checker for C and C++.
* [ESBMC](https://github.com/esbmc/esbmc) - SMT-based context-bounded model checker for C, C++ and other languages.
* [CPAchecker](https://github.com/sosy-lab/cpachecker) - Configurable software verification platform for C.
* [Ultimate](https://github.com/ultimate-pa/ultimate) - Program analysis framework that includes the Automizer software verifier.
* [SeaHorn](https://github.com/seahorn/seahorn) - Automated analysis framework for LLVM-based languages.
* [SMACK](https://github.com/smackers/smack) - Verification toolchain that translates LLVM code to Boogie.
* [VeriFast](https://github.com/verifast/verifast) - Modular verifier for C, Rust and Java programs, based on separation logic.
* [VST](https://github.com/PrincetonUniversity/VST) - Verified Software Toolchain, for proving C programs correct in Rocq.
* [Alive2](https://github.com/AliveToolkit/alive2) - Checks that LLVM optimizations preserve program behavior.
* [KeY](https://github.com/KeYProject/key) - Deductive verifier for Java.
* [OpenJML](https://github.com/OpenJML/OpenJML) - Verifier for Java programs annotated in the Java Modeling Language.
* [VerCors](https://github.com/utwente-fmt/vercors) - Verifier for parallel and concurrent software.
* [Stainless](https://github.com/epfl-lara/stainless) - Verification framework for higher-order Scala programs.
* [Gobra](https://github.com/viperproject/gobra) - Modular verifier for Go, based on Viper.
* [Nagini](https://github.com/viperproject/nagini) - Static verifier for Python 3, based on Viper.
* [CrossHair](https://github.com/pschanely/CrossHair) - Analysis tool for Python that searches for counterexamples to contracts by symbolic execution.
* [LemmaScript](https://github.com/midspiral/LemmaScript) - Verifies annotated TypeScript by generating Dafny or Lean 4 code. Tech preview.
* [TLA-ts](https://github.com/aidenybai/tla-ts) - Translates TypeScript to TLA+ and checks it over finite input domains, with its own reimplementation of the TLC model checker. New project, started in October 2026.
* [Certora Prover](https://github.com/Certora/CertoraProver) - Formal verification tool for smart contracts.
* [hevm](https://github.com/argotorg/hevm) - Symbolic and concrete execution engine for the Ethereum Virtual Machine.
* [Kontrol](https://github.com/runtimeverification/kontrol) - Verifies Foundry test suites symbolically with the K semantics of the Ethereum Virtual Machine.
* [α,β-CROWN](https://github.com/Verified-Intelligence/alpha-beta-CROWN) - Neural network verifier based on bound propagation and branch and bound.
* [BLAST](https://cseweb.ucsd.edu/~rjhala/blast.html) - BLAST is a software model checker for C programs. The goal of BLAST is to be able to check that software satisfies behavioral properties of the interfaces it uses. Blast uses counterexample-driven automatic abstraction refinement to construct an abstract model which is model checked for safety properties. The abstraction is constructed /on-the-fly/, and only to the /required precision/. The BLAST project is supported by the National Science Foundation .
* [Viper](https://www.pm.inf.ethz.ch/research/viper.html) - Language and tools for permission-based reasoning.
* [Why3](https://why3.org/) - Why3 is a platform for deductive program verification. It provides a rich language for specification and programming, called WhyML, and relies on external theorem provers, both automated and interactive, to discharge verification conditions.
* [Frama-C](https://frama-c.com/) - Frama-C is an extensible and collaborative platform dedicated to source-code analysis of C software.
* [SPARK](https://www.adacore.com/languages/spark) - A subset of [Ada](https://en.wikipedia.org/wiki/Ada_(programming_language)) designed for deductive formal verification, with preconditions, postconditions, loop invariants, and termination variants. Supports modular, incremental verification of absence of runtime errors and functional correctness. The toolchain can be installed through the [Alire](https://alire.ada.dev/) package manager.
* [Zean](https://github.com/okcontract/zean) - Translates Zig's analyzed intermediate representation (AIR) into executable Lean 4 models of supported functions. You state what a function should do and prove it in Lean; the memory verifier uses Lean's `Std.WP` and `vcgen`.
* [Boogie](https://github.com/boogie-org/boogie) - Intermediate verification language on which other verifiers are built, including the one for Dafny.
* [KLEE](https://github.com/klee/klee) - Symbolic execution engine for LLVM bitcode.
* [Java PathFinder](https://github.com/javapathfinder/jpf-core) - Extensible software model checking framework for Java bytecode.

#### SMT and SAT Solvers

* [Z3](https://github.com/Z3Prover/z3) - SMT solver from Microsoft Research, used as a backend by many verifiers.
* [cvc5](https://github.com/cvc5/cvc5) - Open-source SMT solver.
* [Bitwuzla](https://github.com/bitwuzla/bitwuzla) - SMT solver for bit-vectors, floating-point arithmetic, arrays and uninterpreted functions.
* [Yices 2](https://github.com/SRI-CSL/yices2) - SMT solver from SRI International.
* [CaDiCaL](https://github.com/arminbiere/cadical) - SAT solver that can write proofs of unsatisfiability.

#### Security Protocols and Cryptography

* [Tamarin](https://github.com/tamarin-prover/tamarin-prover) - Prover for the symbolic verification of security protocols.
* [ProVerif](https://opam.ocaml.org/packages/proverif/) - Automatic verifier for cryptographic protocols in the symbolic model.
* [Verifpal](https://github.com/symbolicsoft/verifpal) - Cryptographic protocol analyzer for practitioners and students. It searches for attacks within stated bounds, so a passing query is not a proof.
* [EasyCrypt](https://github.com/EasyCrypt/easycrypt) - Proof assistant for game-based cryptographic proofs.
* [Jasmin](https://github.com/jasmin-lang/jasmin) - Language and compiler for high-assurance, high-speed cryptography.
* [Cryptol](https://github.com/GaloisInc/cryptol) - Domain-specific language for specifying cryptographic algorithms.
* [SAW](https://github.com/GaloisInc/saw-script) - Software Analysis Workbench, which checks that code matches its specification, often one written in Cryptol.
* [EverParse](https://github.com/project-everest/everparse) - Generates verified secure parsers from data format specifications.

#### AI-Assisted Proof

* [LeanDojo-v2](https://github.com/lean-dojo/LeanDojo-v2) - Framework for training, evaluating and deploying AI-assisted theorem provers for Lean 4.
* [Lean Copilot](https://github.com/lean-dojo/LeanCopilot) - Uses large language models inside Lean to suggest tactics and search for proofs.
* [lean-lsp-mcp](https://github.com/oOo0oOo/lean-lsp-mcp) - MCP server that gives language-model agents access to Lean diagnostics, goal states and search.
* [Lean 4 Skills](https://github.com/cameronfreer/lean4-skills) - Workflow pack that guides coding agents through proving, reviewing and shortening Lean 4 proofs.
* [AutoRocq](https://github.com/NUS-Program-Verification/AutoRocq) - Agent that develops Rocq proofs for program verification by interacting with the proof assistant.
* [ReFlex](https://github.com/reflex-prover/reflex) - Refinement framework with which AI agents prove that existing distributed systems code meets a formal specification.
* [Vero](https://github.com/sunblaze-ucb/vero) - Benchmark for repository-level verified code generation in Lean 4.
* [Verina](https://github.com/sunblaze-ucb/verina) - Benchmark for verifiable code generation, covering code, specifications and proofs.
* [ProofOS](https://github.com/Aevion-ai/ProofOS) (archived) - Receipt-chained proof obligation ledger for Lean 4. Publishes a machine-readable open-obligation surface (Godel register) with SHA-256 canonical receipts and a multi-agent counsel colony for adversarial review.
* [TheoremOS](https://github.com/HuggingMath/theorem-os-harness) - Lean 4 workbench and Linux CLI for mathematical proofs, with independent Lean checks of all original goals.
* [Proven](https://github.com/proven-api/Proven) - API framework for coding agents, built on Rattle. People approve AnTT contracts, and an agent writes the handlers and machine-checked proofs.
* [proofloop](https://github.com/vpetreski/proofloop) - Loop in which Claude writes a program and its proof from a human-written specification, and the kernel of AnTT, the proof checker under Anthropic's [Rattle](https://github.com/anthropics/rattle) language, accepts or rejects it. Comes with seven worked challenges, whose committed proofs CI checks again on every push.

#### Verified Systems and Libraries

* [seL4](https://sel4.systems/) - Operating-system kernel with an end-to-end proof of implementation correctness and security enforcement.
  * [white paper](https://sel4.systems/About/seL4-whitepaper.pdf)
* [CertiKOS](http://flint.cs.yale.edu/certikos/) - Certified Kit Operating System.
* [CompCert](https://compcert.org) - Formally verified compiler for C.
  * [download](https://compcert.org/download.html)
* [Bedrock](http://plv.csail.mit.edu/bedrock/) - Rocq (previously Coq) library for verification.
  * [tutorial pdf](http://plv.csail.mit.edu/bedrock/tutorial.pdf)
* [CakeML](https://github.com/CakeML/cakeml) - Verified implementation of a significant subset of Standard ML.
* [HACL*](https://github.com/hacl-star/hacl-star) - Verified cryptographic library written in F*. In maintenance mode.
* [Fiat Cryptography](https://github.com/mit-plv/fiat-crypto) - Generates correct-by-construction code for cryptographic primitives.
* [s2n-bignum](https://github.com/awslabs/s2n-bignum) - Big-number assembly routines for cryptography, each proved correct in HOL Light.
* [Perennial](https://github.com/mit-pdos/perennial) - Framework and proofs for verifying concurrent storage and distributed systems written in Go.
* [Verdi](https://github.com/uwplse/verdi) - Rocq framework for verifying distributed system implementations.
* [Anvil](https://github.com/anvil-verifier/anvil) - Framework for building and verifying Kubernetes controllers, based on Verus.
* [bedrock2](https://github.com/mit-plv/bedrock2) - Work-in-progress language and compiler for verified low-level programming.
* [Signal verification](https://github.com/google-deepmind/code-verification) - Lean 4 security proofs for the compiled AArch64 machine code of Signal's libsignal v0.105.4 in a command-line harness, under stated cryptographic idealizations.

#### Coverage

* [A Practical Approach to Coverage in Model Checking](https://www.cs.huji.ac.il/~ornak/publications/cav01.pdf) - Scientific paper.

#### Linting and Parsing

* [ivy-syntax-highlight](https://github.com/Consensys/ivy-syntax-highlight) (archived) - Bare minimum syntax highlight definitions (most likely incomplete) for the Ivy language.
* [tla-plus-model-checking-helper](https://github.com/JwP-O7O/tla-plus-model-checking-helper) - Pure Python CLI for statically linting TLA+ specifications, diagnosing TLC counterexamples with state-by-state variable diffs and lasso-loop analysis, generating `.cfg` files, and scaffolding distributed-systems patterns.
* [TLA+ for VS Code](https://github.com/tlaplus/vscode-tlaplus) - TLA+ language support for Visual Studio Code.

### Languages

* [Rattle](https://github.com/anthropics/rattle) - Anthropic's Rust-like verified programming language (research preview, unmaintained and not security audited): `requires`/`ensures` contracts with machine-checked proofs via the AnTT proof assistant, carried down to x86 bytes. Unofficial A-to-Z guide with examples: [awesome-rattle](https://github.com/Beig-Rules/awesome-rattle).
* [ivy](https://kenmcmil.github.io/ivy/) - Documentation of the Ivy language, listed above under formal verification tools.
* [Caml](https://caml.inria.fr/) - Caml is a general-purpose programming language, designed with program safety and reliability in mind. It is very expressive, yet easy to learn and use. Caml supports functional, imperative, and object-oriented programming styles. It has been developed and distributed by INRIA, a French research institute in computer science and applied mathematics, since 1985.
* [Tbench Zero](https://github.com/Tbench-AI/zero) - Apache-2.0 Z3-verified GPU kernel language that proves bounds, alignment, numerical preconditions, barrier uniformity, and shared-memory race freedom before compiling to standalone CUDA, AMD ROCm HIP, and CPU C11.
* [Una](https://una-lang.org) - Una is a verification-first programming language for code written by AI agents. Contracts (`requires`, `ensures`) are proven per function with Z3 through SMT-LIB, a solver `unknown` is an error, and capabilities and information-flow labels are checked at compile time.
* [BAIFAI](https://baifai.dev/) - Experimental, MIT-licensed functional language for code written by AI agents. Functions can carry preconditions, postconditions and termination measures, and `baifai build-total` refuses a module with the failing obligation or a counterexample when it cannot prove termination, freedom from traps and the contracts. Refinement down to the VM and native code is not proven.
* [Idris](https://idris-lang.org/) - General purpose pure functional programming language with dependent types.
  * [Idris docs](http://docs.idris-lang.org/en/latest/)
  * [Idris tutorial](http://docs.idris-lang.org/en/latest/tutorial/index.html#tutorial-index)
  * [Theorem proving with Idris tutorial](http://docs.idris-lang.org/en/latest/proofs/index.html)
* [Agda](https://wiki.portal.chalmers.se/agda/pmwiki.php) - Dependently typed functional programming language.
  * [Agda GitHub](https://github.com/agda/agda)
  * [Agda User Manual](https://agda.readthedocs.io/en/latest/)
* [Ur/Web](http://www.impredicative.com/ur/) - Ur plus a special standard library for dynamic web applications.
* [Haskell](https://www.haskell.org/) - An advanced, purely functional programming language.
* [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell-blog/) - Refines Haskell's types with logical predicates for compile-time property enforcement.
* [Elm](https://elm-lang.org/) - Type-safe functional programming language for declaratively creating web browser-based graphical user interfaces.
* [Dafny](https://github.com/dafny-lang/dafny) - Programming language with built-in specifications and an automated verifier.
* [F*](https://github.com/FStarLang/FStar) - Proof-oriented programming language.

## Hardware Verification

### Tools

#### Formal Verification

* [SymbiYosys](https://symbiyosys.readthedocs.io/en/latest/quickstart.html#prerequisites) - SymbiYosys is a front-end driver program for Yosys-based formal hardware verification flows. SymbiYosys provides flows for the following formal tasks: Bounded verification of safety properties (assertions), Unbounded verification of safety properties, Generation of test benches from cover statements, Verification of liveness properties.
* [ABC](https://github.com/berkeley-abc/abc) - ABC: System for Sequential Logic Synthesis and Formal Verification. ABC notably provides combinational equivalence checking (CEC) and sequential equivalence checking (SEQ) engines.
* [riscv-formal](https://github.com/YosysHQ/riscv-formal) - A re-usable formal verification framework for RISC-V CPU designs.
* [MCY](https://github.com/YosysHQ/mcy) - MCY is a new tool to help digital designers and project managers understand and improve testbench coverage. Given a self checking testbench, mcy generates 1000s of mutations by modifying individual signals in a post synthesis netlist. These mutations are then filtered using Formal Verification techniques, keeping only those that can cause an important change in the design's output. All mutated designs are run against the testbench to check that the testbench will detect and fail for a relevant mutation. The testbench can then be improved to get 100% complete coverage.
* [EBMC](http://www.cprover.org/ebmc/) - EBMC is a Model Checker for hardware designs. It includes both bounded and unbounded analysis, i.e., it can both discover bugs and is also able to prove the absence of bugs. It can read Netlists (ISCAS89 format), Verilog, System Verilog and SMV files. Properties can be given in LTL or a fragment of System Verilog Assertions.
* [rIC3](https://github.com/gipsyh/rIC3) - Hardware model checker based on the IC3 algorithm, for AIGER and BTOR2 models.
* [Pono](https://github.com/stanford-centaur/pono) - Extensible SMT-based model checker.
* [AVR](https://github.com/aman-goel/avr) - Property checker for state transition systems, based on equality abstraction.
* [EQY](https://github.com/YosysHQ/eqy) - Equivalence checking with Yosys.
* [UCLID5](https://github.com/uclid-org/uclid) - Integrated tool for modeling, verification and synthesis of computational systems.
* [Kami](https://github.com/mit-plv/kami) - Rocq platform for specifying hardware and verifying it modularly.
* [Sail](https://github.com/rems-project/sail) - Language for defining the instruction-set semantics of processors.
* [Sail RISC-V model](https://github.com/riscv/sail-riscv) - Formal specification of the RISC-V architecture, written in Sail.

#### Simulation

* [Verilator](https://www.veripool.org/verilator/) - Verilator is  "the fastest free Verilog HDL simulator". From a verification perspective it supports *line coverage*, *signal toggle coverage* and limited specification of *functional coverage* using SystemVerilog Assertions. It also allows one to write testbenches in C++ or SystemC.
* [Icarus Verilog](https://github.com/steveicarus/iverilog) - The excellent Icarus Verilog simulator. Slower than Verilator, but it supports full 4-state simulation (i.e. X's and Z's).
* [GHDL](https://github.com/ghdl/ghdl) - VHDL simulator.

#### Build Systems and Continuous Integration

* [LibreCores CI](https://github.com/librecores/librecores-ci-jenkins-server) (inactive since 2021) - LibreCores CI is a service, which provides Continuous Integration of projects being hosted on LibreCores. The objective of the service is to improve the contributor experience and to increase trust to projects by providing automated testing and health metrics of the projects.
* [FuseSoC](https://github.com/olofk/fusesoc) - FuseSoC is an award-winning package manager and a set of build tools for HDL (Hardware Description Language) code. Its main purpose is to increase reuse of IP (Intellectual Property) cores and be an aid for creating, building and simulating SoC solutions.
* [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) - Nightly builds of open-source digital design and verification tools for several platforms.

#### Test / Program / Code Generators

* [AAPG (Automated Assembly Program Generator)](https://gitlab.com/shaktiproject/tools/aapg) - Generator for assembly programs.
* [riscv-dv](https://github.com/chipsalliance/riscv-dv) - Instruction sequence generator for RISC-V.
* [rggen](https://github.com/rggen/rggen) - Code generation tool for configuration and status registers.
* [FORCE-RISCV](https://github.com/openhwfoundation/force-riscv) - Instruction sequence generator for RISC-V.

#### Coverage

* [covered](https://github.com/anders-code/verilog-covered) - Coverage analysis tool.

#### Linting and Parsing

* [svlint](https://github.com/dalance/svlint) - Linter for SystemVerilog.
* [sv-parser](https://github.com/dalance/sv-parser) - SystemVerilog parser.
* [Surelog](https://github.com/chipsalliance/Surelog) - SystemVerilog pre-processor and parser.
* [slang](https://github.com/MikePopoloski/slang) - SystemVerilog compiler and language services.
* [Verible](https://github.com/chipsalliance/verible) - SystemVerilog parser, style linter, formatter and language server.

#### Testbench Frameworks

* [cocotb](https://www.cocotb.org/) - Python based testbench environment for many simulators.
* [cocotb-coverage](https://cocotb-coverage.readthedocs.io) - Functional coverage and constrained randomization extensions for Cocotb.
* [fvutils/pyvsc](https://github.com/fvutils/pyvsc) - Python packages providing a library for verification stimulus and coverage.
* [chiselverify](https://github.com/chiselverify/chiselverify) - UVM-like verification for the Chisel HDL.
* [UVVM](https://github.com/UVVM/UVVM) - Universal VHDL Verification Methodology.
* [OSVVM](https://osvvm.org/) - Open Source VHDL Verification Methodology.
* [VUnit](https://vunit.github.io/) - Unit testing framework for VHDL/SystemVerilog.
* [V3](https://github.com/chengyinwu/V3) - Extensible framework for hardware verification and debugging. Academic project whose licence forbids commercial use and requires explicit permission.
* [ROHD Verification Framework](https://github.com/intel/rohd-vf) - Hardware verification framework upon ROHD for building and executing testbenches.
* [cocotb-vivado](https://github.com/themperek/cocotb-vivado) - Runs cocotb tests on Vivado designs with the XSim simulator.

#### Components / VIPs

* [uvm_axi](https://github.com/funningboy/uvm_axi) - AXI bus verification IP.
* [AXI Bus Formal VIP](https://github.com/ZipCPU/wb2axip/tree/master/bench/formal) - Formal bus properties for AXI4-Lite, Wishbone and other interfaces, for use with SymbiYosys.
* [AXI VIP](https://github.com/kumarrishav14/AXI) - Simulation-based verification IP for the AXI protocol.
* [AXI Bus Functional Model tvip-axi](https://github.com/taichi-ishitani/tvip-axi) - Functional model for AXI bus.
* [AXI SystemVerilog Modules and Verification Infrastructure](https://github.com/pulp-platform/axi) - SystemVerilog modules and verification infrastructure for AXI bus.
* [APB Bus Functional Model tvip-apb](https://github.com/taichi-ishitani/tvip-apb) - Functional model for APB bus.
* [USB 1.1 Test Suite](https://github.com/antmicro/usb-test-suite-testbenches) - Test suite for USB 1.1.
* [RISC-V-TLM](https://github.com/mariusmm/RISC-V-TLM) - A SystemC transaction level model of RISC-V.
* [cocotbext-axi](https://github.com/alexforencich/cocotbext-axi) - AXI interface models for cocotb.
* [cocotbext-eth](https://github.com/alexforencich/cocotbext-eth) - Ethernet interface models for cocotb.
* [cocotbext-pcie](https://github.com/alexforencich/cocotbext-pcie) - PCI Express simulation framework for cocotb.
* [wb2axip](https://github.com/ZipCPU/wb2axip) - Bus interconnects and bridges for AXI and Wishbone, most of them formally verified.

### Languages

* [Chisel](https://github.com/chipsalliance/chisel) - Hardware design language embedded in Scala.
* [Amaranth](https://github.com/amaranth-lang/amaranth) - Hardware definition language and toolchain based on Python.
* [Bluespec](https://github.com/B-Lang-org/bsc) - Compiler for the Bluespec hardware description language.
* [Clash](https://github.com/clash-lang/clash-compiler) - Compiler from Haskell to VHDL, Verilog and SystemVerilog.
* [SpinalHDL](https://github.com/SpinalHDL/SpinalHDL) - Hardware description language based on Scala that generates VHDL and Verilog.
* [Kôika](https://github.com/mit-plv/koika) - Core language for rule-based hardware design, formalized in Rocq.
* [Sparkle](https://github.com/Verilean/sparkle) - Hardware description language in Lean 4 that generates SystemVerilog, with proofs for the circuit shapes it supports.

## Blogs

* [Dan Gisselquist Formal Verification Blogs](https://zipcpu.com/formal/formal.html) - Blog posts on formal verification.
* [Verification Gentleman Blog](https://blog.verificationgentleman.com/) - Blog on verification topics.
* [Bits, Bytes and Gates](https://bitsbytesgates.com/) - Blog covering formal verification and hardware design.
* [Hillel Wayne](https://hillelwayne.com/tags/formal-methods) - Essays on formal methods in practice, including TLA+ and Alloy.
* [You Already Know Formal Methods](https://www.galois.com/articles/you-already-know-formal-methods) - Introductory article by Galois that relates everyday engineering skills to formal methods.

## Conferences

* [ORCONF](https://orconf.org) - Open Source Digital Design Conference.
* [OSDA](https://osda.gitlab.io) - Workshop on Open Source Design Automation.
* [CHIPS Alliance Workshop on Open Source Design Verification](https://www.chipsalliance.org) - Workshop on open source design verification.
* [Workshop on Open-Source EDA Technology (WOSET)](https://woset-workshop.github.io) - Workshop on open-source EDA technology.
* [CAV](https://conferences.i-cav.org/2026/) - International Conference on Computer Aided Verification.
* [TACAS](https://etaps.org/2026/conferences/tacas/) - Tools and Algorithms for the Construction and Analysis of Systems, part of ETAPS.
* [FMCAD](https://fmcad.org/FMCAD26/) - Formal Methods in Computer-Aided Design.
* [NASA Formal Methods](https://shemesh.larc.nasa.gov/NFM) - Annual symposium on formal methods for critical systems.
* [FM](https://www.fmeurope.org/symposia) - International Symposium on Formal Methods, organized by Formal Methods Europe.
* [ITP](https://drops.dagstuhl.de/entities/conference/itp) - Proceedings of the International Conference on Interactive Theorem Proving.
* [CPP](https://sigplan.org/Conferences/CPP/) - ACM SIGPLAN conference on Certified Programs and Proofs, co-located with POPL.
* [VMCAI](https://conf.researchr.org/series/VMCAI) - Verification, Model Checking, and Abstract Interpretation, co-located with POPL.

### Competitions

* [SV-COMP](https://sv-comp.sosy-lab.org/2026/) - Competition on Software Verification.
* [Hardware Model Checking Competition](https://hwmcc.github.io/2025) - Competition for hardware model checkers, with BTOR2 and AIGER tracks.
* [SMT-COMP](https://smt-comp.github.io) - Annual competition for SMT solvers.
* [VerifyThis](https://verifythis.github.io) - On-site program verification competition with three timed challenges.
* [VNN-COMP](https://arxiv.org/abs/2512.19007) - Report on the 2025 International Verification of Neural Networks Competition.

## Books

* [The Little Prover](https://mitpress.mit.edu/books/little-prover) - Introduction to inductive proofs for computer programs.
* [Certified Programming with Dependent Types](https://adam.chlipala.net/cpdt/) - Textbook on practical engineering with Rocq (previously Coq).
  * [Latest draft](https://adam.chlipala.net/cpdt/cpdt.pdf)
* [Software Foundations](https://softwarefoundations.cis.upenn.edu/) - Introduction to the mathematical underpinnings of reliable software.
  * [Vol. 1: Logical Foundations](https://softwarefoundations.cis.upenn.edu/lf-current/index.html)
  * [Vol. 2: Programming Language Foundations](https://softwarefoundations.cis.upenn.edu/plf-current/index.html)
  * [Vol. 3: Verified Functional Algorithms](https://softwarefoundations.cis.upenn.edu/vfa-current/index.html)
* [HoTT: Homotopy Type Theory: Univalent Foundations of Mathematics](https://homotopytypetheory.org/book/)
  * [pdf builds](https://github.com/HoTT/book/wiki/Nightly-Builds)
* [MCB: Mathematical Components](https://math-comp.github.io/mcb/)
* [Program Proofs](https://mitpressbookstore.mit.edu/book/9780262546232) - Textbook by K. Rustan M. Leino on specifying and proving programs in Dafny.
* [Concrete Semantics](https://concrete-semantics.in.tum.de) - Programming language semantics with Isabelle/HOL, by Tobias Nipkow and Gerwin Klein.
* [Formal Reasoning About Programs](https://github.com/achlipala/frap) - Adam Chlipala's book and Rocq code on proving programs correct.
* [Programming Language Foundations in Agda](https://plfa.github.io) - Introduction to programming language theory in Agda.
* [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) - Official introduction to proving theorems in Lean 4.
* [Mathematics in Lean](https://github.com/leanprover-community/mathematics_in_lean) - Tutorial on formalizing mathematics with Lean and mathlib.
* [The Hitchhiker's Guide to Logical Verification](https://github.com/lean-forward/logical_verification_2026) - Textbook on Lean 4 and logical verification, 2026 edition, as PDF with its Lean files.
* [Principles of Model Checking](https://mitpress.mit.edu/9780262026499/principles-of-model-checking/) - Textbook by Christel Baier and Joost-Pieter Katoen.
* [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) - Leslie Lamport's book on TLA+, with a tutorial and reference manual.

## Courses

* [DeepSpec Summer School](https://www.youtube.com/channel/UC5yB0ZRgc4A99ttkwer-dDw) - Videos about deep specification, Rocq (previously Coq) tutorials.
* Adam Chlipala Videos:
  * [Coming Soon Machine-Checked Mathematical Proofs in Everyday Software and Hardware Development](https://media.ccc.de/v/34c3-9105-coming_soon_machine-checked_mathematical_proofs_in_everyday_software_and_hardware_development)
  * [Lecture 1, OPLSS 2015](https://www.youtube.com/watch?v=ORKAy_CHDYM)
  * [Bedrock: A Software Development Ecosystem Inside a Proof Assistant](https://www.youtube.com/watch?v=BSyrp-iYBMo)
  * [Ur/Web: A Simple Model for Programming the Web](https://www.youtube.com/watch?v=J3XI6-aZZXk)
  * [Proof Engineering](https://www.youtube.com/watch?v=yXLeyANzAC4)
  * [Coq Proof Assistant and Its Applications to Programming-Language Semantics](https://www.youtube.com/playlist?list=PLt7hcIEdZLAnO7AawDQkHwE7RtwPDOFEc)
* [Type-Driven Development in Idris - Edwin Brady](https://www.youtube.com/watch?v=X36ye-1x_HQ)
* [Benjamin Pierce - Software Foundations Course](https://www.youtube.com/playlist?list=PLGCr8P_YncjUT7gXUVJWSoefQ40gTOz89)
* [Lean 4 from Scratch - Jannes Stubbemann](https://www.youtube.com/playlist?list=PLDYDbr2AVILY) - Beginner video course on Lean 4 in 29 short episodes, presented by an AI avatar, with [exercises](https://github.com/stubbi/lean-4-from-scratch).
* [Learning Automated Theorem Proving](https://cs.stackexchange.com/questions/820/learning-automated-theorem-proving) - Stackexchange post about learning.
* [Learn TLA+](https://www.learntla.com) - Free online guide to TLA+ for beginners.
* [Natural Number Game](https://adam.math.hhu.de) - Browser game that teaches Lean 4 by building up the natural numbers ([source](https://github.com/leanprover-community/NNG4)).
* [Systems Verification](https://tchajed.github.io/sys-verif-fa25/) - Course website from Fall 2025, by Tej Chajed.
* [TLA+ Examples](https://github.com/tlaplus/Examples) - Collection of TLA+ specifications of varying complexity.
* [BlockingQueue](https://github.com/lemmy/BlockingQueue) - TLA+ tutorial in which each git commit introduces a new concept.

## More

* [Curry-Howard](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence) - Direct relationship between computer programs and mathematical proofs.
* [Hoare logic](https://en.wikipedia.org/wiki/Hoare_logic) - Formal system for reasoning rigorously about the correctness of computer programs.
* [Designing A Theorem Prover (Paulson, Cambridge, 1990)](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-192.pdf)
* [Rolf Rolles Program Synthesis in Reverse Engineering](https://www.youtube.com/watch?v=mFjSbxV_1vw) - Assume you generate all possible programs.
* [The Open-Source seL4 Kernel. Military-Grade Security Through Mathematics - SFO17-417](https://www.youtube.com/watch?v=heSmrHzHcuM)
* [DARPA Hack Proof Drones](https://www.foxnews.com/tech/darpa-unveils-hack-proof-drone)
* [Pentagon Wants Unhackable Helicopters](https://www.engadget.com/2015-03-16-pentagon-wants-unhackable-helicopters.html)
* [Hacker-Proof Code Confirmed](https://www.quantamagazine.org/formal-verification-creates-hacker-proof-code-20160920/) - Computer scientists can prove certain programs to be error-free with the same certainty that mathematicians prove theorems.
* [CertiKOS enables creation of secure system kernels](https://www.zdnet.com/article/certikos-a-hacker-proof-os/) - Secure concurrent kernel for x86 and ARM.
* [seL4 Is Free – What Does This Mean For You?](https://www.youtube.com/watch?v=lRndE7rSXiI)
* [From L3 to seL4: What Have We Learnt in 20 Years of L4 Microkernels?](https://www.youtube.com/watch?v=RdoaFc5-1Rk)
* [seL4 introduction: Capability--based Access Model](https://www.youtube.com/watch?v=x3P6Y6VO0UI) - Chinese, translation?
* [seL4 playlist](https://www.youtube.com/playlist?list=PL8UO9ZG39Nx43YCAKGCtj9Rb6p2_3utdc)
* [Creating drones that can't be hacked](https://www.youtube.com/watch?v=4oONdV5RYp8)
* [HACMS: Protecting Military Systems from Hackers](https://www.youtube.com/watch?v=OyqNpn6JpBk)
* [Awesome Proofs](https://ukituki.github.io/awesome-proofs/) - Directory of public Lean 4 projects applied to law, finance, physics, AI and software, with scope notes and CC0 data.
* [practical-fm](https://github.com/ligurio/practical-fm) - List of companies that use formal methods.
* [awesome-provable](https://github.com/awesomo4000/awesome-provable) - Links on formal methods and provable code.
* [awesome-coq](https://github.com/rocq-community/awesome-coq) - Libraries, plugins, tools and verification projects for Rocq.
* [awesome-rust-formalized-reasoning](https://github.com/newca12/awesome-rust-formalized-reasoning) - Formal reasoning projects for or written in Rust.
* [awesome-open-hardware-verification](https://github.com/ben-marshall/awesome-open-hardware-verification) - Free and open-source hardware verification tools and frameworks.
* [HDL awesome](https://github.com/hdl/awesome) - Resources for hardware design and verification. Not actively maintained.
* [Ethereum formal verification overview](https://github.com/leonardoalt/ethereum_formal_verification_overview) - Overview of formal verification projects in the Ethereum ecosystem.
* [HACMS](https://www.darpa.mil/research/programs/high-assurance-cyber-military-systems) - High-Assurance Cyber Military Systems.
  * [DARPA on formal methods](https://www.darpa.mil/research/research-spotlights/formal-methods)
* [Genode](https://genode.org/) - Novel OS architecture.
