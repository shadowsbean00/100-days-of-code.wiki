- [Ownership](https://github.com/shadowsbean00/100-days-of-code/wiki/Ownership#ownership)

ownership
------------

### ownership rules

- Each value in Rust has a variable that’s called its owner.
- There can only be one owner at a time.
- When the owner goes out of scope, the value will be dropped.

### variable scope

A scope is the range within a program for which an item is valid.

```rust
{                      // s is not valid here, it’s not yet declared
    let s = "hello";   // s is valid from this point forward

    // do stuff with s
}                      // this scope is now over, and s is no longer valid
```
- When s comes into scope, it is valid.
- It remains valid until it goes out of scope.

### move

```rust
 fn main() {
     let s1 = String::from("hello");
     let s2 = s1;
     println!("{} world!", s1);
 }
#cargo build
warning: unused variable: `s2`
 --> src/main.rs:3:9
  |
3 |     let s2 = s1;
  |         ^^ help: consider prefixing with an underscore: `_s2`
  |
  = note: `#[warn(unused_variables)]` on by default

error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:4:27
  |
2 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `std::string::String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |     println!("{} world!", s1);
  |                           ^^ value borrowed here after move
```

```rust
 fn main() {
     let s1 = "hello";
     let s2 = s1;
     println!("{} world!", s1);
 }
 #cargo run
 hello world!
```
What happend?

![move](https://github.com/shadowsbean00/100-days-of-code/blob/master/img/rust/String-move.svg)

String is allocated on the heap, and string literals is hardcoded into our program.

Rust will never automatically create “deep” copies of your data. 

Types such as integers that have a known size at compile time are stored entirely on the stack.

If a type has the Copy trait, an older variable is still usable after assignment.

Here are some of the types that are Copy:

- All the integer types, such as u32.
- The Boolean type, bool, with values true and false.
- All the floating point types, such as f64.
- The character type, char.
- Tuples, if they only contain types that are also Copy. For example, (i32, i32) is Copy, but (i32, String) is not.

### clone

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();
    println!("s1 = {}, s2 = {}", s1, s2);
}
#cargo run
s1 = hello, s2 = hello
```

############

############