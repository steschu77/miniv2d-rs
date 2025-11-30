# Minimalistic 2D Maths Rust Library
![Rust Workflow](https://github.com/steschu77/miniv2d-rs/actions/workflows/ci.yml/badge.svg)

Mini2D is a minimalistic library that provides support 2D vector calculus.

## Features

* Vector math operations

## Usage

Add the following to your `Cargo.toml`:

```toml
[dependencies]
mini2d = { git = "https://github.com/steschu77/miniv2d-rs.git" }
```

In your Rust code, you can use the library like this:

```rust
use miniv2d::*;

fn main() {
    let v = V2::new([3.0, 4.0]);
    let len = v.length();
    ...
}
```

## License

This project is licensed under the MIT license.
