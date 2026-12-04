<div align="center">

<img src="https://raw.githubusercontent.com/tripollang/Tripol/main/assets/tripol-emblem.png" width="220" alt="TRIPOL Logo">

# TRIPOL

**Simple by design. Native by nature.**

A programming language for building native applications, automation tools and modern software with clear syntax.

[Website](https://tripollang.github.io/Tripol/) ·
[Documentation](https://tripollang.github.io/Tripol/docs/) ·
[Playground](https://tripollang.github.io/Tripol/playground/) ·
[Downloads](https://github.com/tripollang/Tripol/releases)

</div>

---

## About TRIPOL

TRIPOL is a free and open-source programming language designed for professional software development.

It combines expressive syntax, static type checking and native compilation, providing a practical foundation for building applications, automation tools, bots, networked services and command-line software.

The project focuses on making software development accessible, efficient and maintainable.

## Design philosophy

- **Simplicity.** Code should be easy to read, write and maintain.
- **Performance.** Efficient execution and responsible use of system resources.
- **Reliability.** Static type checking and compile-time validation.
- **Productivity.** Integrated libraries and development tools.
- **Accessibility.** Free and open-source technology for everyone.

## A first look

```tripol
show "Hello, World!"
```

```tripol
name = input("What is your name?")
show "Hello", name

numbers = [10, 20, 30]
show "Total:", sum(numbers)
```

## Core technologies

| Technology | Description |
| :--- | :--- |
| `tripc` | Compiler and command-line toolchain. |
| `self` | Self-hosted compiler written in TRIPOL. |
| `TIR` | Intermediate representation for compiler analysis and optimization. |
| `native` | Native machine code generation. |
| WebAssembly | Independent browser compilation and execution. |
| `tripol.web` | HTTP and HTTPS client library in v0.31. |
| `async` | Asynchronous execution infrastructure. |

## Applications

TRIPOL is designed for a broad range of software development tasks:

- Automation and scripting.
- Command-line applications.
- Networked applications and services.
- Bots and integrations.
- Data processing.
- Native software development.

## Development

TRIPOL v0.31.0 is the current public preview. It includes the self-hosted toolchain, the unified HTTP and HTTPS library and verified distributions for Windows and Linux. [Release](https://github.com/tripollang/Tripol/releases/tag/v0.31.0) · [Release notes](https://github.com/tripollang/Tripol/blob/main/docs/release-v031.md)

TRIPOL is under active development, with continued work on compiler optimization, language design, standard libraries and developer tooling.

The project welcomes technical feedback, bug reports, proposals and contributions from the open-source community.

[Source code](https://github.com/tripollang/Tripol) ·
[Report an issue](https://github.com/tripollang/Tripol/issues) ·
[Releases](https://github.com/tripollang/Tripol/releases)

## License

TRIPOL is distributed under the Apache License 2.0.

All language features are available free of charge for personal, educational and commercial use under the terms of the license.

---

<div align="center">

**TRIPOL Programming Language**

Open source. Built for developers.

</div>
