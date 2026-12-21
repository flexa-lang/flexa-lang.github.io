# Data Types

Flexa is dynamically typed with optional checked type annotations. Omitting a type gives a variable the type `any`; providing an explicit type enforces compatibility at compile time and at runtime when receiving `any` values.

---

## Primitive (Value) Types

All primitive types (`bool`, `int`, `float`, `byte`, `char`, `string`) have **value semantics**: assigning or passing them copies the value, so modifying a copy never alters the original.

### 1. Boolean (`bool`)
Represents `true` or `false`.
```flexa
var is_active: bool = true;
var is_done: bool = false;
```

### 2. Integer (`int`)
Arbitrary-precision signed integers. Small values use fast 64-bit integers and automatically promote to big integers when needed (no silent overflow). Supports decimal, hexadecimal, octal, and binary literals:
```flexa
var dec: int = 25;
var hex: int = 0x19;
var oct: int = 0o31;
var bin: int = 0b11001;
var huge: int = 1000000000000000000000000000000;
```

### 3. Floating-Point (`float`)
64-bit IEEE-754 floating-point numbers, supporting scientific notation:
```flexa
var pi: float = 3.141592653589793;
var small: float = 1e-3;
var large: float = 2.5e6;
```

### 4. Byte (`byte`)
Unsigned 8-bit integer in the range `0` to `255`. Out-of-range assignment or conversion raises a runtime error. Arithmetic between `byte` values produces `int`.
```flexa
var b: byte = 255;
var letter_byte: byte = 'A'; // 65
```

### 5. Character (`char`)
A single Unicode code point:
```flexa
var grade: char = 'A';
var accented: char = 'ç';
```

### 6. String (`string`)
Immutable-value sequence of characters. Supports escape sequences, multiline backtick strings, and `${...}` interpolation:
```flexa
var greeting: string = "Hello, Flexa!";
var name = "World";
var multi = `Hello, ${name}!
Line 2.`;
```

---

## Composite (Reference) Types

Arrays, structs, and class instances have **reference semantics** (sharing a reference when assigned or passed to a function).

- **Arrays**: `var nums: int[] = {1, 2, 3};` or fixed-size `var buf: int[10];` (initialized with `null`).
- **Structs**: Lightweight data aggregates with named or positional constructors (`Point{x=1, y=2}` or `Point{1, 2}`).
- **Classes**: Objects with fields, constructors (`init`), methods, visibility blocks, `static` members, inheritance (`extends`), and interfaces (`implements`).
- **Interfaces**: Method contracts (with optional default implementations) checked via `implements` and `is`.
- **Enums**: Unnamed integer constants (`enum { A = 5, B }`) or strongly-typed named enums (`enum Color { Red, Green, Blue }`).

See [Data Structures](data-structures) and [Objects (Classes & Interfaces)](objects) for full details.

---

## Special Types

- **`any`**: Accepts any value; the default when a type annotation is omitted.
- **`function`**: Holds a function, lambda, or bound method value.
- **`void`**: Return type for functions and methods that do not return a value.
- **`null`**: Represents the absence of a value.

---

## Type Conversions

Explicit conversions use the target type name as a function call:

```flexa
var a: int = 10;
var f: float = float(a);    // 10.0
var s: string = string(a);  // "10"
var b: byte = byte(65);     // 65
var c: char = char(65);     // 'A'
var n: int = int("42");     // 42
```

---

[← Back to Basic Syntax](basic-syntax) | [Next: Operators →](operators)
