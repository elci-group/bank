# Bank

![Bank](assets/Bank.png)

Bank is a Rust command-line utility for creating files and directories and updating timestamps. It combines common `mkdir` and `touch` workflows and can create missing parent directories.

## Try it

Build from source with [3form](https://github.com/elci-group/3form) checked out as an adjacent directory called `3form`, as required by [Cargo.toml](Cargo.toml).

```sh
cargo build
cargo run -- --help
cargo run -- --directory --parents scratch/bank-demo
cargo run -- --file scratch/bank-demo/example.txt
cargo run -- --no-create scratch/bank-demo/example.txt
```

Use `--file` or `--directory` to make the intended type explicit. For timestamps, choose one of `--date`, `--timestamp` or `--reference`. Run `cargo test` from this repository to run its tests.

![Bank demo](assets/bank.gif)

[MIT licence](LICENSE)
