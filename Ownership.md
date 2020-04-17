- [Ownership](https://github.com/shadowsbean00/100-days-of-code/wiki/Ownership#ownership)
- [Ownership and Functions](https://github.com/shadowsbean00/100-days-of-code/wiki/Ownership#ownership_functions)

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

ownership_functions
------------

Passing a value to a function are similar to those for assigning a value to a variable. 

Passing a variable to a function will move or copy, just as assignment does.

```rust
fn main() {
    let s = String::from("hello");  // s comes into scope

    takes_ownership(s);             // s's value moves into the function...
                                    // ... and so is no longer valid here

    let x = 5;                      // x comes into scope

    makes_copy(x);                  // x would move into the function,
                                    // but i32 is Copy, so it’s okay to still
                                    // use x afterward
    println!("Value of x is: {}", x); // yeah
    println!("Value of s is: {}", s); // error, because s had moved into the function 
} // Here, x goes out of scope, then s. But because s's value was moved, nothing
  // special happens.

fn takes_ownership(some_string: String) { // some_string comes into scope
    println!("{}", some_string);
} // Here, some_string goes out of scope and `drop` is called. The backing
  // memory is freed.

fn makes_copy(some_integer: i32) { // some_integer comes into scope
    println!("{}", some_integer);
} // Here, some_integer goes out of scope. Nothing special happens.
# cargo build
error[E0382]: borrow of moved value: `s`
  --> src/main.rs:13:21
   |
2  |     let s = String::from("hello");  // s comes into scope
   |         - move occurs because `s` has type `std::string::String`, which does not implement the `Copy` trait
3  | 
4  |     takes_ownership(s);             // s's value moves into the function...
   |                     - value moved here
...
13 |     println!("s:{}",s);
   |                     ^ value borrowed here after move
```

### Return Values and Scope

```rust
fn main() {
    let s1 = gives_ownership();         // gives_ownership moves its return
                                        // value into s1

    let s2 = String::from("hello");     // s2 comes into scope

    let s3 = takes_and_gives_back(s2);  // s2 is moved into
                                        // takes_and_gives_back, which also
                                        // moves its return value into s3
} // Here, s3 goes out of scope and is dropped. s2 goes out of scope but was
  // moved, so nothing happens. s1 goes out of scope and is dropped.

fn gives_ownership() -> String {             // gives_ownership will move its
                                             // return value into the function
                                             // that calls it

    let some_string = String::from("hello"); // some_string comes into scope

    some_string                              // some_string is returned and
                                             // moves out to the calling
                                             // function
}

// takes_and_gives_back will take a String and return one
fn takes_and_gives_back(a_string: String) -> String { // a_string comes into
                                                      // scope

    a_string  // a_string is returned and moves out to the calling function
}
```
------------