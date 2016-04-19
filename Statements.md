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
## Print and println
There are `print` and `println` statements to print to standart output `bool` and `i32` values.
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