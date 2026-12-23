# Introduction to Flexa (v0.3)

Welcome to the **Flexa Programming Language**! Flexa is a toy programming language developed for fun, interpreted by a bytecode virtual machine written in C++20.

> Looking for the previous version? See the [Flexa v0.2 Documentation](v0.2/).

---

## What is Flexa v0.3?

Flexa v0.3 is a dynamically-typed language with optional checked type annotations, explicit file-based modules, object-oriented programming (classes, single inheritance, visibility blocks, interfaces), and a standard library written in Flexa.

### Key Features
- **Explicit and Readable**: Keyword-based syntax where every imported symbol comes from an explicit `using` or `from ... use` statement (no global namespaces).
- **Dynamic with Optional Checked Types**: Variables default to `any`, while explicit type annotations are checked at compile time and at runtime when receiving `any` values.
- **Arbitrary-Precision Integers**: `int` values use fast 64-bit integers in the common case and automatically promote to big integers without silent overflow.
- **Classes & Interfaces**: Single inheritance (`extends`, `super`), visibility blocks (`public`, `protected`, `private`), `static` members, and `interface` definitions with default methods.
- **Prelude & Standard Library**: `flx.prelude` is automatically imported and provides `print`, `println`, `read`, `log`, `Exception` (`IndexError`, `KeyError`, `ValueError`), `Iterator`, and `Iterable`. The standard library (`flx.std.*`) provides class-based collections, DSLs (JSON, XML, YAML, FML), math, strings, and testing utilities.

---

## Getting Started

1. **Build or Download the Interpreter**: Get the interpreter from the [Flexa repository](https://github.com/flexa-lang/flexa-dev).
2. **Write Your First Program**: Create a `.flx` file:

   ```flexa
   println("Hello, Flexa v0.3!");
   ```

3. **Run Your Program**:

   ```bash
   Interpreter.exe -w . -m hello_world.flx -l std/src
   ```

   Running the interpreter without `-w`/`-m` opens the interactive **REPL**, which preserves variables, functions, classes, and module imports across entries.

---

## What's Next?

Head over to [Basic Syntax](basic-syntax) to learn about comments, modules, imports, and basic input/output.

---

[← Back to Docs Index](index) | [Next: Basic Syntax →](basic-syntax)
