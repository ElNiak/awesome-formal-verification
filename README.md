# Awesome Formal Verification [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

A curated collection of formal verification tools, languages, verified systems, research papers, and learning resources for proving that software and hardware behave correctly.

Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Getting Started](#getting-started)
- [Theorem Provers](#theorem-provers)
- [SMT / SAT Solvers](#smt--sat-solvers)
- [Program Verification](#program-verification)
- [Model Checkers](#model-checkers)
- [Specification Languages & Frameworks](#specification-languages--frameworks)
- [Hardware Verification](#hardware-verification)
- [Smart Contract Verification](#smart-contract-verification)
- [Verified Systems & Case Studies](#verified-systems--case-studies)
- [AI for Formal Verification](#ai-for-formal-verification)
- [Learning Resources](#learning-resources)
- [Research](#research)
- [Conferences & Events](#conferences--events)

## Getting Started

| If you want to verify             | Start with                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| Rust code                         | Kani for automated bounded checking; Verus or Creusot for full functional correctness |
| C code                            | Frama-C with ACSL annotations, or CBMC for bounded model checking                     |
| Distributed systems and protocols | TLA+ with the Learn TLA+ tutorial, then Apalache for symbolic checking                |
| Hardware (RTL)                    | SymbiYosys with the ZipCPU tutorials                                                  |
| Mathematics                       | Lean 4 with Theorem Proving in Lean 4 and Mathlib                                     |
| Programming language theory       | Rocq with Software Foundations, or Agda with PLFA                                     |
| Smart contracts                   | Certora Prover for EVM; Kontrol for Foundry projects                                  |

### Terminology

| Term        | Meaning                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------------ |
| Interactive | The user writes the proof step by step, with tactic support                                      |
| Auto-active | The user writes specifications and invariants; an SMT solver discharges the proofs               |
| Automated   | No annotations are needed beyond the property to check                                           |
| Theories    | Logics a solver accepts; quantifiers and nonlinear integer arithmetic are undecidable in general |
| Language    | The user-facing language, followed by the implementation language when they differ               |

## Theorem Provers

| Name                                           | Description                                                                                       | Logic                                                          | Automation                        | Language            | Domain                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------- | ------------------- | --------------------------------------------------- |
| [Rocq](https://rocq-prover.org/)               | Proof assistant for interactive development of formal proofs (formerly Coq)                       | Calculus of Inductive Constructions                            | Interactive                       | Rocq / OCaml        | Software, math, PL theory                           |
| [Lean 4](https://lean-lang.org/)               | Dependently typed theorem prover with fast elaboration                                            | Dependent type theory                                          | Interactive + tactics             | Lean                | Math, software, compilers                           |
| [Isabelle](https://isabelle.in.tum.de/)        | Generic proof assistant with powerful automation (Sledgehammer)                                   | Higher-order logic                                             | Interactive + automated           | Isabelle/ML         | Software, math, security                            |
| [Agda](https://github.com/agda/agda)           | Dependently typed functional language and proof assistant                                         | Dependent types                                                | Interactive                       | Agda / Haskell      | PL theory, math                                     |
| [HOL4](https://hol-theorem-prover.org/)        | Proof assistant for higher-order logic                                                            | HOL                                                            | Interactive                       | Standard ML         | Compilers (CakeML), ISA and binary code, hardware   |
| [Metamath](https://us.metamath.org/)           | Minimalist framework for formalizing mathematics                                                  | Logic-agnostic (set.mm: ZFC)                                   | Interactive                       | Metamath / C        | Mathematics                                         |
| [F*](https://github.com/FStarLang/FStar)       | Dependently typed language for program verification and crypto                                    | Dependent types                                                | SMT-backed                        | F*                  | Crypto (HACL*), TLS, parsers, systems               |
| [Idris 2](https://idris-lang.org/)             | General-purpose language with dependent types                                                     | Dependent types                                                | Interactive                       | Idris               | PL research, theorem proving                        |
| [ACL2](https://www.cs.utexas.edu/~moore/acl2/) | Theorem prover for an applicative subset of Common Lisp, with automated induction                 | First-order logic of total recursive functions                 | Automated + interactive           | ACL2 / Common Lisp  | Microprocessors, hardware, software                 |
| [HOL Light](https://hol-light.github.io/)      | Proof assistant for higher-order logic with a small trusted kernel                                | HOL                                                            | Interactive                       | OCaml               | Math (Flyspeck), floating-point, cryptographic code |
| [PVS](https://pvs.csl.sri.com/)                | Specification and verification system with predicate subtypes and decision procedures             | Higher-order logic with predicate subtypes and dependent types | Interactive + decision procedures | PVS / Common Lisp   | Aerospace (NASA), algorithms, hardware              |
| [Mizar](https://mizar.uwb.edu.pl/)             | Proof checker for mathematics written in a declarative style, with the Mizar Mathematical Library | Tarski–Grothendieck set theory                                 | Interactive                       | Mizar / Free Pascal | Mathematics                                         |

### Automated Theorem Provers

Automated theorem provers search for proofs without user interaction, typically on first-order problems stated in TPTP. SMT solvers such as Z3 and cvc5 also support quantifiers and are listed under SMT / SAT Solvers.

| Name                                          | Description                                                                                               | Logic                                                           | Input         | Language | Typical Use                                  |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------- | -------- | -------------------------------------------- |
| [Vampire](https://github.com/vprover/vampire) | First-order theorem prover with awards at CASC and SMT-COMP                                               | First-order logic with theories (arithmetic, arrays, datatypes) | TPTP, SMT-LIB | C++      | Mathematics, hammers (Isabelle Sledgehammer) |
| [E](https://github.com/eprover/eprover)       | Equational theorem prover for first-order logic                                                           | First-order logic with equality; monomorphic HOL (optional)     | TPTP, LOP     | C        | Hammers (Isabelle Sledgehammer)              |
| [Prover9](https://prover9.org)                | Resolution prover bundled with the Mace4 finite model finder; successor of Otter, maintained as LADR-2026 | First-order and equational logic                                | LADR          | C        | Algebra, counterexample search               |

## SMT / SAT Solvers

| Name                                                | Description                                                                                      | Input                   | Theories                                                                              | Language   | Typical Use                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------- | ------------------------------------------------------------------------------------- | ---------- | ------------------------------------ |
| [Z3](https://github.com/Z3Prover/z3)                | High-performance SMT solver from Microsoft Research                                              | SMT-LIB                 | Linear and nonlinear arithmetic, bit-vectors, arrays, strings, quantifiers            | C++ / APIs | Program analysis, symbolic execution |
| [cvc5](https://github.com/cvc5/cvc5)                | SMT solver supporting many theories and proof production                                         | SMT-LIB, SyGuS-IF       | Arithmetic, bit-vectors, arrays, strings, sets, quantifiers                           | C++        | Verification, synthesis              |
| [Yices 2](https://github.com/SRI-CSL/yices2)        | Efficient SMT solver for software verification                                                   | SMT-LIB, Yices language | Linear and nonlinear arithmetic (MCSAT), bit-vectors, arrays, uninterpreted functions | C          | BMC, invariant generation            |
| [Bitwuzla](https://github.com/bitwuzla/bitwuzla)    | SMT solver for bit-precise reasoning, successor of Boolector                                     | SMT-LIB, BTOR2          | Bit-vectors, floating-point, arrays, uninterpreted functions                          | C++        | Hardware, low-level code             |
| [Boolector](https://github.com/Boolector/boolector) | SMT solver for bit-vectors, arrays and uninterpreted functions (archived; succeeded by Bitwuzla) | SMT-LIB, BTOR, BTOR2    | Bit-vectors, arrays, uninterpreted functions                                          | C          | Hardware, low-level code             |
| [MiniSat](https://github.com/niklasso/minisat)      | Minimalist SAT solver (unmaintained; widely used as an embeddable reference)                     | CNF                     | Propositional                                                                         | C++        | BMC, planning, scheduling            |
| [Kissat](https://github.com/arminbiere/kissat)      | State-of-the-art CDCL SAT solver                                                                 | CNF                     | Propositional                                                                         | C          | Competition-grade SAT solving        |
| [CaDiCaL](https://github.com/arminbiere/cadical)    | CDCL SAT solver designed to be easy to understand and extend, with incremental solving           | CNF                     | Propositional                                                                         | C++        | Embedded solving (Lean's bv_decide)  |
| [STP](https://github.com/stp/stp)                   | Simple Theorem Prover for bit-vectors, arrays and floating-point                                 | SMT-LIB                 | Bit-vectors, arrays, floating-point                                                   | C++        | Symbolic execution (KLEE)            |

## Program Verification

| Name                                                            | Description                                                                                 | Approach                                                                | Target Language                              | Automation              | Output                                            |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------- | ----------------------- | ------------------------------------------------- |
| [Dafny](https://github.com/dafny-lang/dafny)                    | Verification-aware programming language with built-in verifier                              | Deductive                                                               | Dafny                                        | Auto-active             | Verified programs                                 |
| [Boogie](https://github.com/boogie-org/boogie)                  | Intermediate verification language and verifier used as a back end by Dafny and other tools | Deductive (VC generation)                                               | Boogie IVL                                   | SMT                     | Proof obligations                                 |
| [Why3](https://why3.org/)                                       | Platform for deductive program verification via VC generation                               | Deductive                                                               | WhyML                                        | SMT + provers           | Proof obligations                                 |
| [Frama-C](https://frama-c.com/)                                 | Extensible platform for analyzing C programs                                                | Abstract interpretation, deductive                                      | C                                            | Plugin-dependent        | Annotations, proofs                               |
| [CBMC](https://github.com/diffblue/cbmc)                        | Bounded model checker for C and C++ (Java bytecode via the companion JBMC)                  | BMC                                                                     | C, C++                                       | Automated               | Counterexamples                                   |
| [Cameleer](https://github.com/ocaml-gospel/cameleer)            | Deductive verifier for OCaml programs using GOSPEL specs                                    | Deductive                                                               | OCaml                                        | SMT + interactive       | Proof obligations                                 |
| [Verus](https://github.com/verus-lang/verus)                    | Verification tool for Rust using SMT and linear types                                       | Deductive                                                               | Rust                                         | Auto-active             | Verified programs                                 |
| [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell/) | Refinement types for Haskell programs                                                       | Refinement types                                                        | Haskell                                      | Auto-active             | Type-level proofs                                 |
| [SPARK](https://github.com/AdaCore/spark2014)                   | Ada subset with contracts, verified by the open-source GNATprove                            | Deductive                                                               | Ada/SPARK                                    | Automated + interactive | Absence of runtime errors, functional correctness |
| [Viper](https://www.pm.inf.ethz.ch/research/viper.html)         | Verification infrastructure for permission-based reasoning                                  | Permission-based (implicit dynamic frames)                              | Viper IVL (front-ends for Rust, Go, Python)  | Automated               | Verified heap-manipulating programs               |
| [Prusti](https://github.com/prusti/prusti)                      | Static verifier for Rust based on Viper                                                     | Deductive                                                               | Rust                                         | Auto-active             | Panic/overflow freedom, functional correctness    |
| [Kani](https://github.com/model-checking/kani)                  | Rust model checker built on CBMC                                                            | BMC                                                                     | Rust                                         | Automated               | Counterexamples                                   |
| [Creusot](https://github.com/creusot-rs/creusot)                | Deductive verifier for Rust using Why3                                                      | Deductive                                                               | Rust                                         | Auto-active             | Functional correctness                            |
| [Aeneas](https://github.com/AeneasVerif/aeneas)                 | Translates safe Rust into pure functional models for verification in a proof assistant      | Functional translation                                                  | Rust                                         | Interactive             | Models in Lean, Rocq, F*, HOL4                    |
| [VeriFast](https://github.com/verifast/verifast)                | Modular verifier for C, Rust, and Java programs                                             | Separation logic (symbolic execution)                                   | C, Rust, Java                                | Auto-active             | Memory safety, functional correctness             |
| [KeY](https://key-project.org/)                                 | Deductive verifier for Java programs specified in JML                                       | Deductive (Java dynamic logic)                                          | Java                                         | Automated + interactive | Functional correctness                            |
| [ESBMC](https://github.com/esbmc/esbmc)                         | SMT-based context-bounded model checker for single- and multi-threaded programs             | BMC                                                                     | C, C++, CUDA, Kotlin, Python, Rust, Solidity | Automated               | Counterexamples                                   |
| [CPAchecker](https://cpachecker.sosy-lab.org/)                  | Configurable software-verification platform                                                 | Configurable program analysis (predicate abstraction, k-induction, BMC) | C                                            | Automated               | Counterexamples, correctness witnesses            |
| [BuildLang](https://github.com/HarperZ9/buildlang)              | Systems programming language with built-in contract verifier and proof certificates         | Deductive, algebraic e-graph equivalence                                | BuildLang                                    | Automated               | Proof certificates, counterexamples               |

## Model Checkers

| Name                                                | Description                                                                            | Model Type                   | Properties                                | Language    | Domain                              |
| --------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------- | ----------------------------------------- | ----------- | ----------------------------------- |
| [TLA+](https://github.com/tlaplus/tlaplus)          | Specification language and model checker for concurrent systems                        | State machines               | Safety, liveness                          | TLA+        | Distributed systems, protocols      |
| [Alloy](https://alloytools.org/)                    | Relational modeling language with SAT-based analyzer                                   | Relational                   | Structural, temporal (LTL, since Alloy 6) | Alloy       | Software design, architecture       |
| [SPIN](https://spinroot.com/)                       | Model checker for multi-threaded software and protocols                                | Concurrent processes         | Assertions, LTL, deadlocks, progress      | Promela / C | Concurrent software                 |
| [UPPAAL](https://uppaal.org/)                       | Tool for timed automata and real-time systems                                          | Timed automata               | Timed properties                          | UPPAAL      | Real-time, embedded                 |
| [PRISM](https://www.prismmodelchecker.org/)         | Probabilistic model checker for stochastic systems                                     | DTMC, CTMC, MDP, PTA, POMDP  | Probabilistic                             | PRISM       | Security, biology, protocols        |
| [Storm](https://www.stormchecker.org/)              | Probabilistic model checker with a C++ core and Python bindings                        | DTMC, CTMC, MDP, MA, POMDP   | Probabilistic                             | PRISM, JANI | Reliability, randomized protocols   |
| [nuXmv](https://nuxmv.fbk.eu/)                      | Extension of NuSMV for symbolic model checking of finite- and infinite-state systems   | Transition systems           | CTL, LTL, invariants, PSL                 | SMV         | Hardware, software                  |
| [Ivy](https://github.com/kenmcmil/ivy)              | Language and tool for interactive verification of distributed protocols                | Transition systems           | Safety, liveness                          | Ivy         | Distributed protocols               |
| [Apalache](https://github.com/apalache-mc/apalache) | Symbolic model checker for TLA+ and Quint specifications                               | State machines (SMT-encoded) | Safety, bounded liveness                  | TLA+, Quint | Distributed systems                 |
| [mCRL2](https://mcrl2.org/)                         | Toolset for modelling and analysing concurrent systems in a process algebra with data  | Process algebra (LTS)        | Modal mu-calculus                         | mCRL2       | Protocols, concurrent systems       |
| [P](https://github.com/p-org/P)                     | State-machine language for modelling and checking distributed systems, used across AWS | Communicating state machines | Safety, liveness                          | P           | Distributed systems, cloud services |

## Specification Languages & Frameworks

- [K Framework](https://kframework.org/) - Rewrite-based executable semantics framework for defining programming languages and verifying programs.
- [ACSL](https://frama-c.com/html/acsl.html) - ANSI/ISO C Specification Language used by Frama-C and other C verifiers.
- [JML](https://www.openjml.org/) - Java Modeling Language for specifying behavior of Java programs.
- [Gospel](https://ocaml-gospel.github.io/gospel/) - Tool-agnostic behavioral specification language for OCaml, used for deductive verification and runtime checking.
- [Sail](https://github.com/rems-project/sail) - Language for specifying instruction set architectures (ISAs).
- [Quint](https://github.com/quint-co/quint) - Executable specification language based on the temporal logic of actions (TLA), with a simulator and model checking through Apalache.
- [Event-B](https://wiki.event-b.org/) - Formal method for system-level modelling by stepwise refinement and proof, supported by the Rodin platform.
- [Iris](https://iris-project.org/) - Higher-order concurrent separation logic framework implemented and verified in Rocq.
- [VST](https://vst.cs.princeton.edu/) - Verified Software Toolchain: separation logic for C programs in Rocq, proved sound with respect to CompCert.

## Hardware Verification

| Name                                                    | Description                                                                                       | Approach                                   | Input                                                    | Automation     | Domain          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------- | -------------- | --------------- |
| [SymbiYosys](https://github.com/YosysHQ/sby)            | Front-end for Yosys-based formal hardware verification flows                                      | BMC, k-induction, PDR/IC3, cover, liveness | Verilog, SystemVerilog (full SVA and VHDL via Tabby CAD) | Automated      | RTL designs     |
| [Yosys](https://github.com/YosysHQ/yosys)               | Open synthesis suite with formal verification support                                             | SMT, SAT                                   | Verilog, SystemVerilog (synthesizable subset)            | Semi-automated | RTL, netlists   |
| [riscv-formal](https://github.com/YosysHQ/riscv-formal) | Reusable formal verification framework for RISC-V CPU designs                                     | BMC, induction                             | Verilog, SystemVerilog (SVA)                             | Semi-automated | CPU cores       |
| [ABC](https://github.com/berkeley-abc/abc)              | System for sequential logic synthesis and formal verification                                     | CEC, SEC, BMC, PDR/IC3, interpolation      | AIGER, BLIF, BENCH, structural Verilog                   | Automated      | Gate-level      |
| [EBMC](https://www.cprover.org/ebmc/)                   | Model checker for hardware designs (Verilog, SystemVerilog, SMV)                                  | BMC, k-induction, IC3, BDD                 | Verilog, SystemVerilog, SMV                              | Automated      | RTL             |
| [rIC3](https://github.com/gipsyh/rIC3)                  | Hardware model checker; first place in the bit-level and word-level tracks of HWMCC 2024 and 2025 | IC3/PDR, BMC, portfolio                    | AIGER, BTOR2, RTL via Yosys                              | Automated      | RTL, gate-level |

### Simulation & Testbenches

- [cocotb](https://www.cocotb.org/) - Python-based testbench framework for HDL simulators.
- [Verilator](https://www.veripool.org/verilator/) - Fast Verilog simulator with assertion and coverage support.
- [chiselverify](https://github.com/chiselverify/chiselverify) - UVM-like verification library for Chisel HDL.

## Smart Contract Verification

- [Certora Prover](https://github.com/Certora/CertoraProver) - Formal verification tool for EVM, Solana, and Stellar smart contracts, with specifications written in CVL (open source since 2025).
- [Slither](https://github.com/crytic/slither) - Static analysis framework for Solidity, often used alongside formal verification workflows.
- [Mythril](https://github.com/ConsenSysDiligence/mythril) - Security analysis tool for EVM bytecode using symbolic execution.
- [Halmos](https://github.com/a16z/halmos) - Symbolic testing tool for EVM smart contracts, compatible with Foundry tests.
- [HEVM](https://github.com/argotorg/hevm) - Symbolic execution engine for EVM bytecode.
- [Solc-verify](https://github.com/SRI-CSL/solidity) - Solidity compiler extension for SMT-based verification via Boogie (supports Solidity up to 0.7; inactive since 2021).
- [VeriSol](https://github.com/microsoft/verisol) - Formal correctness analyzer for Solidity via Boogie translation (archived; no longer actively maintained since 2021).
- [Kontrol](https://github.com/runtimeverification/kontrol) - Formal verification for Solidity using K Framework semantics (KEVM) and Foundry.
- [Verity](https://github.com/lfglabs-dev/verity) - Lean 4 framework for formally specified and verified smart contracts.
- [Move Prover (Aptos)](https://github.com/aptos-labs/aptos-core/tree/main/third_party/move/move-prover) - Formal verification for Move smart contracts on Aptos.
- [Sui Prover](https://github.com/asymptotic-code/sui-prover) - Formal verification tool for Move smart contracts on Sui, built on Boogie and Z3.

## Verified Systems & Case Studies

- [seL4](https://sel4.systems/) - Microkernel with end-to-end proof of implementation correctness and security enforcement.
- [CompCert](https://compcert.org/) - Formally verified optimizing compiler for almost all of the C language (ISO C 2011).
- [CertiKOS](https://flint.cs.yale.edu/certikos/) - Certified concurrent OS kernel with verified C compiler toolchain.
- [Ironclad / IronFleet](https://github.com/microsoft/Ironclad) - Verified distributed systems and applications in Dafny (Microsoft Research).
- [miTLS](https://github.com/project-everest/mitls-fstar) - Partially verified reference implementation of TLS 1.3 in F* (verified record layer).
- [HACMS](https://www.darpa.mil/research/programs/high-assurance-cyber-military-systems) - Completed DARPA program that applied formal methods, including seL4, to high-assurance software for unmanned vehicles.
- [HACL* / EverCrypt](https://github.com/hacl-star/hacl-star) - Verified cryptographic library in F* (HACL*) with the EverCrypt provider that combines it with Vale verified assembly.
- [Vale](https://github.com/project-everest/vale) - Tool for generating verified assembly language.
- [CakeML](https://github.com/CakeML/cakeml) - Verified implementation of a significant subset of Standard ML, with a compiler proved correct in HOL4.
- [Fiat Cryptography](https://github.com/mit-plv/fiat-crypto) - Synthesizes correct-by-construction code for cryptographic primitives, with proofs in Rocq.
- [s2n-bignum](https://github.com/awslabs/s2n-bignum) - Integer arithmetic routines for cryptography in x86_64 and ARM machine code, each with a machine-checked proof in HOL Light (AWS).

### Formalized Mathematics

- [Four Color Theorem](https://github.com/rocq-community/fourcolor) - Rocq proof of the four color theorem, originally developed by Georges Gonthier.
- [Flyspeck](https://github.com/hol-light-family/Flyspeck) - Formal proof of the Kepler conjecture in HOL Light, completed in 2014.
- [Liquid Tensor Experiment](https://github.com/leanprover-community/lean-liquid) - Lean 3 formalization of a theorem of Clausen and Scholze on liquid vector spaces, posed as a challenge by Peter Scholze (completed 2022).
- [Fermat's Last Theorem](https://github.com/ImperialCollegeLondon/FLT) - Ongoing project, led by Kevin Buzzard, to formalize a proof of Fermat's Last Theorem in Lean.
- [Equational Theories Project](https://github.com/teorth/equational_theories) - Collaborative project, started by Terence Tao, mapping the 22 million implications between 4,694 equational laws of magmas, with proofs checked in Lean.

## AI for Formal Verification

### Libraries & Tools

- [Mathlib](https://github.com/leanprover-community/mathlib4) - Community library of formalized mathematics for Lean 4, and the main training corpus for AI provers.
- [ATLAS](https://github.com/facebookresearch/atlas-lean) - Lean 4 library of mathematics, theoretical computer science, and physics generated by LLM agents with Meta's AutoformBot autoformalization pipeline (license restricts use for training or evaluating ML models).
- [Stacks Project in Lean](https://github.com/AxiomMath/Stacks) - Lean 4 formalization of the Stacks Project on algebraic geometry, built on Mathlib, with a human-reviewed tier and a tier written by AI agents (Axiom).
- [CFSG in Lean](https://github.com/AxiomMath/CFSG) - Lean 4 formalization of the classification of finite simple groups, following the first-generation proof, produced by AI agents directed by Axiom's engineers and mathematicians.
- [Tau Ceti](https://github.com/TauCetiProject/TauCeti) - Lean library downstream of Mathlib, written by AI contributors under human-directed roadmaps and adversarial review (incubated by the Lean FRO and the Mathlib Initiative).
- [LeanDojo](https://github.com/lean-dojo/LeanDojo) - Toolkit for extracting training data from Lean projects and letting models interact with Lean programmatically.
- [Lean Copilot](https://github.com/lean-dojo/LeanCopilot) - Runs LLMs inside Lean 4 to suggest tactics, search for proofs, and select premises.
- [AutoformBot](https://github.com/facebookresearch/autoform-bot) - Multi-agent autoformalization tool, packaged as a plugin for coding assistants, that turns papers or notes into Lean 4 formalizations; used to build ATLAS (Meta).
- [AXLE](https://axle.axiommath.ai/) - Cloud API for checking, repairing, and transforming Lean 4 proofs, with a Python client and an MCP server for AI agents (Axiom; free API key).
- [axplorer](https://github.com/AxiomMath/axplorer) - Framework that alternates transformer training with local search to find extremal constructions in combinatorics, extending PatternBoost (Axiom).
- [Lean4Proof](https://lean4proof.vercel.app/) - Agent that turns a math problem in plain language or a Lean theorem into a Lean 4 proof checked by Lean, with desktop, web, and command-line interfaces (by the maintainer of this list).

### Models & Results

- [OpenAI math collection](https://github.com/openai/math) - Mathematical manuscripts produced by an internal OpenAI model on open research problems, with Lean formalizations for part of the results; unformalized results are not independently verified.
- [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) - Open-weight language model for theorem proving in Lean 4, trained with reinforcement learning on subgoal decomposition.
- [AlphaProof](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) - DeepMind's reinforcement-learning system for proving competition problems in Lean (silver-medal level at IMO 2024).
- [AxiomProver](https://github.com/AxiomMath/IMO2026) - Axiom's autonomous multi-agent prover for Lean 4, with formal solutions to all six IMO 2026 problems and all twelve Putnam 2025 problems (eight within the exam time).
- [Goedel-Prover-V2](https://github.com/Goedel-LM/Goedel-Prover-V2) - Open-source Lean 4 prover models (8B and 32B) trained with scaffolded data synthesis and verifier-guided self-correction.
- [Kimina-Prover](https://github.com/MoonshotAI/Kimina-Prover-Preview) - Reasoning models for Lean 4 theorem proving trained with large-scale reinforcement learning (Project Numina and Kimi team).
- [Seed-Prover](https://github.com/ByteDance-Seed/Seed-Prover) - ByteDance Seed's Lean 4 proving systems; Seed-Prover 1.0 solved four of six IMO 2025 problems during the contest, and Seed-Prover 1.5 reports 88% on PutnamBench.

### Benchmarks

- [miniF2F](https://github.com/openai/miniF2F) - Olympiad-level formal mathematics benchmark in Lean, Isabelle, and Metamath (archived; still the standard reference set).
- [PutnamBench](https://github.com/trishullab/PutnamBench) - Putnam competition problems formalized in Lean 4, Isabelle, and Rocq.
- [DafnyBench](https://github.com/sun-wendy/DafnyBench) - Benchmark of Dafny programs for evaluating LLMs on software verification.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) - Open mathematical conjectures stated in Lean 4 with Mathlib, intended as a benchmark for automated provers and autoformalization (Google DeepMind).
- [Lean Eval](https://github.com/leanprover/lean-eval) - Formal mathematics benchmark whose submissions are checked by the comparator tool against trusted Lean statements, with a public leaderboard.
- [Verina](https://github.com/sunblaze-ucb/verina) - Benchmark for verifiable code generation in Lean 4, covering code, specification, and proof generation.

## Learning Resources

### Books

- [Software Foundations](https://softwarefoundations.cis.upenn.edu/) - Interactive textbook series on Rocq/Coq and PL theory (Pierce et al.).
- [Certified Programming with Dependent Types](http://adam.chlipala.net/cpdt/) - Practical engineering with Rocq/Coq (Adam Chlipala).
- [The Little Prover](https://mitpress.mit.edu/books/little-prover) - Gentle introduction to inductive proofs (Friedman & Eastlund).
- [Concrete Semantics](http://concrete-semantics.org/) - Semantics course using Isabelle (Nipkow & Klein).
- [Programming Language Foundations in Agda](https://plfa.github.io/) - Introduction to programming language theory using the proof assistant Agda (Wadler, Kokke & Siek).
- [Homotopy Type Theory: Univalent Foundations of Mathematics](https://homotopytypetheory.org/book/) - Research-level text on homotopy type theory and univalent foundations (The Univalent Foundations Program, 2013).
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) - Tutorial on formalizing mathematics with Lean 4 and Mathlib (Avigad & Massot).
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) - Introduction to Lean 4 as a programming language (Christiansen).
- [The Hitchhiker's Guide to Logical Verification](https://github.com/lean-forward/logical_verification_2025) - Course textbook on interactive theorem proving and program verification in Lean 4 (Baanen, Bentkamp, Blanchette et al., 2025 edition).
- [The Mechanics of Proof](https://hrmacbeth.github.io/math2001/) - Introduction to writing proofs, on paper and in Lean 4 (Macbeth).
- [Program Proofs](https://www.program-proofs.com/) - Introduction to reasoning about programs with Dafny (Leino, MIT Press 2023).
- [Principles of Model Checking](https://mitpress.mit.edu/9780262026499/principles-of-model-checking/) - Textbook on the theory and algorithms of model checking (Baier & Katoen, MIT Press 2008).
- [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) - Book on the TLA+ language and tools, free to download (Lamport, 2002).

### Courses & Tutorials

- [DeepSpec Summer School](https://www.youtube.com/channel/UC5yB0ZRgc4A99ttkwer-dDw) - Lectures on deep specification and interactive theorem proving.
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) - Official Lean 4 tutorial.
- [Proving Is Programming: Lean 4 from First Principles](https://github.com/hohieuai/awesome-formal-verification/tree/main/proving-is-programming) - Slide deck (PDF) on Lean 4 adapted from Theorem Proving in Lean 4, with added background and worked examples (hosted in this repository; Apache-2.0).
- [Learn TLA+](https://learntla.com/) - Practical introduction to TLA+ for system design.
- [Dan Gisselquist's Formal Verification Blog](https://zipcpu.com/formal/formal.html) - Hands-on FPGA/RTL formal verification tutorials.
- [Software Foundations in Coq (Pierce, OPLSS 2012)](https://www.cs.uoregon.edu/research/summerschool/summer12/curriculum.html) - Video lectures from the Oregon Programming Languages Summer School.
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) - Browser game that teaches Lean 4 proofs by building the natural numbers from Peano's axioms.
- [The TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) - Video lectures on TLA+ by Leslie Lamport.

## Research

- [Propositions as Types](https://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf) - Accessible survey of the Curry–Howard correspondence between proofs and programs (Wadler, CACM 2015).
- [An Axiomatic Basis for Computer Programming](https://doi.org/10.1145/363235.363259) - Introduces Hoare logic for program correctness (Hoare, CACM 1969).
- [seL4: Formal Verification of an OS Kernel](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf) - First machine-checked proof of functional correctness of a general-purpose OS kernel, from abstract specification down to C (Klein et al., SOSP 2009).
- [Formal Verification of a Realistic Compiler](https://xavierleroy.org/publi/compcert-CACM.pdf) - Overview of CompCert, a C compiler with a machine-checked proof of semantic preservation (Leroy, CACM 2009).
- [A Calculus of Mobile Processes, Part I](https://www.lfcs.inf.ed.ac.uk/reports/89/ECS-LFCS-89-85/) - Pi-calculus foundation for reasoning about concurrent systems (Milner, Parrow & Walker, 1989).
- [Model Checking](https://mitpress.mit.edu/9780262038836/model-checking/) - Foundational textbook on model checking (Clarke, Grumberg & Peled, MIT Press 1999; 2nd edition with Kroening & Veith, 2018).
- [The Temporal Logic of Programs](https://doi.org/10.1109/SFCS.1977.32) - Introduces temporal logic for reasoning about concurrent and reactive programs (Pnueli, FOCS 1977).
- [Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints](https://www.di.ens.fr/~cousot/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf) - Foundation of sound static analysis by abstract interpretation (Cousot & Cousot, POPL 1977).
- [Symbolic Model Checking without BDDs](https://doi.org/10.1007/3-540-49059-0_14) - Introduces bounded model checking with SAT solvers (Biere, Cimatti, Clarke & Zhu, TACAS 1999).
- [Separation Logic: A Logic for Shared Mutable Data Structures](https://www.cs.cmu.edu/~jcr/seplogic.pdf) - Separation logic for reasoning about programs that manipulate pointers and the heap (Reynolds, LICS 2002).
- [Z3: An Efficient SMT Solver](https://doi.org/10.1007/978-3-540-78800-3_24) - System description of the Z3 SMT solver (de Moura & Bjørner, TACAS 2008).
- [How Amazon Web Services Uses Formal Methods](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) - Experience report on using TLA+ to find design bugs in AWS services (Newcombe et al., CACM 2015).
- [A Survey of Smart Contract Formal Specification and Verification](https://arxiv.org/abs/2008.02712) - Survey of formal methods for smart contracts (Tolmach et al., ACM Computing Surveys 2021).
- [PropertyGPT: LLM-driven Formal Verification of Smart Contracts through Retrieval-Augmented Property Generation](https://www.ndss-symposium.org/ndss-paper/propertygpt-llm-driven-formal-verification-of-smart-contracts-through-retrieval-augmented-property-generation/) - Retrieval-augmented property generation for contract verification (Liu et al., NDSS 2025).
- [DeepMath - Deep Sequence Models for Premise Selection](https://arxiv.org/abs/1606.04442) - First large-scale use of deep learning in theorem proving: neural sequence models for premise selection on the Mizar corpus (Alemi et al., NeurIPS 2016).
- [Autoformalization with Large Language Models](https://arxiv.org/abs/2205.12615) - Shows that LLMs translate 25.3% of competition problems perfectly into Isabelle/HOL, and uses the autoformalized theorems to train a stronger prover (Wu et al., NeurIPS 2022).
- [HyperTree Proof Search for Neural Theorem Proving](https://arxiv.org/abs/2205.11491) - AlphaZero-inspired proof search with online training for a transformer prover, evaluated on Metamath and Lean (Lample et al., NeurIPS 2022).
- [Draft, Sketch, and Prove: Guiding Formal Theorem Provers with Informal Proofs](https://arxiv.org/abs/2210.12283) - Maps informal proofs to formal proof sketches that guide an automated prover through easier subgoals (Jiang et al., ICLR 2023).
- [LeanDojo: Theorem Proving with Retrieval-Augmented Language Models](https://arxiv.org/abs/2306.15626) - Open-source toolkit, benchmark, and ReProver, a retrieval-augmented prover that selects premises from Mathlib (Yang et al., NeurIPS 2023 Datasets and Benchmarks, oral).
- [Olympiad-level Formal Mathematical Reasoning with Reinforcement Learning](https://doi.org/10.1038/s41586-025-09833-y) - The AlphaProof paper: reinforcement learning with a language model for theorem proving in Lean (Hubert et al., Nature 2025).
- [Formalizing Mathematics at Scale](https://arxiv.org/abs/2605.29955) - AutoformBot, a multi-agent system that autoformalized 26 open-access textbooks into ATLAS, a library of over 45,000 Lean 4 declarations (Rammal et al., arXiv 2026).
- [Premise Selection for a Lean Hammer](https://arxiv.org/abs/2506.07477) - Neural premise selector trained for hammer use, combined with Aesop, Lean-auto, Zipperposition, and Duper into LeanHammer, a general-purpose hammer for Lean 4 (Zhu et al., ICLR 2026).
- [Inductive Deductive Synthesis: Co-Evolving Code-and-Proof Generation](https://arxiv.org/abs/2605.23109) - Multi-agent system that builds code and its Rocq proof together in small steps, and verifies seven distributed key-value store specifications (Agarwal et al., NeurIPS 2026).

## Conferences & Events

- [CAV](https://i-cav.org/) - International Conference on Computer-Aided Verification.
- [FM](https://www.fmeurope.org/) - International Symposium on Formal Methods (Formal Methods Europe).
- [ITP](https://itp-conference.github.io/) - International Conference on Interactive Theorem Proving.
- [CPP](https://sigplan.org/Conferences/CPP/) - Certified Programs and Proofs (co-located with POPL).
- [TACAS](https://tacas.info/) - Tools and Algorithms for the Construction and Analysis of Systems.
- [FMCAD](https://www.fmcad.org/) - Formal Methods in Computer-Aided Design.
- [FMBC](https://fmbc.gitlab.io/) - Formal Methods for Blockchains workshop.
- [ORConf](https://fossi-foundation.org/orconf/) - Open Source Digital Design Conference.
- [CADE](https://cadeinc.org/) - Conference on Automated Deduction, which also takes part in the International Joint Conference on Automated Reasoning (IJCAR).
- [SAT](https://www.satisfiability.org/) - International Conference on Theory and Applications of Satisfiability Testing.
- [NFM](https://shemesh.larc.nasa.gov/NFM/) - NASA Formal Methods Symposium.

### Competitions

- [SV-COMP](https://sv-comp.sosy-lab.org/) - Annual Competition on Software Verification.
- [SMT-COMP](https://smt-comp.github.io/) - Annual competition of SMT solvers on SMT-LIB benchmarks.
- [SAT Competition](https://satcompetition.github.io/) - Annual competition of SAT solvers.
- [CASC](https://tptp.org/CASC/) - CADE ATP System Competition for automated theorem provers on TPTP problems.
- [HWMCC](https://hwmcc.github.io/) - Hardware Model Checking Competition.

## Related Lists

- [awesome-formal-verification (ElNiak)](https://github.com/ElNiak/awesome-formal-verification) - Comprehensive list covering software and hardware verification.
- [awesome-open-hardware-verification](https://github.com/ben-marshall/awesome-open-hardware-verification) - Open-source hardware verification tools and flows.
- [awesome-coq](https://github.com/rocq-community/awesome-coq) - Curated list of Rocq (Coq) libraries, plugins, tools, and verification projects.
- [ethereum_formal_verification_overview](https://github.com/leonardoalt/ethereum_formal_verification_overview) - Overview of formal verification tools for Ethereum smart contracts.
