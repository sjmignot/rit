# rit

`rit` is a small Git implementation written in Rust as part of the [CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git).

The project is intentionally focused on learning Git internals by implementing a subset of Git plumbing commands from scratch.

## Implemented commands

- `rit init` — initialize a new Git repository in the current directory.
- `rit cat-file -p <object-sha>` — pretty-print a Git object.
- `rit hash-object -w <file>` — write a file as a blob object and print its SHA-1 hash.
- `rit ls-tree [--name-only] <tree-sha>` — list the entries in a tree object.

## Requirements

- Rust toolchain with Cargo installed.

## Build

```sh
cargo build
```

## Run

You can run the binary directly with Cargo:

```sh
cargo run -- init
cargo run -- hash-object -w path/to/file
cargo run -- cat-file -p <object-sha>
cargo run -- ls-tree --name-only <tree-sha>
```

The CodeCrafters runner invokes the project through `your_program.sh`, which builds and runs the Rust binary.

## Testing locally

`rit` reads and writes the `.git` directory in the current working directory. To avoid modifying this repository's own `.git` directory while experimenting, run commands from a separate scratch directory:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

For convenience, you can create a shell alias:

```sh
alias rit=/path/to/rit/your_program.sh

mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
rit init
```

## Tests

Run the Rust test suite with:

```sh
cargo test
```

## Notes

This is not intended to be a drop-in replacement for Git. It is a learning project that implements selected Git object and repository operations.
