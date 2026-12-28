# Hertz

**A programming language designed for Python syntax compatibility, static typing, and an independent runtime.**

Hertz is an experimental programming language project focused on bringing together Python's familiar syntax, a statically typed language core, and a modern implementation architecture.

The Hertz ecosystem includes the core language implementation, testing infrastructure, database abstractions, HTTP tooling, ORM/ODM abstractions, editor support, and official website.

> **Current status: Prototype 0.0.1.** Hertz is under active development. The current executable prototype supports a limited experimental `.hz` syntax through an independent Rust interpreter. It is not yet a production-ready language or a general-purpose Python compiler.

---

## Our Vision

Build a programming language that combines:

- **Python syntax:** Preserve Python grammar and familiar programming patterns.
- **Static typing:** Provide explicit and predictable type-system capabilities.
- **Performance:** Develop an implementation architecture that can evolve beyond interpretation.
- **Independent runtime:** Execute Hertz programs without embedding or depending on CPython.
- **Developer experience:** Provide modern tooling, editor integration, testing, and ecosystem libraries.
- **Cross-platform support:** Work toward consistent development and execution across major platforms.

Python syntax compatibility is a core design requirement, not an optional feature.

The current prototype uses experimental syntax and must not be confused with the intended Python-compatible language direction.

---

## Ecosystem

| Repository | Description |
|---|---|
| [hertz](https://github.com/hertz-language/hertz) | Core language implementation, interpreter, CLI, language specification, and type system. |
| [hertz-test](https://github.com/hertz-language/hertz-test) | Testing primitives, assertions, test outcomes, and runner contracts. |
| [hertz-ui](https://github.com/hertz-language/hertz-ui) | User-interface tooling for the Hertz ecosystem. |
| [hertz-db](https://github.com/hertz-language/hertz-db) | Database-neutral values and database driver contracts. |
| [hertz-http](https://github.com/hertz-language/hertz-http) | HTTP request/response semantics and transport abstractions. |
| [hertz-orm](https://github.com/hertz-language/hertz-orm) | ORM/ODM model, field, and relationship metadata abstractions. |
| [vscode-hertz](https://github.com/hertz-language/vscode-hertz) | Visual Studio Code extension with `.hz` syntax highlighting, snippets, and CLI integration. |
| [hertz-website](https://github.com/hertz-language/hertz-website) | Official Hertz website and documentation entry point. |

---

## Current Implementation

The initial Hertz prototype includes:

- Indentation-aware source parsing.
- Typed function declarations and local variables.
- Basic scalar types: `i32`, `i64`, `bool`, `str`, and `None`.
- Integer arithmetic and comparisons.
- Boolean equality and string concatenation.
- Function calls and return statements.
- Conditional statements and loops.
- Runtime safety checks and source-positioned diagnostics.
- An independent Rust-based interpreter.

### Development Roadmap

The broader engineering direction includes:

1. Python-compatible language grammar.
2. Complete language specification and type system.
3. Compiler and intermediate representation.
4. Native code generation.
5. Independent runtime and standard library.
6. Module and package management.
7. Cross-platform tooling.
8. Testing and debugging infrastructure.
9. Database, HTTP, and ecosystem integrations.
10. Production-ready developer tooling.

These are development objectives, not claims of currently implemented functionality.

---

## Getting Started

Start with the core repository:

**[hertz — Core Language](https://github.com/hertz-language/hertz)**

Explore the language specification, implementation, examples, and development instructions.

For editor integration:

**[Visual Studio Code Extension](https://github.com/hertz-language/vscode-hertz)**

For project information:

**[Official Website](https://hertz-language.github.io/hertz-website/)**

---

## Engineering Principles

Hertz development follows these principles:

- Python grammar compatibility must remain a fundamental language constraint.
- Syntax, semantics, and implementation architecture must be specified separately.
- The language specification and implementation must remain consistent.
- Runtime behavior must be deterministic and explicitly documented.
- CPython must not be embedded, bundled, invoked, linked, or used as a fallback.
- Every implemented feature should have corresponding tests.
- Experimental features must be clearly distinguished from stable functionality.
- Ecosystem libraries should maintain clear and independent contracts.

---

## Contributing

We welcome contributions to the Hertz ecosystem.

You can contribute through:

- Language design and specification.
- Compiler and interpreter development.
- Type-system implementation.
- Testing infrastructure.
- Developer tooling and editor integrations.
- Standard library and ecosystem packages.
- Documentation and examples.

Before implementing substantial changes, open an issue in the relevant repository to discuss the proposal.

---

## Organization

**Hertz Language**

GitHub: https://github.com/hertz-language

Website: https://hertz-language.github.io/hertz-website/

The Hertz ecosystem is developed collaboratively across its individual repositories.

**Build with clarity. Execute with confidence.**
