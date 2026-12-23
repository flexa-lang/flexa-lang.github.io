# Variables and Constants

Variables and constants store values in Flexa v0.3. Both follow block scoping and enforce declared types when annotated.

---

## Variables (`var`)

```flexa
var name: type = value;
```

- `type` is optional; omitting it gives the variable type `any`.
- `value` is optional; an uninitialized variable cannot be read until assigned, except fixed-size arrays (`var a: int[5];`), which are automatically initialized with `null` elements.
- Assigning an `any` value to a typed variable checks the runtime type and raises a `RuntimeError` on mismatch.

```flexa
var age: int = 25;
var greeting = "Hello";
var buffer: int[4]; // 4 positions initialized to null
```

### Value Semantics for Scalars
Primitive types (`bool`, `int`, `float`, `byte`, `char`, `string`) are copied by value:

```flexa
var a = 10;
var b = a;
b++;
println(a, " ", b); // 10 11
```

Arrays, structs, and class instances are passed and assigned by reference.

---

## Constants (`const`)

Constants are declared with `const` and **must** be initialized with a value (the only exception is a `const` field of a class, which may be assigned once inside `init`):

```flexa
const PI: float = 3.141592653589793;
const MAX_USERS = 100;
```

Attempting to reassign a `const` raises a compile-time `SemanticError` (or a `RuntimeError` when accessed dynamically through `any`).

---

## Scoping and Naming Rules

- Variables and constants have lexical block scope.
- Names must start with a letter or `_` and may contain letters, digits, and `_`.
- In the **same scope**, a variable cannot share the name of a function, class, struct, enum, or imported symbol (compile-time error).
- In an **inner scope**, a local variable shadows an outer symbol of the same name.

---

[← Back to Operators](operators) | [Next: Control Structures →](control-structures)
