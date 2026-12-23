# Advanced Examples

Complete Flexa v0.3 examples combining modules, classes, interfaces, collections, and typed exception handling.

---

## Example 1: Custom `Iterable` Class

```flexa
class CountdownIterator implements Iterator {
  var _n: int;

  public {
    init(start: int) {
      self._n = start;
    }

    fun has_next(): bool {
      return self._n > 0;
    }

    fun next(): any {
      var v = self._n;
      self._n--;
      return v;
    }
  }
}

class Countdown implements Iterable {
  var _start: int;

  public {
    init(start: int) {
      self._start = start;
    }

    fun iterator(): Iterator {
      return CountdownIterator(self._start);
    }
  }
}

foreach (var n in Countdown(3)) {
  println(n); // 3, 2, 1
}
```

---

## Example 2: `Dictionary`, `JSON`, and `FML` with `ValueError`

```flexa
using flx.std.collections.dictionary;
using flx.std.DSL.FML;
using flx.std.DSL.JSON;

var cfg = fml_parse("host: \"localhost\"; port: 8080; tags: { \"v0.3\", \"vm\" };");
println(json_stringify(cfg));

try {
  fml_parse("broken: 1.2.3;");
} catch (e: ValueError) {
  println("Parse failed: ", e.message);
}
```

---

## Example 3: File Processing

```flexa
using flx.core.files;
using flx.std.strings;

fun count_non_empty_lines(path: string): int {
  var f = open(path, MODE_READ);
  var content = read(f);
  close(f);

  var lines = split(content, "\n");
  var count = 0;
  foreach (var line in lines) {
    if (trim(line) != "") {
      count++;
    }
  }
  return count;
}

try {
  println("Lines: ", count_non_empty_lines("notes.txt"));
} catch (e: Exception) {
  println("Error reading file: ", e.message);
}
```

---

## Example 4: Recursive Directory Traversal

```flexa
using flx.core.files;

fun list_files(directory: string): void {
  var entries = list_dir(directory);
  foreach (var entry in entries) {
    var path = join_path(directory, entry);
    if (is_dir(path)) {
      println("Directory: ", path);
      list_files(path);
    } else {
      println("File: ", path);
    }
  }
}

list_files(".");
```

---

[← Back to Built-in Functions & Prelude](built-in-functions) | [Next: FAQ and Common Issues →](faq-and-common-issues)
