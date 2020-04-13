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

Cargo 
============

Cargo is the Rust package manager. 

Cargo downloads your Rust package’s dependencies, compiles your packages, makes distributable packages, and uploads them to crates.io

```bash
hello_world bean $ cargo --version
cargo 1.42.0 (86334295e 2020-01-31)
```

### create project with cargo

```bash
projects bean $ cargo new hello_cargo
     Created binary (application) `hello_cargo` package
```
