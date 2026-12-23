# FAQ and Common Issues

---

## Frequently Asked Questions (FAQ)

### 1. Where do I find Flexa v0.2 documentation?
Flexa v0.2 documentation is archived at [docs/v0.2/](v0.2/), and v0.1 is at [docs/v0.1/](v0.1/).

### 2. How do I run a Flexa program?
```bash
Interpreter.exe -w . -m my_program.flx -l std/src
```
Running the interpreter without `-w`/`-m` opens the interactive REPL.

### 3. Why did `namespace` or `flx::` stop working?
In Flexa v0.3, every `.flx` file is its own module. Replace `namespace`/`include namespace`/`flx::` with `using`, `using ... as`, or `from ... use`. See [Basic Syntax](basic-syntax).

### 4. Where did `readch`, `sleep`, and `system` go?
In Flexa v0.3, `readch` is in `flx.core.console`, and `sleep` and `system` are in `flx.core.sys`.

### 5. How do I catch specific exceptions?
`Exception`, `IndexError`, `KeyError`, and `ValueError` are in the prelude (`flx.prelude`, automatically imported):
```flexa
try {
  risky_operation();
} catch (e: ValueError) {
  println("Invalid value: ", e.message);
} catch (e: Exception) {
  println("Error: ", e.message);
}
```

### 6. Why did `create_list` / `append(list, x)` stop working?
In Flexa v0.3, standard library collections (`List`, `Stack`, `Queue`, `Dictionary`, `Hashtable`) and `StopWatch` are classes with methods (`var l = List(); l.append(x);`).

---

## Common Issues

- **`'x' is private in class 'C'`**: Members outside a `public { }` or `protected { }` block in a class are `private` by default.
- **`'name' is imported from 'a' and 'b'`**: Two `using` modules export the same name; disambiguate with `using a as ma;` or `from a use name;`.
- **`class 'X' is not Iterable`**: To use an object in `foreach`, its class must `implements Iterable` and define `iterator(): Iterator`.
- **`cannot assign to const`**: Constants must be initialized at declaration (except `const` class fields initialized once in `init`) and cannot be reassigned.

---

[← Back to Advanced Examples](advanced-examples) | [Next: Contributing →](contributing)
