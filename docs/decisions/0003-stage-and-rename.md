---
status: accepted
date: 2026-12-25
---

# Build in a stage, verify, publish by one rename

## Context and Problem Statement

A tree takes many system calls to clone, and the run can be killed between any two of them. How does the destination
stay absent or complete, and how is a torn copy kept from the caller?

## Considered Options

* Clone straight into the destination, and remove it on failure
* Clone into a stage beside the destination, and rename it

## Decision Outcome

Chosen: a stage beside the destination, because a killed run cannot remove anything, and a rename within one filesystem
is one step.

* The rename is the kind that fails if the destination exists. A plain rename replaces an empty directory.
* The walk clones file by file, so that each source entry can be recorded before it is copied. After the walk all
  records are compared with the source. If none differs, every entry was the same from before its copying until after
  the last one's, so the copy is the source as it stood at one moment.
* The stage records its process, so that a later run can tell a killed run's stage from one in use.
* The request to keep a failed stage is written before anything is copied, because a killed run can write nothing.
* A mode without write access for the owner is set on the root after the rename: moving a directory needs write access
  to it.

### Consequences

* A failure after the rename cannot be reported as one: the caller would try again and meet its own complete copy. It is
  a warning.
* The stage's name is visible in the destination's parent while the run lasts. A `.gitignore` in it keeps Git silent.
* The parent has to be on the filesystem that clones, and writable.
* Set-ID bits need a rule of their own, because the copy belongs to whoever made it. They are kept only while they name
  the same user and group; otherwise a program could start to run as another user than its source did.