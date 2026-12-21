# Data Structures

Flexa provides built-in **arrays**, **structs**, and **enums**, in addition to **classes** and **interfaces** (covered in [Objects](objects)).

---

## Arrays

Arrays store ordered elements indexed from `0`:

```flexa
var numbers: int[] = {1, 2, 3, 4, 5};
var matrix: int[2][2] = {% raw %}{{1, 2}, {3, 4}}{% endraw %};
```

### Fixed-Size Initialization
| Syntax | Result |
| --- | --- |
| `var a: int[5];` | 5 elements initialized to `null` |
| `var a: int[5] = {};` | 5 elements initialized to `null` |
| `var a: int[5] = {0};` | 5 elements initialized to `0` |
| `var a: int[3] = {1, 2, 3};` | Explicit elements (more elements than size is an error) |

Arrays support `len(arr)`, indexing `arr[i]`, concatenation with `+`, membership with `in`, and `foreach`.

---

## Structs

Structs group named fields together. Fields preserve **declaration order** when iterated with `foreach` or formatted with `string(s)`.

```flexa
struct Person {
  const id: int;
  var name: string;
  var age: int;
}
```

### Named and Positional Construction
```flexa
var a = Person{id = 1, name = "Alice", age = 30}; // Named
var b = Person{2, "Bob", 25};                     // Positional (declaration order)
```
(Mixing named and positional arguments in the same constructor is a compile-time error.)

### Unpacking and Iteration
```flexa
var [id, name, age] = a;
println(id, " ", name, " ", age);

foreach (var [key, value] in a) {
  println(key, ": ", value);
}
```

---

## Enums

### Unnamed Enums
Declare global `int` constants with optional starting values:
```flexa
enum {
  STATUS_OK = 200,
  STATUS_CREATED, // 201
  STATUS_NOT_FOUND = 404
}
```

### Named Enums
Create a distinct enum type accessed through `EnumName.Member`. Named enums support comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`, `<=>`), `switch`, `is`, `typeof`, `string(...)`, and explicit `int(...)` conversion:

```flexa
enum Color {
  Red = 1,
  Green,
  Blue
}

var c: Color = Color.Green;
println(c, " ", int(c), " ", c is Color); // Green 2 true
```

---

[← Back to Functions](functions) | [Next: Objects (Classes & Interfaces) →](objects)
