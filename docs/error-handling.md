# Error Handling

In Flexa v0.3, exceptions are **classes** provided by the automatically imported prelude (`flx.prelude`), with typed `try` / `catch` dispatch and `throw`.

---

## Prelude Exception Hierarchy

No `using` statement is required for the built-in exception classes:

- **`Exception(message: string = "", code: int = 0)`** — base exception class with public fields `message` and `code`. All VM runtime errors are thrown as `Exception`.
- **`IndexError`** (extends `Exception`) — thrown by standard library collections for out-of-bounds indices or empty-collection access.
- **`KeyError`** (extends `Exception`) — thrown by `Dictionary` and `Hashtable` when a key is not found.
- **`ValueError`** (extends `Exception`) — thrown for invalid values (e.g., `sqrt(-1.0)`, invalid FML syntax, `Dictionary.parse_struct` on a non-struct).

You can define your own exception subclasses by extending `Exception` or any of its subclasses.

---

## `try` / `catch` by Type

A `try` block may have one or more `catch` blocks, tested **in order**. If no `catch` matches, the exception is automatically rethrown with its original stack trace:

```flexa
using flx.std.math;

try {
  println(sqrt(-4.0));
} catch (e: ValueError) {
  println("Value error: ", e.message);
} catch (e: Exception) {
  println("Other error: ", e.message, " (code=", e.code, ")");
}
```

Other supported `catch` forms:
- **Untyped catch**: `catch (e)` catches any `Exception`.
- **Unpacked catch**: `catch ([message, code])` unpacks the `message` and `code` fields.
- **Ignore error**: `catch (...)` catches and discards the exception.

---

## Throwing Exceptions

`throw` accepts an `Exception` (or subclass) instance, or a plain `string` (automatically wrapped in an `Exception`):

```flexa
class ValidationError extends ValueError {
  public {
    init(msg: string) {
      super.init(msg, 400);
    }
  }
}

fun check_positive(n: int) {
  if (n <= 0) {
    throw ValidationError("number must be positive");
  }
}

// Throwing a plain string creates Exception("something went wrong", 0)
// throw "something went wrong";
```

---

[← Back to Objects (Classes & Interfaces)](objects) | [Next: Built-in Libraries →](built-in-libraries)
