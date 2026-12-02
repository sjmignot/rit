# rit

[![progress-banner](https://backend.codecrafters.io/progress/git/69698e4e-cf60-4d81-8523-48e3ec9b5be9)](https://app.codecrafters.io/users/codecrafters-bot?r=2qF)

`rit` is a small Git implementation written in Rust for the
[CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git).
The project is intended as a learning exercise for Git internals, including the
`.git` directory layout, object storage, hashing, compression, and tree parsing.

## Supported commands

The command-line interface currently supports:

- `rit init` - initialize a new Git repository in the current directory.
- `rit cat-file -p <blob_sha>` - print the contents of a blob object.
- `rit hash-object -w <file>` - hash a file, write it to `.git/objects`, and print its SHA-1.
- `rit ls-tree [--name-only] <tree_sha>` - list entries in a tree object.

## Getting started

Build the project with Cargo:

```sh
cargo build
```

Run the CLI directly with Cargo:

```sh
cargo run -- init
cargo run -- hash-object -w README.md
```

The CodeCrafters runner invokes the project through `your_program.sh`:

```sh
./your_program.sh init
```

## Testing locally

`rit` operates on the `.git` folder in the current working directory. To avoid
modifying this repository's own `.git` directory while testing, run commands from
a separate scratch directory:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

You can also create a shell alias to make repeated local testing easier:

```sh
alias rit=/path/to/rit/your_program.sh

mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
rit init
```

## Development

Run the test suite with:

```sh
cargo test
```

Format the code before submitting changes:

```sh
cargo fmt
```
