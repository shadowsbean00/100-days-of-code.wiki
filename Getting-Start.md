rustup
============

rustup is a command line tool for managing Rust versions and associated tools.

check whether or not have installed Rust correctly

```bash
rustup --version
rustup 1.21.1 (7832b2ebe 2019-12-20)
```

rustc
============

rustc is the compiler for the Rust programming language, provided by the project itself. Compilers take your source code and produce binary code, either as a library or executable.

```bash
fn main() {
    println!("Hello, world!");
}
hello_world bean $ rustc main.rs
hello_world bean $ ./main 
Hello, world!
```


