# Hertz Language

**A typed, Python-syntax-first programming language with a native toolchain implemented in Rust.**

Hertz is an independent language and runtime project. Its core design direction combines Python-compatible syntax, strict static typing, explicit ownership, and native compilation.

## Ecosystem

| Repository | Purpose |
|---|---|
| [hertz](https://github.com/hertz-language/hertz) | Compiler, runtime, language implementation, and `hz` CLI |
| [vscode-hertz](https://github.com/hertz-language/vscode-hertz) | Visual Studio Code language support |
| [hertz-website](https://github.com/hertz-language/hertz-website) | Official website and documentation |
| [hertz-http](https://github.com/hertz-language/hertz-http) | HTTP library |
| [hertz-orm](https://github.com/hertz-language/hertz-orm) | ORM library |
| [hertz-test](https://github.com/hertz-language/hertz-test) | Testing tools |
| [hertz-ui](https://github.com/hertz-language/hertz-ui) | UI toolkit |
| [hertz-db](https://github.com/hertz-language/hertz-db) | Database library |
| [packages](https://github.com/hertz-language/packages) | Spectrum package registry |

## Language principles

- Python grammar compatibility is a core design constraint.
- Hertz targets statically typed code; it is not a drop-in CPython implementation.
- The implementation is written in Rust.
- Ownership and runtime behavior should be explicit and testable.
- Implemented behavior must be distinguished from roadmap goals.

## Get started

- Read the [core repository](https://github.com/hertz-language/hertz).
- Explore the [documentation website](https://hertz.strix.website).
- Install the [VS Code extension](https://github.com/hertz-language/vscode-hertz).
- Browse packages in the [Spectrum registry](https://github.com/hertz-language/packages).

## Contributing

Read the organization [contribution guide](https://github.com/hertz-language/.github/blob/main/CONTRIBUTING.md) before opening a pull request. For security issues, follow the private reporting process in [SECURITY.md](https://github.com/hertz-language/.github/blob/main/SECURITY.md).

Hertz is actively developed. Check each repository's releases, documentation, and compatibility notes before relying on a feature in production.

**Build the right abstractions. Compile with confidence.**
