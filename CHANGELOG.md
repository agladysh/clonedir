# Changelog

Versions follow [Semantic Versioning](https://semver.org). Before 1.0 a minor version may break the interface.

## 0.3.0 - 2026-12-25

Breaking:

- `Receipt` has a new field, `warnings`.
- A copied file keeps its set-user-ID bit only if it has the source's owner, and its set-group-ID bit only if it has the
  source's group. Clones on macOS lost both bits before; byte copies and Linux kept both.
- `-h` and `-V` after `--` are paths, and with a wrong option they no longer hide the error.
- The texts printed by `--verbose` and `--dry-run` have changed.

Added:

- CI, with tests of cloning on APFS, Btrfs and XFS. The Linux cloning code had never been run before.

Fixed:

- An interruption after the last entry, or with an empty source, was ignored, and the copy was published with status 0.
- An error after publication reported a failure although the copy was complete. It is now a warning.
- A destination parent that is not writable was reported under the name of a stage that never existed.
- On macOS, files with the immutable or append-only flag kept a failed or stale stage from being removed.
- A run killed before it had written its stage's owner record left an empty stage that no sweep removed.
- With `--json`, errors of `--measure` and `--sweep` were printed as text only.
- `--measure` reported 0 private bytes for a tree without files on Linux, where they are not known.
- An argument that is not UTF-8 ended the program with a panic.

## 0.2.0 - 2026-10-30

- Rewritten without dependencies. Trees deeper than one level are cloned correctly, links are kept, and nothing is
  copied by bytes unless asked.
- The copy is published by one rename, and a source that changed is detected.
- `--force` was removed: an existing destination is never overwritten.
