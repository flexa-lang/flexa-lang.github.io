# Built-in Libraries

Flexa comes with a rich set of built-in libraries that provide essential functionality for common tasks such as file handling, networking, data manipulation, and more. These libraries are designed to make your development process faster and more efficient. In this section, we'll explore the available libraries and how to use them.

---

## Overview of Built-in Libraries

Here is a list of the main built-in libraries in Flexa:

1. **flx.core.console**: Provides functions for console control.
2. **flx.core.datetime**: Offers utilities for working with dates and times.
3. **flx.core.files**: Handles file operations like reading, writing, and managing files.
4. **flx.core.graphics**: Supports basic graphics operations (e.g., drawing shapes, rendering images).
5. **flx.core.HTTP**: Enables HTTP communication for web requests and APIs.
6. **flx.core.input**: Manages user input from devices like keyboards and mice.
7. **flx.core.sound**: Provides functionality for playing and manipulating audio.
8. **flx.core.gc**: Controls the garbage collector (`gc_collect`, `gc_enable`, `gc_set_max_heap`, ...).
9. **flx.core.os**: Exposes the operating system name and the current working directory (`flx::os.name`, `flx::os.cwd`).
10. **flx.core.sys**: Exposes the program arguments (`flx::sys.argv`).
11. **flx.std.collections.collection**: Implements common collection types (e.g., lists, sets).
12. **flx.std.collections.dictionary**: Supports key-value pair data structures.
13. **flx.std.collections.hashtable**: Implements hash tables for efficient data storage and retrieval.
14. **flx.std.collections.list**: Provides dynamic arrays and list operations.
15. **flx.std.collections.queue**: Implements queue data structures (FIFO).
16. **flx.std.collections.stack**: Implements stack data structures (LIFO).
17. **flx.std.DSL.FML**: Provides FML (Flexa Markup Language) parsing and serialization (`fml_parse`, `fml_stringify`).
18. **flx.std.DSL.JSON**: Provides JSON serialization of a `Dictionary` (`json_stringify`).
19. **flx.std.DSL.XML**: Provides XML serialization of a `Dictionary` (`xml_stringify`).
20. **flx.std.DSL.YAML**: Provides YAML serialization of a `Dictionary` (`yaml_stringify`).
21. **flx.std.arrays**: Offers advanced array manipulation functions.
22. **flx.std.chars**: Classifies characters (`is_letter`, `is_digit`, `is_alphanum`).
23. **flx.std.math**: Provides mathematical functions and constants.
24. **flx.std.print**: Enhances printing capabilities with formatting options.
25. **flx.std.random**: Implements random number generation and randomization utilities.
26. **flx.std.stopwatch**: Measures elapsed time for performance tracking.
27. **flx.std.strings**: Provides advanced string manipulation functions.
28. **flx.std.types**: Contais some useful struct types.
29. **flx.std.testing**: Offers tools for writing and running tests.

There is no `flx.std.DSL.CSV` nor `flx.std.utils`: `using` either of them fails with `file not found`.

---

## Using Built-in Libraries

To use a built-in library, you need to import it using the `using` keyword.

### Syntax
```flexa
using library_name;
```

### Example
```flexa
using flx.std.math;

println("The value of PI is: ", flx::PI);
```

The libraries declare their names in the `flx` namespace. Without the `flx::` prefix, `println(PI)` fails with `identifier 'PI' was not declared`. To use the names without the prefix, add `include namespace flx;` after the imports:

```flexa
using flx.std.math;

include namespace flx;

println("The value of PI is: ", PI);
```

---

## Examples of Common Libraries

### 1. **flx.core.console**
This library provides functions for interacting with the console.

```flexa
using flx.core.console;

include namespace flx;

// Check if console is visible (it's always starts visible)
if (not is_console_visible()) {
  show_console(true); // If it's not, we set visible
}

// Sets background and foreground color
set_console_color(CL_WHITE, CL_LIGHT_BLUE);

println("This is a colored console!");
```

### 2. **flx.core.files**
This library handles file operations.

```flexa
using flx.core.files;

include namespace flx;

var f = open("example.txt", MODE_READ);  // Open a file in read mode
var content = flx::read(f);              // Reads the contents of a file
close(f);
var fw = open("output.txt", MODE_WRITE); // Open a file in write mode
write(fw, content);                      // Writes content to a file
close(fw);
```

Call the file `read` as `flx::read(f)`. A bare `read(f)` goes to the built-in `read`, which prints `f` as a prompt and waits for console input.

Opening a file that does not exist does not throw: `is_open(f)` returns `false` and `flx::read(f)` returns an empty string. Check with `path_exists(path)` before opening.

### 3. **flx.core.HTTP**
This library enables HTTP communication.

```flexa
using flx.core.HTTP;

include namespace flx;

// Sends an HTTP GET request to https://api.example.com/data
var response: HttpResponse = request(HttpRequest {
  hostname="api.example.com",
  path="data",
  method=GET
});
println(response.data);
```

### 4. **flx.std.math**
This library provides mathematical functions and constants.

```flexa
using flx.std.math;

include namespace flx;

println("2 to the 10th: ", pow(2, 10)); // 1024.0
println("Absolute value of -7: ", abs(-7)); // 7
println("Value of PI: ", PI);
```

`sqrt` is declared but not implemented yet: calling it throws `sqrt not implemented`.

### 5. **flx.std.strings**
This library offers advanced string manipulation.

```flexa
using flx.std.strings;

include namespace flx;

var str = "Hello, Flexa!";
println("Uppercase: " + to_upper(str));
println("Lowercase: " + to_lower(str));
```

---

## Best Practices

1. **Import Only What You Need**: Import only the libraries you need to keep your code clean and efficient.
   ```flexa
   using flx.core.console;
   using flx.core.files;
   ```
   Each library is imported by its full name; there is no wildcard import (`using flx.core.*;` is a syntax error).

2. **Explore Library Documentation**: Each library has its own documentation. Refer to it for detailed usage instructions.

3. **Use Libraries to Avoid Reinventing the Wheel**: Leverage built-in libraries to save time and effort.

---

## What's Next?

Now that you're familiar with the built-in libraries, it's time to explore the **built-in functions** provided by Flexa. Head over to the [Built-in Functions](built-in-functions) section to learn more.

---

[← Back to Error Handling](error-handling) | [Next: Built-in Functions →](built-in-functions)
