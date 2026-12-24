# AGENTS.md

A Rust library and command line in one package, without dependencies.

| Path | Holds |
|---|---|
| `src/lib.rs` | The clone, stages and their sweep, measurement |
| `src/sys.rs` | Every platform call; no policy |
| `src/main.rs` | The command line and its JSON |
| `tests/tree.rs`, `tests/cli.rs` | The library's and the program's contract |
| `docs/specification.md` | The behaviour that the code and the tests follow |

## Check

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

CI (`.github/workflows/ci.yml`) runs these on Linux and lints the macOS code there. Its `cloning` jobs run the tests on
APFS, Btrfs and XFS, on GitHub only, because they need a macOS machine and the right to mount.

- Where the filesystem under `TMPDIR` cannot clone, the tests use byte copies. `CLONEDIR_TEST_MUST_CLONE=1` makes
  that a failure.
- Run the tests as an ordinary user. Root ignores the permissions that some of them are about, and those are skipped.
- `CLONEDIR_TEST_STALL_AFTER=N` makes the program wait after N entries. Only tests use it.

## Conventions

- No dependencies. A platform call is declared in `src/sys.rs`, with the header its constants come from.
- After the rename that publishes the copy, nothing may return an error.
- Remove only what lies in a stage of this program.
- A change of behaviour changes `docs/specification.md`, `lexicon.yaml` if a term is new, and `CHANGELOG.md` with it.

## Release

Set the version in `Cargo.toml`, `Cargo.lock`, `README.md` and `CHANGELOG.md`, land it with CI passing, and tag that
commit with an annotated tag `vX.Y.Z`.
