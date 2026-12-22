# Data Structures

Data structures allow you to organize and store data efficiently. Flexa provides built-in support for arrays and structs, which are essential for managing collections of data and creating custom types. In this section, we'll explore how to use these data structures effectively.

---

## Arrays

Arrays are collections of elements of the same type. They are useful for storing and manipulating sequences of data.

### Declaring Arrays

Arrays are declared using the following syntax:

```flexa
var array_name: type[] = {element1, element2, ...};
```

- `array_name`: The name of the array.
- `type`: The type of elements in the array.
- `element1`, `element2`, ...: The initial elements of the array.

#### Example

```flexa
var numbers: int[] = {1, 2, 3, 4, 5};
var names: string[] = {"Alice", "Bob", "Charlie"};
```

### Declaring Array Size

Arrays can be defined with a fixed size using the following syntax:

```flexa
var numbers: int[5] = {1, 2, 3, 4, 5};
var names: string[3] = {"Alice", "Bob", "Charlie"};
```

### Initializing Fixed-Size Arrays

When an array has a fixed size (e.g. `int[10]`), you can initialize it in different ways:

| Syntax                          | Description                                            |
| ------------------------------- | ------------------------------------------------------ |
| `var arr: int[10];`             | Declares the variable with the array type only; it has no value until an array is assigned to it |
| `var arr: int[10] = {};`        | Initializes all positions with `null`                  |
| `var arr: int[10] = {0};`       | Initializes all positions with the value `0`           |
| `var arr: int[10] = {1,2,...};` | Initializes with explicit values per index             |

Reading `arr` declared as `var arr: int[10];` before assigning it fails with `variable 'arr' is undefined`, and `arr[0] = 7;` fails at runtime. Assign an array first (`arr = {7, 8, 9};`).

The size can come from a variable (`var parts: string[n] = {""};`), and each dimension of a multidimensional array takes its own size (`var grid: int[2][3];`). The interpreter does not check that an explicit list matches the size: `var d: int[3] = {1, 2, 3, 4};` gives an array of length 4.

#### Example

```flexa
var empty: int[5] = {};       // All values are null
var zeros: int[5] = {0};      // All values are 0
var data: int[5] = {1,2,3,4,5}; // Explicit initialization
```

### Accessing Array Elements

Array elements are accessed using their index (starting from 0):

```flexa
var first_number = numbers[0]; // first_number = 1
var second_name = names[1];    // second_name = "Bob"
```

### Modifying Array Elements

You can modify array elements by assigning new values to specific indices:

```flexa
numbers[0] = 10; // numbers = {10, 2, 3, 4, 5}
```

### Array Length

The length of an array can be obtained using the `len` function:

```flexa
var count = len(numbers); // count = 5
```

### Iterating Over Arrays

You can use a `foreach` loop to iterate over the elements of an array:

```flexa
foreach (var num in numbers) {
  println("Number: ", num);
}
```

For an array of strings, give the loop variable its type (`foreach (var name: string in names)`); see the known limitation in [Control Structures](control-structures).

---

## Structs

Structs are user-defined types that group related data together. They are useful for creating complex data structures.

### Declaring Structs
Structs are declared using the `struct` keyword, followed by the struct name and a block of fields.

```flexa
struct StructName {
  var field1: type;
  var field2: type;
  ...
}
```

- `StructName`: The name of the struct.
- `field1`, `field2`, ...: The fields (variables) of the struct.

#### Example
```flexa
struct Person {
  var name: string;
  var age: int;
}
```

### Creating Struct Instances
You can create instances of a struct using the struct name followed by a block of field assignments.

```flexa
var person: Person = Person{name="Alice", age=30};
```

### Accessing Struct Fields
Struct fields are accessed using the dot (`.`) operator.

```flexa
println(person.name); // Prints "Alice"
println(person.age);  // Prints 30
```

### Modifying Struct Fields
You can modify struct fields by assigning new values.

```flexa
person.age = 31; // person.age is now 31
```

### Nested Structs
Structs can contain other structs as fields.

```flexa
struct Address {
  var street: string;
  var city: string;
}

struct Employee {
  var name: string;
  var address: Address;
}

var employee: Employee = Employee{
  name="Bob",
  address=Address{street="123 Main St", city="Springfield"}
};

println(employee.address.city); // Prints "Springfield"
```

### Unpacking Struct Variables

In Flexa, variables of type `struct` can be *unpacked* directly into multiple variables using square brackets. This allows you to extract fields from a struct instance in a single line.

#### Syntax

```flexa
var [field1, field2, ...] = struct_variable;
```

Each variable on the left-hand side takes the value of the field with the same name, so the order does not matter. A name that is not a field of the struct is rejected (`'nm' is not a member of 'Person'`).

#### Example

Given a struct:

```flexa
struct Person {
  var name: string;
  var age: int;
}
```

You can unpack an instance as follows:

```flexa
var person1 = Person{name="Alice", age=30};
var [age, name] = person1;

println(name); // "Alice"
println(age);  // 30
```

This feature improves readability and reduces boilerplate when working with structured data.

### Iterating Over Structs
You can use a `foreach` loop to iterate over the key-value pairs of an struct. Each item is a built-in `Entry` struct (no import needed) with the fields `key` and `value`.

```flexa
foreach (var entry: Entry in person) {
  println(entry.key, ": ", entry.value);
}
```

Unpacked declarations can be used to get key-value entries too.

```flexa
foreach (var [key, value] in person) {
  println(key, ": ", value);
}
// age: 30
// name: Alice
```

In the current interpreter, the fields come in alphabetical order of their names, not in the order of the declaration.

---

## Array of Structs

You can create arrays of structs to manage collections of complex data.

```flexa
var people: Person[] = {
  Person{name="Alice", age=30},
  Person{name="Bob", age=25},
  Person{name="Charlie", age=35}
};

for (var i = 0; i < len(people); i++) {
  println(people[i].name, " is ", people[i].age, " years old.");
}
```

In the current interpreter, `foreach` over an array of structs is rejected (`'name' is not a member of 'Entry'`), so the example iterates by index.

---

## What's Next?

Now that you understand how to work with arrays and structs, it's time to learn about **error handling** in Flexa. Head over to the [Error Handling](error-handling) section to dive deeper.

---

[← Back to Functions](functions) | [Next: Error Handling →](error-handling)
