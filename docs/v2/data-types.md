# Data Types

Flexa is dynamically typed, with optional type annotations. A variable declared with a type is checked before the program runs when the type of the value is known; a variable declared without one is `any` and accepts any value. Flexa supports a variety of data types, including primitive types, composite types, and special types. In this section, we'll explore these types in detail.

---

## Primitive Types

Primitive types are the basic building blocks of Flexa programs. They include:

### 1. **Boolean (`bool`)**
   - Represents a truth value: `true` or `false`.
   - Example:
     ```flexa
     var is_active: bool = true;
     var is_inactive: bool = false;
     ```

### 2. **Integer (`int`)**
   - Represents whole numbers (e.g., `42`, `-7`).
   - Example:
     ```flexa
     var age: int = 25;
     var i: int = 25;
     var io: int = 0o31;
     var ix: int = 0x19;
     var ib: int = 0b11001;
     var id: int = 0d25;
     ```

### 3. **Floating-Point (`float`)**
   - Represents decimal (64 bits precision) numbers (e.g., `3.14`, `-0.001`).
   - Example:
     ```flexa
     var pi: float = 3.1415;
     var em1 = 10e-1;
     var em0 = 10e-0;
     var e0 = 10e0;
     var ep0 = 10e+0;
     var e1 = 10e1;
     var ep1 = 10e+1;
     ```

### 4. **Character (`char`)**
   - Represents a single character (e.g., `'a'`). The literal holds one byte, so a character that takes more than one byte in UTF-8, like `'ç'` or `'😊'`, is rejected (`missing terminating ' character`); keep it in a string.
   - Example:
     ```flexa
     var grade: char = 'A';
     ```

### 5. **String (`string`)**
   - Represents a sequence of characters (e.g., `"Hello, Flexa!"`).
   - Example:
     ```flexa
     var message: string = "Welcome to Flexa!";
     ```
   - Strings delimited by backticks can span multiple lines and interpolate expressions with `${...}`. Double-quoted strings do not interpolate: `"hello ${name}"` prints the text as written.
   - Example:
     ```flexa
     var name = "Flexa";
     var n = 3;
     var text = `line one
     line two ${name} v${n + 1}`;
     println(text);
     // line one
     // line two Flexa v4
     ```

---

## Composite Types

Composite types are used to group multiple values together. They include:

### 1. **Arrays**
   - Represents a collection of elements of the same type.
   - Example:
     ```flexa
     var numbers: int[] = {1, 2, 3, 4, 5};
     var matrix: int[3][3] = {% raw %}{{1, 2, 3}, {1, 2, 3}, {1, 2, 3}}{% endraw %};
     var sized: int[5] = {0};  // size in the type, every position starts as 0
     var grid: int[2][3];      // size in the type, no value until assigned
     ```
   - The size can be given in the type for each dimension (`int[3]`, `int[2][3]`). See [Data Structures](data-structures) for the initialization rules.

### 2. **Structs**
   - Represents a user-defined type that groups related data.
   - Example:
     ```flexa
     struct Person {
       var name: string;
       var age: int;
     }

     var person: Person = Person{name="Alice", age=30};
     var person2: struct Person; // classes has precedence when identifing a type, so it's possible to disambiguity by using struct before struct type in case of has both struct and class with same name
     ```

### 2. **Classes**
   - Represents a user-defined object that has it's variables and methods.
   - Example:
     ```flexa
     class Car {
       var name: string;
       var model: string;
	   
       init(name, model) {
        self.name = name;
        self.model = model;
       }

       fun drive() {
        return true;
       }

     }

     var car: Car = Car("Gurgel", "Itaipu");
     var car2: class Car;
     ```
   - The closing brace of a `struct` or `class` declaration is not followed by `;` (`};` is a syntax error).

---

## Special Types

Flexa also supports special types for specific use cases:

### 1. **Function (`function`)**
   - Represents a function or lambda.
   - Example:
     ```flexa
     var greet: function = lambda (name: string) {
       println("Hello, " + name + "!");
     };
     ```

### 2. **Void (`void`)**
   - Represents the absence of a value. Used as a return type for functions that do not return anything.
   - Example:
     ```flexa
     fun say_hello(): void {
       println("Hello!");
     }
     ```

### 3. **Any (`any`)**
   - Represents a value of any type. Use with caution, as it bypasses type safety.
   - Example:
     ```flexa
     var data: any = 42; // Can hold any type
     data = "Now I'm a string!";
     ```

---

## Type Inference

Flexa supports type inference, which means you don't always need to explicitly specify the type of a variable. The compiler can infer the type based on the assigned value. An inferred variable will always have the any type, wich means that will accepts values of any type.

```flexa
var x = 10;       // x is any, but it's value is inferred as int
var y = 3.14;     // y is any, but it's value is inferred as float
var z = "Flexa";  // z is any, but it's value is inferred as string
z = 10;           // allowed, z is any
println(typeof(x)); // int, typeof reports the type of the value
```

When the type of the value is known before the program runs, a variable declared with a type only accepts values of that type; `var x: int = 10; x = "abc";` is rejected before the program runs (`invalid '=' operation for types 'int' and 'string'`). In the current interpreter, a value that is `any` at that point, such as an untyped parameter, is not checked: `fun f(x) { var b: int = x; return b; }` returns `"abc"` for `f("abc")`.

---

## Type Casting

Flexa allows you to explicitly convert values from one type to another using type casting.

```flexa
var a: int = 10;
var b: float = float(a); // Cast int to float, b is 10.0
var c = int(3.7);        // 3, the fraction is dropped
var d = string(5);       // "5"
```

---

## What's Next?

Now that you understand the data types supported by Flexa, it's time to learn how to operate values. Head over to the [Operators](operators) section to dive deeper.

---

[← Back to Basic Syntax](basic-syntax) | [Next: Operators →](operators)
