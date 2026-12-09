# rit

`rit` is a small Git implementation written in Rust for the
[CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git).
The project is intended as a learning exercise for Git internals, including the
`.git` directory layout, object storage, SHA-1 object IDs, and tree traversal.

## Implemented commands

The CLI currently supports a subset of Git commands:

| Command | Description |
| --- | --- |
| `rit init` | Creates a new `.git` directory with `objects`, `refs`, and `HEAD`. |
| `rit cat-file -p <blob-sha>` | Decompresses and prints the contents of a blob object. |
| `rit hash-object -w <file>` | Stores a file as a blob object and prints its SHA-1 hash. |
| `rit ls-tree [--name-only] <tree-sha>` | Lists entries in a tree object. |

## Requirements

- Rust 1.80 or newer
- Cargo

## Building

```sh
cargo build
```

For an optimized build:

```sh
cargo build --release
```

## Running locally

Use Cargo to run the binary from this repository:

```sh
cargo run -- init
cargo run -- hash-object -w path/to/file.txt
cargo run -- cat-file -p <blob-sha>
cargo run -- ls-tree --name-only <tree-sha>
```

The CodeCrafters helper script also builds and runs the program:

```sh
./your_program.sh init
```

## Safe local testing

Commands such as `init` and `hash-object -w` read from and write to the `.git`
directory in the current working directory. To avoid modifying this repository's
own `.git` directory while experimenting, run the program from a temporary
folder:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

You can add a shell alias to make this easier:

```sh
alias rit=/path/to/rit/your_program.sh

mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
rit init
```

## Project layout

```text
src/main.rs        CLI argument parsing and command dispatch
src/cmd/           Command implementations
src/types.rs       Git object parsing, hashing, storage, and pretty-printing
your_program.sh    CodeCrafters-compatible local runner
```

## Running tests

```sh
cargo test
```
