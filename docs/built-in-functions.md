# Built-in Functions & Prelude

In Flexa v0.3, `flx.prelude` is automatically imported into every module (with lower precedence than explicit imports or local declarations).

---

## Built-in (`len`)

- **`len(value)`**: Returns the length of a `string` or `array`.

```flexa
println(len("Flexa"));      // 5
println(len({1, 2, 3}));    // 3
```

---

## Low-Level I/O Statements (`out` and `in`)

- **`out expr;`**: Writes a single value to stdout without a trailing newline.
- **`in target;`**: Reads a line from stdin into `target` (a `string` or `any` variable); assigns `null` on EOF.

---

## Prelude Functions & Types (`flx.prelude`)

Always available without `using`:

- **`print(...values)`**: Writes values to stdout without a trailing newline.
- **`println(...values)`**: Writes values to stdout followed by a newline.
- **`read(...prompt)`**: Optionally prints prompt values and reads a line from stdin (returns `null` on EOF).
- **`log(...values)`**: Prints detailed representations (`string(v)`) of values.
- **Exception classes**: `Exception`, `IndexError`, `KeyError`, `ValueError`.
- **Iteration interfaces**: `Iterator`, `Iterable`.

---

## Moved to Core Modules in v0.3

Functions that were compiler built-ins in v0.2 now live in native core modules:

- **`readch()`** and **`err(text)`**: `using flx.core.console;`
- **`system(cmd)`** and **`sleep(ms)`**: `using flx.core.sys;`

```flexa
using flx.core.sys;
using flx.core.console;

println("Sleeping...");
sleep(100);
err("diagnostic message\n");
```

---

[← Back to Built-in Libraries](built-in-libraries) | [Next: Advanced Examples →](advanced-examples)
