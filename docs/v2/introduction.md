# Introduction to Flexa

Welcome to the **Flexa Programming Language**! Flexa is a toy programming language developed for fun. This language is designed with everything I find interesting in other programming languages ​​I know.

---

## What is Flexa?

Flexa is a general-purpose language with optional type annotations, checked before the program runs when the type of the value is known. It emphasizes simplicity, readability, and flexibility. It combines the best features of modern programming languages with a clean and intuitive syntax, making it easy to learn and use.

### Key Features
- **Simple and Clean Syntax**: Flexa's syntax try to be easy to read and write, reducing the cognitive load on developers.
- **Optional Typing**: variables with a type annotation are type checked when the type of the value is known before running; a variable declared without one is `any` and accepts any value.
- **Standard Library**: Flexa comes with a small set of built-in libraries for tasks like file handling, networking, data manipulation, and more.
- **Portable Runtime**: the reference build is Windows x64. A Linux build exists, but it is not verified, and the graphics and sound libraries are Windows only.
- **Extensible**: Flexa allows you to create and use custom libraries, making it highly adaptable to your specific needs.

---

## Getting Started

To start using Flexa, you'll need to:
1. **Install the Flexa Interpreter**: Download and install the Flexa interpreter and runtime from the [official repository](https://github.com/flexa-lang).
2. **Write Your First Program**: Create a `.flx` file and write your code. Here's a simple example:

   ```flexa
   println("Hello, Flexa!");
   ```

3. **Run Your Program**: Use the Flexa interpreter to execute your code:

   ```bash
   ./flexa ./hello_world.flx
   ```

4. **Explore the Documentation**: Continue learning about Flexa by reading the [Basic Syntax](basic-syntax) guide.

---

## What's Next?

Now that you have a basic understanding of Flexa, it's time to dive deeper into its syntax and features. The next section, [Basic Syntax](basic-syntax), will introduce you to the fundamental building blocks of Flexa programs.

---

[← Back to Home](/) | [Next: Basic Syntax →](basic-syntax)
