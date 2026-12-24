# Behaviour of clonedir

The library function is `clone_tree`; the program calls it. Terms are defined in `lexicon.yaml`.

## 1. Before anything is created

A clone is refused, in this order, when:

1. the source does not exist or is not a directory (`InvalidSource`);
2. the destination does not name an entry, or its parent is not an existing directory (`InvalidDestination`);
3. the destination exists, a dangling link included (`DestinationExists`);
4. the destination lies in the source, by path or by the identity of any ancestor (`Nested`);
5. source and destination parent are on different filesystems and byte copying is not allowed (`CrossFilesystem`);
6. less space is available than the space floor (`InsufficientSpace`).

A dry run ends here. A clone then sweeps the destination's parent (section 6) and creates its stage.

## 2. Entries

The walk visits each directory's entries in the order of their names, and never follows a link.

| Entry | In the copy |
|---|---|
| Directory | A new directory. Times and mode are set after its entries are made. |
| Regular file | A cloned file, or a byte copy where cloning is impossible and allowed. A new inode in every case. |
| Symbolic link | A new link with the same target text. Its own times and mode are not kept. |
| FIFO, socket, device | Refused (`SpecialFile`). |
| Entry with another device number than the source's root | Refused (`MountPointInside`). Bind mounts of the same filesystem are not noticed. |

- **Mode.** Directories and regular files get the source's mode. A regular file loses the set-user-ID bit if the copy's
  owner is not the source's, and the set-group-ID bit if its group is not.
- **Times.** The modification time is kept. The access time is kept for directories and byte copies.
- **macOS.** `clonefile(2)` makes a cloned file, which also keeps extended attributes, ACL and file flags. Links,
  directories and byte copies do not keep them.
- **Linux.** The `FICLONE` request makes a cloned file. Extended attributes and ACLs are not kept.

A file that cannot be cloned ends the run with `NotClonable`, unless byte copying is allowed.

## 3. Space

The space floor is checked before the start, at every 256th entry, and before each byte copy, with that file's size
added. It is a check and not a reservation: another writer can take the space in between, and the clone then fails and
removes its stage.

## 4. The source must not change

The inode, size, mode, mtime and ctime of each entry are recorded before it is copied. After the walk each is read
again. Any difference, or a vanished entry, ends the run with `SourceChanged`. Not noticed are writes through a shared
memory map that leave these values alone, and a rewrite to the same size within one tick of the filesystem's clock.

## 5. Publication

The stage's tree is renamed to the destination by one call that fails if the destination exists (`renamex_np` with
`RENAME_EXCL`; `renameat2` with `RENAME_NOREPLACE`). Of several clones racing to one destination, one succeeds and the
others end with `DestinationExists`.

The cancellation flag is read before each entry, before each comparison of section 4, and last just before the rename.
If it is set, the run ends with `Interrupted`. The program sets it on `SIGINT` and `SIGTERM`.

After the rename the run succeeds. If the root's own mode cannot be set, the empty stage cannot be removed, or the
available space cannot be read again, the receipt carries a warning, and the program prints it on standard error with status 0.

## 6. Stages

A stage is a directory `.clonedir-stage.PID.UNIQUE` in the destination's parent, with mode 0700:

| Name | Content |
|---|---|
| `owner` | `clonedir-stage v1`, then `pid=`, `started=` and `destination=` lines |
| `.gitignore` | `*`, so that Git does not list the stage |
| `kept` | Present, and empty, if the run was asked to keep a failed stage |
| `tree/` | The partial copy, until it is published |

When a run fails or is cancelled it removes its stage, or keeps it if asked. If the removal fails, the error says so and
names the stage as it does a kept one; a later sweep removes it. Removal gives the owner access to directories, and on
macOS clears the owner's immutable and append-only flags.

A sweep removes a stage only if all of this holds: the current user owns it, `owner` has the first line above, the
process it names does not exist, and it is not a kept stage that still has `tree/`. If `owner` is missing or empty and
there is no `tree/`, the process is taken from the stage's name: that run was killed before it wrote the record. A stage
that cannot be removed is left for the next sweep. Process ids mean something on one host and in one pid namespace only.

## 7. The program

The arguments and exit statuses are in `README.md`. Options may stand anywhere before `--`.

With `--json`, results and errors are printed on standard output as JSON, one object to a line. Only wrong arguments,
exit status 2, are reported as text alone. After a clone, with line breaks added here:

```json
{"ok":true,"source":"/abs/src","destination":"/abs/dst","filesystem":"apfs","directories":6,
 "regular_files":40,"symlinks":1,"cloned_files":40,"copied_files":0,"logical_bytes":310,
 "copied_bytes":0,"hardlinked_files":0,"swept_stages":[],"warnings":[],
 "available_before":1000000000,"available_after":1000000000}
```

- `filesystem` is empty on Linux.
- `directories` counts the source's root.
- `hardlinked_files` counts source inodes with more than one link, once each.

After a failure:

```json
{"ok":false,"error":{"kind":"SourceChanged","path":"/abs/src/f","message":"…","kept_stage":null}}
```

`kind` is a name from section 1 to 5, `PermissionDenied`, or `Io` for any other system error. `path` and `kept_stage`
may be `null`. A dry run prints `ok`, `dry_run`, `source`, `destination`, `cross_filesystem`, `filesystem` and
`available_bytes`; a sweep prints `ok` and `removed`; `--measure` prints one object for each path, with `path`, `files`,
`logical_bytes`, `allocated_bytes` and `private_bytes`, which is `null` on Linux and wherever else a file's private
bytes are not reported.

A path that is not UTF-8 is accepted. In JSON its invalid bytes appear as U+FFFD.
