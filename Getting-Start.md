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
projects bean $ cd hello_cargo/
hello_cargo bean $ ls -al
staff  192  4 14 06:58 .
staff  128  4 14 06:58 ..
staff  288  4 14 06:58 .git
staff    8  4 14 06:58 .gitignore
staff  232  4 14 06:58 Cargo.toml
staff   96  4 14 06:58 src
hello_cargo bean $ cat Cargo.toml 
[package]
name = "hello_cargo"
version = "0.1.0"
authors = ["shadowsbean <xxxxxx@gmail.com>"]
edition = "2018"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
hello_cargo bean $ cat src/main.rs 
fn main() {
    println!("Hello, world!");
}
```

Different from the code above rustc, Cargo generator a Cargo.toml file and put the code into src direcotry.

### build

```bash
hello_cargo bean $ cargo build
   Compiling hello_cargo v0.1.0 (rust/projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 6.18s
```

### build and run

```bash
hello_cargo bean $ cargo run
   Compiling hello_cargo v0.1.0 (rust/projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33s
     Running `target/debug/hello_cargo`
Hello, world!!
```
