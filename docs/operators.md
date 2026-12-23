# Operators

This page provides a reference to all operators available in Flexa v0.3.

---

## Arithmetic Operators

| Operator | Description                     |
| -------- | ------------------------------- |
| `+`      | Addition (and string/array concatenation) |
| `-`      | Subtraction                     |
| `*`      | Multiplication                  |
| `/`      | Division                        |
| `%`      | Modulo (remainder)              |
| `**`     | Exponentiation (power)          |
| `/%`     | Floor division                  |

---

## Comparison Operators

| Operator | Description                                                                                  |
| -------- | -------------------------------------------------------------------------------------------- |
| `==`     | Equal                                                                                        |
| `!=`     | Not equal                                                                                    |
| `<`      | Less than                                                                                    |
| `>`      | Greater than                                                                                 |
| `<=`     | Less than or equal                                                                           |
| `>=`     | Greater than or equal                                                                        |
| `<=>`    | Three-way comparison (`-1` if left < right, `0` if equal, `1` if left > right)               |

---

## Logical Operators

Logical operators short-circuit:

| Operator | Description |
| -------- | ----------- |
| `and`    | Logical AND |
| `or`     | Logical OR  |
| `not`    | Logical NOT |

---

## Bitwise Operators

| Operator | Description |
| -------- | ----------- |
| `&`      | Bitwise AND |
| `|`      | Bitwise OR  |
| `^`      | Bitwise XOR |
| `~`      | Bitwise NOT |
| `<<`     | Left shift  |
| `>>`     | Right shift |

---

## Assignment Operators

| Operator | Description               |
| -------- | ------------------------- |
| `=`      | Simple assignment         |
| `+=`     | Add and assign            |
| `-=`     | Subtract and assign       |
| `*=`     | Multiply and assign       |
| `/=`     | Divide and assign         |
| `%=`     | Modulo and assign         |
| `/%=`    | Floor division and assign |
| `**=`    | Power and assign          |
| `&=`     | Bitwise AND and assign    |
| `|=`     | Bitwise OR and assign     |
| `^=`     | Bitwise XOR and assign    |
| `<<=`    | Left shift and assign     |
| `>>=`    | Right shift and assign    |

---

## Increment and Decrement

Both prefix and postfix forms are supported:

| Operator | Description |
| -------- | ----------- |
| `++x`    | Increment by 1 and return the new value |
| `--x`    | Decrement by 1 and return the new value |
| `x++`    | Increment by 1 and return the previous value |
| `x--`    | Decrement by 1 and return the previous value |

---

## Membership Operator (`in`)

Checks whether a value is contained in an array or a character/substring is contained in a string:

```flexa
var has_two = 2 in {1, 2, 3};       // true
var is_vowel = 'a' in "aeiou";      // true
```

---

## Type Checking & Introspection Operators

In Flexa v0.3, the binary `is` operator replaces the legacy `is_struct`, `is_array`, and `is_any` operators:

| Operator | Description |
| -------- | ----------- |
| `x is T` | Returns `true` if `x` matches type `T` (primitive, `array`, `struct`, `class`, `function`, named `enum`, specific struct/class/parent class, or `interface`) |
| `typeof(x)` | Returns the runtime type name of `x` as a `string` (e.g. `"int"`, `"string"`, `"MyClass"`) |
| `typeid(x)` | Returns an integer ID for the runtime type of `x` |
| `refid(x)`  | Returns the reference ID of an object or array |

```flexa
var x: any = 42;
println(x is int);          // true
println({1, 2} is array);   // true
println(obj is Iterable);   // true if obj's class implements Iterable
```

---

## Ternary Operator

```flexa
var label = age >= 18 ? "adult" : "minor";
```

---

[← Back to Data Types](data-types) | [Next: Variables and Constants →](variables-and-constants)
