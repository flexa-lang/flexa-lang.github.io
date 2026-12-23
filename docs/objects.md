# Objects (Classes & Interfaces)

Flexa v0.3 supports object-oriented programming with **classes**, **visibility blocks**, **static members**, **single inheritance**, and **interfaces**.

---

## Classes and Visibility Blocks

Members declared outside a visibility block are **`private`** by default (except `init`, which is always `public`). Use `public { }`, `protected { }`, and `private { }` blocks to control access:

```flexa
class Counter {
  var _count: int = 0; // private by default

  public {
    init(start: int = 0) {
      self._count = start;
    }

    fun inc(step: int = 1): int {
      self._count += step;
      return self._count;
    }

    fun value(): int {
      return self._count;
    }
  }
}

var c = Counter(10);
println(c.inc(5)); // 15
```

- `self` refers to the current instance.
- Methods can also be taken as bound function values: `var f = c.value; println(f());`.
- A `const` field without a default value can be assigned once inside `init`.

---

## Static Members

Declare class-level fields and methods inside a `static { }` block (which can be placed inside `public`, `protected`, or `private`):

```flexa
class IdGen {
  static {
    var _next: int = 1;
  }

  public {
    static {
      fun next(): int {
        var id = IdGen._next;
        IdGen._next++;
        return id;
      }
    }
  }
}

println(IdGen.next(), " ", IdGen.next()); // 1 2
```

---

## Single Inheritance (`extends` and `super`)

A class may extend one parent class. Overridden methods are dispatched dynamically at runtime. Use `super.init(...)` in constructors and `super.method(...)` to call parent methods:

```flexa
class Animal {
  protected {
    var name: string;
  }

  public {
    init(name: string) {
      self.name = name;
    }

    fun speak(): string {
      return self.name + " makes a sound";
    }
  }
}

class Dog extends Animal {
  public {
    init(name: string) {
      super.init(name);
    }

    fun speak(): string {
      return self.name + " barks";
    }
  }
}

var pet: Animal = Dog("Rex");
println(pet.speak());        // Rex barks
println(pet is Dog);         // true
println(pet is Animal);      // true
```

---

## Interfaces (`interface` and `implements`)

Interfaces declare required method signatures and may also provide default method implementations. A class can implement one or more interfaces:

```flexa
interface Greeter {
  fun name(): string;

  fun greet(): string {
    return "Hello, " + self.name() + "!";
  }
}

class User implements Greeter {
  var _name: string;

  public {
    init(name: string) {
      self._name = name;
    }

    fun name(): string {
      return self._name;
    }
  }
}

var g: Greeter = User("Alice");
println(g.greet());     // Hello, Alice!
println(g is Greeter);  // true
```

---

## Custom Iteration (`Iterable` and `Iterator`)

The prelude defines two interfaces:
```flexa
interface Iterator {
  fun has_next(): bool;
  fun next(): any;
}

interface Iterable {
  fun iterator(): Iterator;
}
```

Any class that implements `Iterable` can be used directly in a `foreach` loop:

```flexa
class RangeIterator implements Iterator {
  var _cur: int;
  var _end: int;

  public {
    init(start: int, end: int) {
      self._cur = start;
      self._end = end;
    }

    fun has_next(): bool { return self._cur < self._end; }

    fun next(): any {
      var v = self._cur;
      self._cur++;
      return v;
    }
  }
}

class Range implements Iterable {
  var _start: int;
  var _end: int;

  public {
    init(start: int, end: int) {
      self._start = start;
      self._end = end;
    }

    fun iterator(): Iterator {
      return RangeIterator(self._start, self._end);
    }
  }
}

foreach (var i in Range(1, 4)) {
  println(i); // 1, 2, 3
}
```

---

[← Back to Data Structures](data-structures) | [Next: Error Handling →](error-handling)
