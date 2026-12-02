[![progress-banner](https://backend.codecrafters.io/progress/git/69698e4e-cf60-4d81-8523-48e3ec9b5be9)](https://app.codecrafters.io/users/codecrafters-bot?r=2qF)

# rit

`rit` is a small Git-compatible command-line tool written in Rust. It is being
built as part of the [CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git)
and implements Git internals step by step.

The project currently supports working with local Git object storage, including
initializing a repository, writing blob objects, reading objects, and listing tree
contents.

## Supported commands

```sh
rit init
rit hash-object -w <file>
rit cat-file -p <object-sha>
rit ls-tree [--name-only] <tree-sha>
```

### `init`

Creates a new `.git` directory in the current working directory with the basic
layout required by Git:

```sh
rit init
```

### `hash-object`

Stores a file as a compressed blob object under `.git/objects` and prints its
SHA-1 object hash:

```sh
rit hash-object -w path/to/file.txt
```

### `cat-file`

Pretty-prints the contents of an object:

```sh
rit cat-file -p <object-sha>
```

### `ls-tree`

Lists the entries in a tree object:

```sh
rit ls-tree <tree-sha>
rit ls-tree --name-only <tree-sha>
```

## Development

This repository uses Cargo. Run the test suite with:

```sh
cargo test
```

Build the binary with:

```sh
cargo build
```

You can run commands directly through Cargo while developing:

```sh
cargo run -- init
cargo run -- hash-object -w README.md
```

## Testing locally

`rit` operates on the `.git` directory in the current working directory. Running
commands from this repository can modify this repository's own `.git` directory,
so it is safer to test from a scratch directory:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

For convenience, add an alias while iterating locally:

```sh
alias rit-dev=/path/to/rit/your_program.sh

mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
rit-dev init
```
