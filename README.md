# clonedir

Clones a directory tree by copy-on-write. The copy appears complete or not at all, and no bytes are copied unless you
allow it.

```console
$ clonedir ~/src/app ~/src/app-experiment
$ echo $?
0
```

On APFS, and on Linux filesystems that support `FICLONE` (Btrfs, XFS with reflinks), each file of the copy shares its
data blocks with the original until either side writes to it. The clone takes the time of creating the files, and space
for their metadata only.

**Status: 0.3.0, before 1.0.** A minor version may break the interface; [CHANGELOG.md](CHANGELOG.md) says how. Tests run
on Linux in CI, on a filesystem that cannot clone, so they cover refusal and byte copying there. **The cloning path on
Linux has never been run on Btrfs or XFS.** The macOS code is compiled in CI but not run there: run `cargo test` on
APFS before you rely on this version.

## When to use something else

| You want | Use |
|---|---|
| A copy with shared blocks if possible, and nothing is writing to the source | `cp -cRp` on macOS, `cp -a --reflink=auto` on Linux. Both may copy bytes without telling you. |
| The same on Linux, but fail when a file cannot be cloned | `cp -a --reflink=always` |
| Named copies to list, compare, merge back and delete | [forkspace](https://github.com/berezovyy/forkspace) or [sprisa/clonetree](https://github.com/sprisa/clonetree) |
| Only committed files, on a branch of their own | `git worktree add` |

clonedir is for scripts and tools that clone a tree which may be in use, and have to know whether the copy is whole. It
notices a source that changed during the clone, discards that copy and exits with status 3.

## Install

With Rust 1.87 or newer. There is no release on crates.io; the crate of this name there is another project.

```sh
cargo install --locked --git https://github.com/agladysh/clonedir --tag v0.3.0
```

## Use

```text
clonedir [OPTIONS] SOURCE DESTINATION
clonedir --sweep [--json] PARENT
clonedir --measure [--json] PATH...
```

`DESTINATION` must not exist, its parent must, and it may not lie inside `SOURCE`.

| Option | Meaning |
|---|---|
| `--allow-copy` | Copy the bytes of files that cannot be cloned. The receipt counts them. |
| `--min-free SIZE` | Refuse to go below this much available space. Default `256M`; suffixes `K`, `M`, `G`. |
| `--keep-failed` | Keep the partial copy of a failed or killed run, to look into. |
| `-n`, `--dry-run` | Check the arguments and the space, and create nothing. |
| `--json` | Print the receipt, or the error, as one JSON object. Wrong arguments are reported as text. |
| `-v`, `--verbose` | Say what was done. |
| `-q`, `--quiet` | Print errors and warnings only. |

| Exit status | Meaning |
|---|---|
| 0 | The copy is published. Warnings on standard error concern what came after that. |
| 1 | Another error. |
| 2 | Wrong arguments. |
| 3 | The source changed during the clone. Stop its writers and run again. |
| 4 | The filesystem cannot clone, or the destination is on another one, and `--allow-copy` was not given. |
| 5 | Not enough space. |
| 6 | The destination exists. |
| 130 | Interrupted by `SIGINT` or `SIGTERM`. |

With any status but 0, this run has not created `DESTINATION`.

## What a copy is

- Symbolic links are copied as they are, so an absolute link into the source still points there.
- Hard links become separate files.
- Modes and modification times are kept, but not those of symbolic links. Ownership is not. A file keeps its set-user-ID bit only
  if the copy has the same owner, and its set-group-ID bit only if it has the same group.
- On macOS a cloned file also keeps its extended attributes, ACL and flags. Directories, byte copies and everything on
  Linux do not.
- FIFOs, sockets, devices, other filesystems mounted inside the source and Btrfs subvolumes are refused. A bind mount of
  the same filesystem is not noticed, and is cloned like any directory.

A source is taken as unchanged when the inode, size, mode, mtime and ctime of every entry are the same after the clone
as before it. A write through a shared memory map can escape that, and so can a rewrite to the same size within one
timestamp tick. An unchanged source is not proof that an application had finished a change of several files.

## Leftovers

clonedir builds the copy in a directory `.clonedir-stage.*` beside the destination, and removes it when it fails or is
interrupted. A run killed by `SIGKILL` cannot. The next clone into the same parent removes what it left, and so does
`clonedir --sweep PARENT`. Neither touches the stage of a running process, or a partial copy kept by `--keep-failed`:
remove that yourself. Processes are recognised by their id, so clones from several hosts or containers must not share a
parent directory.

## How much space

`du` counts shared blocks once for each file, so it overstates what deleting a copy frees. Deleting the source frees
nothing while the copy still uses its blocks. `clonedir --measure PATH` prints the size of the files, what `du` counts,
and on APFS the private bytes: those shared with no other file.

## Library

```rust,no_run
use clonedir::{Options, clone_tree};
use std::path::Path;

let receipt = clone_tree(Path::new("app"), Path::new("app-experiment"), &Options::default())?;
assert_eq!(receipt.copied_bytes, 0);
# Ok::<(), clonedir::Error>(())
```

```toml
[dependencies]
clonedir = { git = "https://github.com/agladysh/clonedir", tag = "v0.3.0" }
```

The crate has no dependencies. [docs/specification.md](docs/specification.md) states the behaviour in full, with the
JSON output, and [docs/decisions/](docs/decisions/) says why it is so.

## License

MIT; see [LICENSE](LICENSE).
