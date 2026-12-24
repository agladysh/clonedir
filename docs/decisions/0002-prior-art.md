---
status: accepted
date: 2026-12-25
---

# Prior art, and why it does not meet the need

## Context and Problem Statement

Copying a tree by copy-on-write is an old idea with many tools. Does one of them meet the need of decision 0001?

The sources or manuals named here were read on 2026-12-25. None of the tools was run for this comparison.

## Considered Options

* `cp`
* `clonefile(2)` on the directory
* `git worktree`, Btrfs and APFS snapshots
* forkspace 0.2.0
* sprisa/clonetree 1.4.2
* cortesi/clonetree 0.0.2, and reflink-copy
* clonedir 0.1.0 by jdx, on crates.io
* A program of its own

## Decision Outcome

Chosen: a program of its own, over the same system calls, because none of the others discards a copy whose source
changed.

## Pros and Cons of the Options

### `cp`

On macOS, `cp -c` clones, and falls back to a byte copy without saying so. GNU `cp --reflink=always` fails instead.
Neither compares the source before and after, and both leave a partial destination when they fail or are killed. For a
tree at rest they are the simpler choice.

### `clonefile(2)` on the directory

One call clones a whole tree, but its manual strongly discourages that and points to `copyfile(3)`, which reports no
change of the source.

### `git worktree`, Btrfs and APFS snapshots

A worktree has the committed files only. A Btrfs snapshot is atomic, which is better than any walk over the tree, but
covers a subvolume and not a directory; where the tree is a subvolume, use one. APFS snapshots are of the whole volume
and read-only.

### forkspace 0.2.0

Makes workspaces and compares, merges and removes them, on Linux and macOS, with overlays where it can. On APFS it clones
by one `clonefile` call on the directory. If the source changed meanwhile it prints a warning and keeps the copy
(`src/backend/snapshot/clonefile.rs`). For workspaces that a person manages it does far more than clonedir.

### sprisa/clonetree 1.4.2

Creates, lists and deletes clones, with libraries for several languages. It never copies bytes, never replaces a
destination, and removes a partial clone on failure or cancellation, as clonedir does. Its documentation describes no
check that the source stayed the same.

### cortesi/clonetree 0.0.2, and reflink-copy

A Rust library over reflink-copy. When it walks the tree it calls `reflink_or_copy` for each file, which copies bytes
where it cannot clone. reflink-copy itself clones single files.

### clonedir 0.1.0 by jdx, on crates.io

A few lines over `clonedir_lib`. Version 0.1 of this project used that library too: it placed the entries of nested
directories in the destination's root.

### A program of its own

About a thousand lines to maintain, with a check of the source that costs one more `lstat` for each entry. The check has
the limits that `docs/specification.md`, section 4, states.
