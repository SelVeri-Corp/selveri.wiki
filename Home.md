# CMPE492 — SelVeri: Self Verifying Programming Language

SelVeri is an **educational, imperative** programming language designed to bridge the gap between sequential programming and formal methods.

Unlike traditional languages that rely on runtime errors or unit tests to catch bugs, SelVeri employs _Dynamic Verification_ by utilizing its **First-Order Logic Runtime Engine**. SelVeri integrates the Z3 SMT Solver directly into its runtime. This allows developers to embed complex mathematical and logical specifications—including quantifiers ($\forall, \exists$) and logical implications—which are verified in real-time as the program executes.

## ⚡ Key Features
* SMT-Powered Assertions: Use formal logic (e.g., $\forall, \exists$) inside your code. The interpreter solves them on the fly.

* Dynamic Verification: Specifications are checked precisely when execution reaches them. If a state violates the logic, the program halts with a precise Verification Error.

* Incremental Solving: Utilizes Z3's incremental mode to efficiently track state changes without restarting the solver at every step.


## 📐 Formal Foundations
SelVeri’s execution model is grounded in **Structural Operational Semantics (SOS)**.

* Small-Step Semantics: The language is defined by a transition relation where each "execution step" moves the system from one configuration $\langle S, \sigma, s \rangle$ to the next $\langle S', \sigma', s' \rangle$, where:
  * $S$: The remaining statement(s) to execute
  * $\sigma$: The current program state (store), mapping variables to their concrete integer or list values.
  * $s$: The current scope, mapping variables to their declared types.

* State-Based Verification: Logical specifications are treated as predicates over the current store $\sigma$. When the interpreter encounters a specification block $\{ \phi \}$, it snapshots the current values in $\sigma$, translates them into Z3 constraints, and verifies if $(\sigma, s) \models \phi$.



