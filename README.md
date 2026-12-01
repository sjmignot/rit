# rit

`rit` is a small Rust implementation of a subset of Git. It is being built as part of the [CodeCrafters "Build Your Own Git" challenge](https://codecrafters.io/challenges/git).

## Supported commands

- `init` — create a new Git repository in the current directory.
- `cat-file -p <object-sha>` — print the contents of a Git object.
- `hash-object -w <file>` — hash a file as a blob and write it to `.git/objects`.
- `ls-tree [--name-only] <tree-sha>` — list entries in a tree object.

## Requirements

- Rust 1.80 or newer
- Cargo

## Running locally

Build and run the CLI with Cargo:

```sh
cargo run -- <command>
```

For example, initialize a test repository outside this source checkout:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/target/debug/rit init
```

You can also use the CodeCrafters wrapper script from another directory:

```sh
mkdir -p /tmp/rit-testing
cd /tmp/rit-testing
/path/to/rit/your_program.sh init
```

Avoid running `init` from the root of this repository unless you intend to operate on this repository's own `.git` directory.

## Development

Run the test suite with:

```sh
cargo test
```

Format the code with:

```sh
cargo fmt
```

## Project layout

- `src/main.rs` defines the CLI and dispatches subcommands.
- `src/cmd/` contains command implementations.
- `src/types.rs` contains Git object parsing, hashing, and pretty-printing logic.
