# Advanced Examples

In this section, we'll explore advanced examples that demonstrate the power and flexibility of the Flexa programming language. These examples combine multiple features of Flexa, such as functions, control structures, data manipulation, and built-in libraries, to solve real-world problems.

---

## Example 1: File Processing

This example reads a file, drops its empty lines, and writes the result to a new file. It calls `flx::read(file)` with the prefix because a bare `read` is the built-in console input.

```flexa
using flx.core.files;
using flx.std.strings;
include namespace flx;
fun process_file(input_file: string, output_file: string): void {
  if (not path_exists(input_file)) {
    throw "File not found: " + input_file;
  }
  var file = open(input_file, MODE_READ);
  var content = flx::read(file);
  close(file);
  var lines: string[] = split(content, "\n");
  var output = "";
  var count = 0;
  foreach (var line: string in lines) {
    if (line != "") {
      output += line + "\n";
      count++;
    }
  }
  var out = open(output_file, MODE_WRITE);
  write(out, output);
  close(out);
  println("File processed successfully: ", count, " lines.");
}
try {
  process_file("input.txt", "output.txt");
} catch (error) {
  println("Error processing file: ", error.error);
}
```

---

## Example 2: HTTP API Client

This example demonstrates how to make an HTTP GET request to an API and process the response.

```flexa
using flx.core.HTTP;
include namespace flx;
fun fetch_data(hostname: string, path: string): string {
  var response: HttpResponse = request(HttpRequest{
    hostname=hostname,
    path=path,
    method=GET
  });
  if (response.status != 200) {
    throw "Failed to fetch data: " + string(response.status);
  }
  return response.data;
}
try {
  var data = fetch_data("api.example.com", "data");
  println("Received data: ", data);
} catch (error) {
  println("Error fetching data: ", error.error);
}
```

---

## Example 3: Custom Data Structure

This example shows how to create and use a custom data structure (a stack) using Flexa's structs and functions.

```flexa
struct MyStack {
  var items: any[];
}
fun push(stack: MyStack, item: any): void {
  stack.items += {item};
}
fun peek(stack: MyStack): any {
  if (len(stack.items) == 0) {
    throw "Stack is empty";
  }
  return stack.items[len(stack.items) - 1];
}
fun pop(stack: MyStack): any {
  var top = peek(stack);
  var rest: any[] = {};
  for (var i = 0; i < len(stack.items) - 1; i++) {
    rest += {stack.items[i]};
  }
  stack.items = rest;
  return top;
}
fun is_empty(stack: MyStack): bool {
  return len(stack.items) == 0;
}
var stack = MyStack{items={}};
push(stack, 10);
push(stack, 20);
push(stack, 30);
println("Top item: ", peek(stack));       // Output: Top item: 30
println("Popped item: ", pop(stack));     // Output: Popped item: 30
println("Top item: ", peek(stack));       // Output: Top item: 20
println("Is stack empty? ", is_empty(stack)); // Output: Is stack empty? false
```

---

## Example 4: Recursive Directory Traversal

This example demonstrates how to recursively traverse a directory and list all files. `list_dir` returns the entry names only, so the path is built before the recursive call.

```flexa
using flx.core.files;
include namespace flx;
fun list_files(directory: string): void {
  var entries: string[] = list_dir(directory);
  foreach (var entry: string in entries) {
    var path = directory + "/" + entry;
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

## What's Next?

Now that you've seen some advanced examples of Flexa in action, check the [FAQ and Common Issues](faq-and-common-issues) section for answers to common questions.

---

[← Back to Built-in Functions](built-in-functions) | [Next: FAQ and Common Issues →](faq-and-common-issues)
