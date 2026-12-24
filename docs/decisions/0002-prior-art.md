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
* `git worktree`
* Snapshots: Btrfs, ZFS, APFS
* Overlay filesystems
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

### `git worktree`

A worktree has the committed files only.

### Snapshots: Btrfs, ZFS, APFS

A Btrfs snapshot is atomic, which is better than any walk over the tree, but covers a subvolume and not a directory;
where the tree is a subvolume, use one. A ZFS snapshot is atomic too, and `zfs clone` makes a writable filesystem from
it, but for a whole dataset, with the rights to administer it, and the snapshot has to stay as long as that filesystem does.
APFS snapshots are of the whole volume and read-only.

### Overlay filesystems

An overlay shows the source below a writable layer, at no cost for the files. It is a mount and not a copy: the source
has to stay unchanged as long as the overlay is used, and Linux only has it.

### forkspace 0.2.0

Makes copies of a project, and compares, merges and removes them, on Linux and macOS, with overlays where it can. On
APFS it clones by one `clonefile` call on the directory. If the source changed meanwhile it prints a warning and keeps
the copy (`src/backend/snapshot/clonefile.rs`). For copies that a person manages it does far more than clonedir.

### sprisa/clonetree 1.4.2

Creates, lists and deletes copies, with libraries for several languages. It never copies bytes, never replaces a
destination, and removes a partial copy on failure or cancellation, as clonedir does. Its documentation describes no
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