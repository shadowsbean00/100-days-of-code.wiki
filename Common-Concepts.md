
- [immutable](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#immutable)
- [Data Type](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#data_type)
- [Functions](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#functions)
- [Control Flow](https://github.com/shadowsbean00/100-days-of-code/wiki/Common-Concepts#control_flow)


Immutable 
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


![Date Type](https://github.com/shadowsbean00/100-days-of-code/blob/master/img/rust/data_type.png)

functions
============

In function signatures, must declare the type of each parameter.

Rust is an expression-based language.

### statements & expression

- Statements are instructions that perform some action and do not return a value. 
- Expressions evaluate to a resulting value.

Function bodies are made up of a series of statements optionally ending in an expression.

```rust
fn main() {            # function definitions is a statement
     let x = 5;        # let is a statement 
 
     let y = {         # {} create a new scope is a expression
         let x = 3;
         x + 1         # expressions do not include ending semicolons
                       # adding a semicolon to the end of an expression will turn it into a statement and not will return a value
     };
 
     println!("The value of x is: {}, y is: {}", x, y);
 }
```

### return values

In Rust, the return value of the function is synonymous with the value of the final expression in the block of the body of a function.

We can return early from a function by using the return keyword and specifying a value, but most functions return the last expression implicitly.

```rust
fn five() -> i32 {    # we can declare function return type after an arrow (->)
     5                # an expression with no ; it is also the function's return value
 }
 fn main() {
     let x = five();
     println!("The value of x is: {}", x);
 }
```

control_flow
============

### if

Rust will not automatically try to convert non-Boolean types to a Boolean. We must be explicit and always provide if with a Boolean as its condition

```rust
fn main() {
     let number = 3;
 
     if number {
         println!("true");
     } else {
         println!("false");
     }
 }
```bash
branches bean $ cargo build
   Compiling branches v0.1.0 (/rust/projects/branches)
error[E0308]: mismatched types
 --> src/main.rs:4:8
  |
4 |     if number {
  |        ^^^^^^ expected `bool`, found integer

error: aborting due to previous error
```

if is an expression, so we can use it on the right side of a let statement.

```rust
 fn main() {
     let number = 3;
 
      let x = if number != 0 {
          5
      } else {
          6
      };
  
      println!("The value of x is: {}", x);
  }
```

### loop

We can add the value returned after the break expression we use to stop the loop.

```rust
 fn main() {
     let mut counter = 0;
 
     let result = loop {
         counter += 1;
         if counter == 10 {
             break counter * 2;
         }
     };
 
     println!("The result is {}", result);
 }
```

### while

### for

