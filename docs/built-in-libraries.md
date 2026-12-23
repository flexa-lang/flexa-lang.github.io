# Built-in Libraries

Flexa v0.3 ships with native core modules (`flx.core.*`) and a standard library written in Flexa (`flx.std.*`), plus the automatically imported `flx.prelude`.

---

## Core Modules (`flx.core.*`)

- **`flx.core.console`**: Console control, colors, `readch()`, and `err(text)` (writes to stderr).
- **`flx.core.datetime`**: Timestamps, `clock()`, `DateTime`, and formatting (`format_date_time`).
- **`flx.core.files`**: File and directory I/O (`open`, `read`, `write`, `close`, `list_dir`, `is_dir`, `get_cwd`, `join_path`).
- **`flx.core.gc`**: Garbage collector control and diagnostics.
- **`flx.core.graphics`**: 2D windowing, drawing primitives, fonts, and images (Win32).
- **`flx.core.HTTP`**: HTTP client requests (`request`, `HttpConfig`, `HttpResponse`).
- **`flx.core.input`**: Keyboard and mouse input utilities.
- **`flx.core.os`**: Operating system environment and working directory utilities.
- **`flx.core.sound`**: Audio playback utilities (Win32).
- **`flx.core.sys`**: Process arguments (`argv`), `system(cmd)`, and `sleep(ms)`.

---

## Standard Library (`flx.std.*`)

### Collections (Classes implementing `Iterable`)
- **`flx.std.collections.collection`**: Base doubly linked list `Collection` (`len`, `is_empty`, `clear`, `contains`, `index_of`, `to_array`, `iterator`).
- **`flx.std.collections.list`**: `List` (extends `Collection`: `append`, `append_at`, `remove`, `remove_at`, `get`, `get_at`, `set_at`, `copy`).
- **`flx.std.collections.stack`**: `Stack` (extends `Collection`: `push`, `pop`, `peek`, `copy`).
- **`flx.std.collections.queue`**: `Queue` (extends `Collection`: `enqueue`, `dequeue`, `front`, `back`, `copy`).
- **`flx.std.collections.dictionary`**: `Dictionary` — insertion-ordered hash map for keys of any type (`emplace`, `find`, `erase`, `contains`, `keys`, `to_array`, `len`, `is_empty`, `clear`, `copy`, static `Dictionary.parse_struct(s)`). Iterates as `KeyValue` (`key`, `value`) in insertion order.
- **`flx.std.collections.hashtable`**: `Hashtable` — string-keyed hash table (`put`, `get`, `delete`, `contains`, `len`, `is_empty`, `clear`, `copy`).

### DSLs
- **`flx.std.DSL.JSON`**: `json_stringify` (walks `Dictionary` in insertion order).
- **`flx.std.DSL.XML`**: `xml_stringify`.
- **`flx.std.DSL.YAML`**: `yaml_stringify`.
- **`flx.std.DSL.FML`**: `fml_parse` (throws `ValueError` on invalid syntax) and `fml_stringify`.

### Utilities
- **`flx.std.arrays`**: `slice`, `append`, `append_at`, `remove`, `remove_at`, `contains`, `sort`, `reverse`, etc.
- **`flx.std.chars`**: `is_letter`, `is_digit`, `is_alphanum`.
- **`flx.std.math`**: Constants (`PI`, `TAU`, `E`, `MAX_VALUE`) and functions (`sqrt`, `pow`, `abs`, `round`, `clamp`, `min`, `max`, `normalize`, `denormalize`, `hash`). `sqrt` throws `ValueError` for negative numbers.
- **`flx.std.print`**: Formatted printing helpers (`printf`, `printfln`, etc.).
- **`flx.std.random`**: `randomize`, `randf`, `randi`, `randf_range`, `randi_range`.
- **`flx.std.stopwatch`**: `StopWatch` class (`start()`, `stop()`, `elapsed()`, `print_elapsed()`).
- **`flx.std.strings`**: `substr`, `split`, `replace`, `trim`, `to_upper`, `to_lower`, `starts_with`, `ends_with`, etc.
- **`flx.std.testing`**: Test suite helpers (`start_test`, `end_test`, assertions).
- **`flx.std.types`**: `KeyValue` class and `Pair`, `Point`, `Size` structs.

---

## Examples

### Collections (`List` & `Dictionary`)
```flexa
using flx.std.collections.list;
using flx.std.collections.dictionary;

var items = List();
items.append("a");
items.append("b");
foreach (var item in items) {
  println(item);
}

var dict = Dictionary();
dict.emplace("first", 1);
dict.emplace("second", 2);
foreach (var [key, value] in dict) {
  println(key, "=", value);
}
```

### `StopWatch` and `math`
```flexa
using flx.std.stopwatch;
using flx.std.math;

var sw = StopWatch();
sw.start();
println("sqrt(16) = ", sqrt(16.0));
sw.stop();
println("elapsed: ", sw.elapsed(), " ms");
```

---

[← Back to Error Handling](error-handling) | [Next: Built-in Functions & Prelude →](built-in-functions)
