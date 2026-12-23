# Flexa Documentation

Welcome to the official documentation of the **Flexa Scripting Language (v0.3)**! Flexa is a toy scripting language developed for fun.

> Looking for an older version? See [Flexa v0.2 Documentation](docs/v0.2/) or [Flexa v0.1 Documentation](docs/v0.1/).

## Features

- **Simple and Explicit Syntax**: Clean keyword-based syntax where every imported name has an explicit import statement.
- **Dynamic with Optional Checked Types**: Default `any` typing with optional static and runtime type checking when annotations are present.
- **Arbitrary-Precision Integers**: `int` values automatically promote beyond 64-bit without silent overflow.
- **Object-Oriented & Modular**: File-based modules with `private` blocks, classes with single inheritance and visibility blocks, interfaces with default methods, and class-based exceptions.
- **Standard Library**: Built-in prelude (`print`, `println`, `read`, `log`, `Exception`, `Iterable`, `Iterator`) plus `flx.core.*` and `flx.std.*` modules.

## Getting Started

1. **Install Flexa**: Build or download the Flexa interpreter from the [official repository](https://github.com/flexa-lang/flexa-dev).
2. **Write Your First Program**: Create a `.flx` file and start coding:

    ```flexa
    println("Hello, Flexa!");
    ```

3. **Run Your Program**: Execute your code with the interpreter:

    ```bash
    Interpreter.exe -w . -m hello_world.flx -l std/src
    ```

4. **Explore the Documentation**: Dive deeper into Flexa v0.3 by reading the [official documentation](https://flexa-lang.github.io/docs/).

## Documentation (v0.3)

The Flexa v0.3 documentation is organized into sections, starting from the basics and progressing to advanced topics:

1. [Introduction](https://flexa-lang.github.io/docs/introduction): Design philosophy and core concepts of Flexa v0.3.
2. [Basic Syntax](https://flexa-lang.github.io/docs/basic-syntax): Comments, modules (`using`, `as`, `from ... use`, `private`), I/O primitives, and program structure.
3. [Data Types](https://flexa-lang.github.io/docs/data-types): Primitive types (`bool`, `int`, `float`, `byte`, `char`, `string`), enums, composite types, and type casting.
4. [Operators](https://flexa-lang.github.io/docs/operators): Arithmetic, comparison, logical, bitwise, assignment, `in`, and the `is` type operator.
5. [Variables and Constants](https://flexa-lang.github.io/docs/variables-and-constants): `var`, `const`, value vs. reference semantics, and scoping rules.
6. [Control Structures](https://flexa-lang.github.io/docs/control-structures): Conditionals, loops, and `foreach` over arrays, strings, structs, and `Iterable` objects.
7. [Functions](https://flexa-lang.github.io/docs/functions): Function declarations, default and rest parameters, overloads, lambdas, and closures.
8. [Data Structures](https://flexa-lang.github.io/docs/data-structures): Arrays, structs, positional constructors, unpacking, and enums.
9. [Objects (Classes & Interfaces)](https://flexa-lang.github.io/docs/objects): Classes, visibility blocks, `static` members, inheritance (`extends`/`super`), interfaces, and `Iterable`.
10. [Error Handling](https://flexa-lang.github.io/docs/error-handling): `Exception` hierarchy (`IndexError`, `KeyError`, `ValueError`), `try`/`catch` by type, and `throw`.
11. [Built-in Libraries](https://flexa-lang.github.io/docs/built-in-libraries): `flx.core.*` native modules and `flx.std.*` standard library classes and utilities.
12. [Built-in Functions & Prelude](https://flexa-lang.github.io/docs/built-in-functions): `flx.prelude`, `out`/`in` primitives, and `len`.
13. [Advanced Examples](https://flexa-lang.github.io/docs/advanced-examples): Complete Flexa v0.3 programs combining modules, classes, interfaces, collections, and exceptions.
14. [FAQ and Common Issues](https://flexa-lang.github.io/docs/faq-and-common-issues): Answers to frequently asked questions.
15. [Contributing](https://flexa-lang.github.io/docs/contributing): How to contribute to the Flexa project.

Previous versions: [Flexa v0.2](https://flexa-lang.github.io/docs/v0.2/) | [Flexa v0.1](https://flexa-lang.github.io/docs/v0.1/).

## License

Flexa is licensed under the [MIT License](https://mit-license.org/). See the [LICENSE](LICENSE) file for more details.
