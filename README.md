# rit

`rit` is a small Git-like command-line tool written in Rust for the [CodeCrafters Build Your Own Git challenge](https://codecrafters.io/challenges/git). It currently supports initializing a repository and reading and writing loose Git objects. It is not a full Git replacement.

## Requirements

- Rust 1.80 or newer and Cargo

## Build and run

```sh
cargo build --release
```

The executable is `target/release/rit`. Commands operate on the `.git` directory **in the current working directory**, so try them in a separate directory rather than at the root of this repository:

```sh
mkdir -p /tmp/rit-demo
cd /tmp/rit-demo
/path/to/rit/target/release/rit init
printf 'hello\n' > hello.txt
/path/to/rit/target/release/rit hash-object -w hello.txt
```

`hash-object` prints the blob's SHA-1 hash. Use that hash to display its contents:

```sh
/path/to/rit/target/release/rit cat-file -p <blob-sha>
```

Replace `/path/to/rit` with the path to your checkout, and `<blob-sha>` with the printed hash. You can also run commands from the demo directory with `cargo run --manifest-path /path/to/rit/Cargo.toml -- <command>`.

## Commands

| Command | Description |
| --- | --- |
| `rit init` | Create `.git/objects`, `.git/refs`, and a `HEAD` pointing to `refs/heads/main`. Run in a directory without a `.git` directory. |
| `rit hash-object -w <file>` | Store the file as a compressed blob in `.git/objects` and print its SHA-1 hash. |
| `rit cat-file -p <blob-sha>` | Print the contents of a loose object by its full hash. Intended for blobs. |
| `rit ls-tree [--name-only] <tree-sha>` | List entries in a loose tree object; `--name-only` prints just names. This command accepts a full hash or an unambiguous abbreviated hash. |

`rit` does not yet implement commits or cloning. `init` is not idempotent, and `hash-object` always writes the object (there is no hash-only mode).

## Tests

```sh
cargo test
```

The included `your_program.sh` is a CodeCrafters helper, but it currently tries to launch a binary named `codecrafters-git` while Cargo builds `rit`. Use `cargo run` or `target/release/rit` as shown above unless the script is updated.
