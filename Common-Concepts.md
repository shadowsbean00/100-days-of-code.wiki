
- [immutable](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#immutable)
- [Data Type](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#data_type)


immutable 
============

In rust, variables are immutable by default.

You can make them mutability by add mut in front of the variable name.

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}
```
```bash
variables bean $ cargo build
error[E0384]: cannot assign twice to immutable variable `x`
 --> src/main.rs:4:5
  |
2 |     let x = 5;
  |         -
  |         |
  |         first assignment to `x`
  |         help: make this binding mutable: `mut x`
3 |     println!("The value of x is: {}", x);
4 |     x = 6;
  |     ^^^^^ cannot assign twice to immutable variable
```

### difference between variable & constants

- constants are not allowed to use mut, they are always immutable.
- declare constants using const instead of let.
- the type of constants must be annotated.
- constants can be declared in any scope.
- constants may be set only to a constant expression.

```rust
const MAX_POINTS: u32 = 100_000;
```

### shadowing

```rust
  fn main() {
     let x = 5;
     println!("The value of x is: {}", x);
     let x = x + 1;
     println!("The value of x is: {}", x);
  }
```

This program above first binds x to a value of 5. Then it shadows x by repeating let x = 

#### shadowing & mut

- compile-time error happens if we accidentally try to reassign to a variable without using the let keyword.
- use the let keyword again, we can change the type of the value but reuse the same name.

data_type
============

Rust is a statically typed language, most times, the compiler can usually infer what type we want to use based on the value and how we use it.

|signed | unsigned |
| -(2n - 1) to 2n - 1 - 1 | 0 to 2n - 1 |

![Date Type](https://github.com/shadowsbean00/100-days-of-code/blob/master/img/rust/data_type.png)
