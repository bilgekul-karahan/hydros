# Hydros

**A Python-compatible programming language exploring formal verification and native performance.**

Hydros is an open-source programming language project that aims to combine the flexibility of Python with stronger static analysis, formal verification, and native compilation capabilities.

The project explores a hybrid execution model: preserving access to the Python ecosystem while introducing a more rigorous approach to program correctness and performance.

## Vision

Modern software development relies heavily on testing to identify defects. While testing is essential, it cannot prove that a program satisfies its intended properties.

Hydros aims to make software correctness a more fundamental part of the development process.

Our vision is to build a language that combines:

- **Python compatibility** — Access to the existing Python ecosystem and its libraries.
- **Formal verification** — Contract-based reasoning and machine-checked proof obligations.
- **Static analysis** — Early detection of type errors, unsafe operations, and potential defects.
- **Native performance** — Compilation of suitable code paths into native machine code.
- **Hybrid execution** — The ability to use native execution where possible and fall back to CPython when necessary.

## Core Principles

1. **Correctness before optimization** — Analyze and verify program properties before focusing on performance.
2. **Compatibility over reinvention** — Build upon the Python ecosystem instead of replacing it.
3. **Explicit verification results** — Distinguish between verified, failed, and inconclusive proof results.
4. **Practical performance** — Use native compilation where the language semantics and available analysis permit it.
5. **Transparency** — Make compiler decisions, verification results, and limitations understandable.

## Proposed Architecture

Hydros is envisioned as a multi-stage language toolchain:

1. Source parsing and AST generation
2. Type inference and static semantic analysis
3. Contract analysis and proof obligation generation
4. Formal verification through SMT-based reasoning
5. Intermediate representation
6. Backend selection
   - Native compilation
   - CPython execution fallback
7. Runtime and interoperability layer

The architecture is intended to evolve as the project develops.

## Planned Technologies

The current technical direction includes:

| Component | Candidate technology |
|---|---|
| Compiler core | Rust |
| Python interoperability | CPython API |
| Intermediate representation | MLIR / LLVM IR |
| Native compilation | LLVM |
| Formal verification | Z3 SMT Solver |
| Python ecosystem | CPython |

These are proposed technologies, not a declaration that every component is already implemented.

## Development Roadmap

- [ ] Define the language specification and core semantics
- [ ] Build the initial parser and AST
- [ ] Implement static type analysis
- [ ] Introduce preconditions and postconditions
- [ ] Generate and solve proof obligations
- [ ] Design a typed intermediate representation
- [ ] Implement a minimal native compilation backend
- [ ] Introduce CPython interoperability and fallback execution
- [ ] Expand verification and runtime capabilities

## Verification Philosophy

Hydros intends to distinguish three verification outcomes:

- `VERIFIED` — The specified property has been successfully proven under the verification model.
- `FAILED` — A violation or counterexample has been identified.
- `UNKNOWN` — The property could not be proven or disproven.

An inconclusive result must never be presented as a successful proof.

Formal verification complements testing; it does not eliminate the need for testing or guarantee that the specification itself is correct.

## Project Status

**Early-stage research and development.**

Hydros is currently a language-design and compiler-development project. Its architecture, syntax, and implementation are subject to change.

The initial focus is on a small, well-defined subset of Python rather than immediate support for the entire language.

## Open Source

Hydros is developed as an open-source project. Contributions, discussions, technical proposals, and constructive feedback are welcome.

## License

Hydros is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
