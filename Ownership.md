- [Ownership](https://github.com/shadowsbean00/100-days-of-code/wiki/Ownership#ownership)

ownership

############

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


############

############