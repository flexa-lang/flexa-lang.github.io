# Control Structures

Flexa provides standard conditionals, loops, and flow-control statements.

---

## Conditionals

### `if` / `else if` / `else`
```flexa
var score = 85;

if (score >= 90) {
  println("A");
} else if (score >= 80) {
  println("B");
} else {
  println("C");
}
```

### `switch`
```flexa
var day = 3;

switch (day) {
  case 1:
    println("Monday");
    break;
  case 2:
    println("Tuesday");
    break;
  case 3:
    println("Wednesday");
    break;
  default:
    println("Other");
}
```

---

## Loops

### `while` and `do-while`
```flexa
var i = 0;
while (i < 3) {
  println(i);
  i++;
}

var j = 0;
do {
  println(j);
  j++;
} while (j < 3);
```

### `for`
```flexa
for (var i = 0; i < 5; i++) {
  println(i);
}
```

### `foreach`
`foreach` iterates over any expression yielding an **array**, **string**, **struct**, or an object whose class implements **`Iterable`** (such as `List`, `Stack`, `Queue`, `Dictionary`, `Hashtable`, or your own classes):

```flexa
// Array
foreach (var n in {10, 20, 30}) {
  println(n);
}

// String (yields Unicode chars)
foreach (var ch in "Flexa") {
  println(ch);
}

// Struct (iterates fields in declaration order)
struct Point { var x: int; var y: int; }
foreach (var [key, value] in Point{1, 2}) {
  println(key, "=", value);
}

// Iterable class (e.g., Dictionary)
using flx.std.collections.dictionary;
var d = Dictionary();
d.emplace("a", 1);
d.emplace("b", 2);
foreach (var [key, value] in d) {
  println(key, " -> ", value);
}
```

---

## Flow Control

- `break`: Exits the innermost loop or `switch`.
- `continue`: Skips to the next iteration of the innermost loop.
- `return [expr]`: Returns from the current function or method.
- `exit(code)`: Terminates the program with an integer exit status.

---

[← Back to Variables and Constants](variables-and-constants) | [Next: Functions →](functions)
