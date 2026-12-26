# Skrzynia

The `.skrz` archive format in Rust: zstd blocks and an index at the end of the file. Milestones are in `README.md`, the format in `SPEC.md`.

## Claude's role

The author writes the implementation, because this is a learning project. Claude reviews, answers design questions and helps with `SPEC.md` when asked. Do not write the format implementation; point out the problem and a direction.

## Language

Everything in the repository is in English: code, comments, docs, error messages, commits. Talk to the author in Polish.

## Layout

- `crates/skrzynia-core`: library (Writer, Reader, types, errors)
- `crates/skrzynia-cli`: the `skrz` binary, a thin layer over core
- `docs/adr`: design decisions, template in `0000-template.md`

A change to the byte layout must update `SPEC.md` in the same commit.

## Checks

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Lints live in the root `Cargo.toml`; every crate takes them with `[lints] workspace = true`. To make an exception, use `#[expect(lint, reason = "...")]`, because `#[allow]` is denied.
