# Basic Syntax

In this section, we explore the fundamental syntax of Flexa v0.3: comments, modules and imports, module visibility, basic I/O, and code blocks.

---

## Comments

Flexa supports single-line and multi-line comments:

```flexa
// This is a single-line comment

/*
  This is a multi-line comment.
  It can span multiple lines.
*/
```

---

## Modules and Imports

In Flexa v0.3, **every `.flx` file is a module** identified by its dot-separated path relative to the workspace or library directory (for example, `flx.std.math` corresponds to `libs/flx/std/math.flx`). The legacy `namespace`, `include`, `exclude`, and `::` syntax from v0.2 was removed.

### 1. Import all public names from a module
```flexa
using flx.std.math;

println(sqrt(16.0));
println(PI);
```

### 2. Import with an alias
```flexa
using flx.std.math as m;

println(m.sqrt(25.0));
println(m.PI);
```

### 3. Selective import (`from ... use`)
```flexa
from flx.std.math use sqrt, PI as pi;

println(sqrt(9.0), " ", pi);
```

### 4. Folder wildcard import
Imports all `.flx` files directly inside a folder (non-recursive, in alphabetical order):
```flexa
using my_libs.utils.*;
```

### Module Visibility (`private` blocks)
Top-level declarations in a module are `public` by default. To hide internal helpers, wrap them in one or more `private { }` blocks at module level:

```flexa
private {
  const SECRET = 42;

  fun helper(x: int): int {
    return x + SECRET;
  }
}

fun public_api(x: int): int {
  return helper(x);
}
```

Private declarations cannot be accessed or imported from outside the module.

---

## Basic Program Structure

A Flexa program consists of optional imports followed by declarations and top-level statements:

```flexa
using flx.std.random;
using flx.std.strings;

fun greet(name: string): void {
  var times = randi_range(1, 3);
  println("Hello, " + to_upper(name) + " (" + string(times) + ")");
}

greet("Flexa");
```

---

## Basic Input and Output

Flexa provides two low-level I/O statements (`out` and `in`) and convenient functions in the automatically imported prelude (`flx.prelude`):

- `print(...args)`: Prints values to stdout without a trailing newline.
- `println(...args)`: Prints values to stdout followed by a newline.
- `read(...prompt)`: Optionally prints prompt values and reads a line from stdin (returns `null` on EOF).
- `log(...args)`: Prints detailed representations of values.
- `out expr;`: Low-level statement that writes a value to stdout.
- `in target;`: Low-level statement that reads a line from stdin into a `string` or `any` variable (assigns `null` on EOF).

```flexa
var name = read("Enter your name: ");
println("Hello, ", name, "!");
```

---

## Code Blocks

Code blocks are enclosed in curly braces `{}` and introduce a new lexical scope:

```flexa
{
  var a = 10;
  var b = 20;
  println(a + b);
}
```

---

[← Back to Introduction](introduction) | [Next: Data Types →](data-types)
