# Variable bindings
```rust
let a: i32 = 5;
```
Variable bindings are required to be initialized.

You may not use type annotations if type of initialization expression is uniquely determined.
```rust
let a = 5;
```

All variables are mutable so you can change their values.
```rust
let a = 5;
a = 10;
```
# Types
## Booleans
`bool` type has two value: `true` and `false`.
```rust
let a: bool = true;
let b = false;
```
### Supported operations
You can perform standard boolean operations: `&&`, `||` and `!`.
```rust
let a = true && false || true;
let b = !a;
```
Equal operation `==` and `!=` are also supported.
```rust
let a = true != false;
```

## Integers
`i32` is the 32-bit signed integer type.
```rust
let x: i32 = 5;
```
### Supported operations
* Arithmetic: `+`, `-`, `*`, `/`, `%`
* Equal: `==`, `!=`
* Comparison: `<`, `<=`, `>`, `>=`
```rust
let a = 5; // a: i32
let b = a + 6; // b: i32
let c = a > b; // c: bool
```

## Arrays
Array is a fixed-size list of elements of the same type.
```rust
let a = [1, 2, 3]; // a: [i32; 3]
```
Arrays has `[T; N]` type where `T` is type of elements and `N` is a compile-time constant, for the length of the array.

There’s a shorthand for initializing each element of an array to the same value:
```rust
let a = [0; 10]; // a: [i32; 10]
```

Element type does not have to be primitive, array can contain any supported type:
```rust
let m = [[1, 2], [3, 4]]; // m: [[i32; 2]; 2]
```

### Array indexing
Arrays support access to element by index:
```rust
let a = [1, 2, 3];
let e = a[1];
a[2] = 0;
```

## Tuples
A tuple is an ordered list of fixed size.
```rust
let t: (i32, bool) = (1, false);
```

Note: one length tuples are not supported.

Like arrays tuples can contain any supported types:

```rust
let t = ((1, 2), 3); // t: ((i32, i32), i32)
```

### Tuple indexing
You can also access fields of a tuple with indexing syntax:
```rust
let t = (1, 2, 3);
let x = t.0;
let y = t.1;
let z = t.2;
```

Also it allows  to change field value by index:
```rust
let t = (1, 2, 3);
t.1 = 4;
```

### Destructuring let
You can access the fields in a tuple through a destructuring let:
```rust
let t = (1, 2, 3);
let (x, y, z) = t;
```

# Functions
Every program has at least one function, the `main` function:
```rust
fn main() -> i32 {
    return 0;
}
```

Each function must have return type and `return` expression in its body.

Functions may have arguments. Unlike `let`, you must declare the types of function arguments.
```rust
fn add(x: i32, y: i32) -> i32 {
    return x + y;
}
```

Each supported type can be passed to function and can be returned from it:
```rust
fn toArray(t: (i32, i32)) -> [i32; 2] {
    return [t.0, t.1];
}
```

Function overloading is not allowed.

## Extension functions
You can extend any type with extension function and use point syntax for this type:
```rust
fn main() -> i32 {
    let a = 1.isEven(); // point syntax
    let b = isEven(1); // standard syntax is also allowed for extension function
    return 0;
}

fn i32.isEven(self) -> bool {
    return self % 2 == 0;
}
```

# Global variables
You can declare variable out of function scope and use it in functions:
```rust
let a = 5;

fn main() -> i32 {
    return a;
}
```

As local variables globals must be initialized at the declaration, but in contrast to the local variable initialization expression must be constant.

# Control flow
## If
Supported C-like `if`.

`if` with only `then` branch:
```rust
let x = 5;
if (x > 0) {
    x = x + 1;
}
```

`if` with `then` and `else` branches:
```rust
let x = 5;
if (x > 0) {
    x = x + 1;
} else {
    x = x * 2;
}
```

Expression in parentheses must have `bool` types. Braces are required.

## Loops
Supported C-like `while`.
```rust
let x = 5;
while (x > 0) {
    x = x - 1;
}
```

Expression in parentheses must have `bool` types. Braces are required.

# I/O
## Print
There are `print` and `println` statements to print to standard output `bool` and `i32` values.
```rust
let x = 5;
println(x);
```

## Read
You can read from standard input `bool` or `i32` value with `read` statement:
```rust
let x = 0;
read(x);
```

To avoid some boilerplate code there are builtin `readI32()` and `readBool()` functions:
```rust
let x = readI32();
```