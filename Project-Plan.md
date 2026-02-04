# Project Plan

This document outlines the development lifecycle for **SelVeri**, structured into four distinct phases ranging from theoretical research to implementation and final validation.

### Phase 1: Foundation & Research
*Establish the theoretical groundwork and context for the project.*

- [ ] **Literature Review**
  - Research existing verifiable languages (e.g., Dafny, Whiley) to understand state-of-the-art approaches.
  - Study Z3 Python API capabilities, specifically incremental solving (`push`/`pop`).
  - Review formal definitions of Structural Operational Semantics (SOS) for imperative languages.

### Phase 2: Formal Specification
*Define the language mathematically before writing code.*

- [ ] **Grammar Specification**
  - Define the formal syntax using **Backus-Naur Form (BNF)**.
  - Finalize supported operators, control structures (if/while), and logic primitives ($\forall, \exists$).
- [ ] **Semantic Definition**
  - Define **Small-Step Operational Semantics** for the imperative subset.
  - Formalize the transition rules for state updates ($\sigma \rightarrow \sigma'$) and logic checks.

### Phase 3: Implementation
*Build the interpreter pipeline using Python and Z3.*

- [ ] **Parser Implementation**
  - Implement the Lexer and Parser (using ANTLR or custom recursive descent).
  - Generate the Abstract Syntax Tree (AST) from `.sv` source files.
- [ ] **Interpreter: Part I (Imperative Core)**
  - Implement the `Store` (state memory).
  - Implement execution rules for assignments, `if-else`, and `while` loops.
  - *Milestone:* Execute standard algorithms (e.g., Factorial, GCD) without verification.
- [ ] **Interpreter: Part II (Logic Engine)**
  - Integrate the Z3 SMT Solver into the runtime.
  - Implement the translation layer: `Concrete State` $\rightarrow$ `Z3 Constraints`.
  - Implement dynamic checking of assertions, quantifiers, and implications.

### Phase 4: Validation & Analysis
*Demonstrate the correctness and utility of the language.*

- [ ] **Analysis of Results**
- [ ] **(Optional) Proof of Soundness**
  - Formally prove that the implementation adheres to the defined Operational Semantics.
  - Demonstrate that a "Verification Success" implies the property holds for the current state.