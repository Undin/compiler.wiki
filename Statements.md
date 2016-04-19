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