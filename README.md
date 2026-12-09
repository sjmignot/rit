# rit

`rit` is a small Git implementation written in Rust for the
[CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git).

The project is intentionally focused on learning Git internals by implementing a
subset of Git commands from scratch, including repository initialization and
basic loose-object operations.

## Implemented commands

- `rit init` — create a new `.git` directory with `objects`, `refs`, and `HEAD`.
- `rit cat-file -p <blob-sha>` — decompress and print a blob object.
- `rit hash-object -w <file>` — hash a file as a blob and write it to
  `.git/objects`.
- `rit ls-tree [--name-only] <tree-sha>` — list entries in a tree object.

## Requirements

- Rust 1.80 or newer
- Cargo

## Getting started

Clone the repository and build the binary:

```sh
git clone https://github.com/sjmignot/rit.git
cd rit
cargo build
```

Run the CLI directly with Cargo:

```sh
cargo run -- init
cargo run -- hash-object -w path/to/file
cargo run -- cat-file -p <blob-sha>
cargo run -- ls-tree --name-only <tree-sha>
```

The CodeCrafters runner invokes the project through `your_program.sh`, which
builds and runs the Rust implementation:

```sh
./your_program.sh init
```

## Testing locally

`rit` operates on the `.git` directory in the current working directory. To avoid
modifying this repository's own `.git` directory while experimenting, run it from
a temporary directory:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

You can also create an alias for convenience:

```sh
alias rit=/path/to/rit/your_program.sh

mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
rit init
```

Run the unit tests with:

```sh
cargo test
```

## Project layout

```text
src/main.rs          CLI argument parsing and command dispatch
src/cmd/            Command implementations
src/types.rs        Git object parsing, serialization, hashing, and printing
src/errors.rs       Error types
```

## Notes

This repository is part of a learning challenge and does not aim to be a full
replacement for Git. Behavior is implemented incrementally as challenge stages
are completed.
