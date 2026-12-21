# Functions

Functions in Flexa are declared with `fun` and are first-class values.

---

## Declaration and Calls

```flexa
fun add(a: int, b: int): int {
  return a + b;
}

println(add(5, 10)); // 15
```

Parameter and return types are optional (defaulting to `any`, or `void` when there is no `return` value):

```flexa
fun greet(name) {
  println("Hello, ", name, "!");
}
```

---

## Default Parameters

```flexa
fun greet(name: string = "Guest"): void {
  println("Hello, ", name, "!");
}

greet();        // Hello, Guest!
greet("Alice"); // Hello, Alice!
```

---

## Rest Parameters

A rest parameter (`...name`) collects zero, one, or more arguments into an array:

```flexa
fun sum(...values: int): int {
  var total = 0;
  foreach (var v in values) {
    total += v;
  }
  return total;
}

println(sum());        // 0
println(sum(7));       // 7
println(sum(1, 2, 3)); // 6
```

---

## Function Overloading

Functions may be overloaded by arity and parameter types. When an argument has static type `any` and multiple overloads share the same arity, Flexa selects the matching overload at **runtime** based on the argument's actual type:

```flexa
fun describe(x: int): string { return "int:" + string(x); }
fun describe(x: string): string { return "str:" + x; }

fun show(v: any) {
  println(describe(v));
}

show(42);     // int:42
show("hi");   // str:hi
```

---

## Lambdas and Closures

Anonymous functions are written with `lambda (...)` and capture variables from enclosing scopes:

```flexa
fun make_adder(base: int): function {
  return lambda (x: int): int {
    return base + x;
  };
}

var add10 = make_adder(10);
println(add10(5)); // 15
```

Higher-order functions accept functions or lambdas as `function` (or `any`) parameters:

```flexa
fun apply_twice(f: function, x: int): int {
  return f(f(x));
}

println(apply_twice(lambda (n: int): int { return n + 1; }, 5)); // 7
```

---

[← Back to Control Structures](control-structures) | [Next: Data Structures →](data-structures)
