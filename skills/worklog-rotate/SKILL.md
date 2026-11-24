---
name: worklog-rotate
description: Retired. The dev/ worklog convention no longer rotates entries into dev/worklog-archive.md — dev/worklog.md is a single running log now. Use when the user asks to rotate/archive a worklog, to explain the new convention and merge any existing archive back in.
user-invocable: true
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash(wc*)
---

# /worklog-rotate — retired

`dev/worklog.md` is no longer split into an active/archive pair.
Rotation added upkeep (confirming cutoffs, moving whole date blocks)
for a problem that reading the file with an offset/limit already
solves — there's no need to keep the file short when you can just
read the recent part of it. See `~/.claude/CLAUDE.md`'s `dev/`
directory section for the current convention.

If the user asks to rotate or archive a worklog, don't do it. Instead:

1. Tell them rotation isn't a thing anymore — `worklog.md` is a
   single running log now.
2. If this project has a `dev/worklog-archive.md`, update that
   project to the new convention: merge `worklog-archive.md`'s
   content to the **bottom** of `worklog.md` (it holds the oldest
   entries, so it belongs after everything already in `worklog.md`,
   preserving newest-on-top order throughout), delete
   `worklog-archive.md`, and drop any mention of rotation from
   `worklog.md`'s own header text if it has one.
3. If there's no archive file, there's nothing to migrate — just let
   them know the convention changed.
