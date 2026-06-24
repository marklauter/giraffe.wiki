---
title: write-ahead-log branch
summary: "A bookmark on an early mainline commit that names an intended durability mechanism; no write-ahead-log code reached the branch."
tags: [giraffe, branch, write-ahead-log, durability, transactions, graph, csharp]
created: 2026-06-24
status: draft
dotnet: net5.0
build-status: libraries-build-tests-fail
marks: "[[Branch-main]]"
---

# The `write-ahead-log` branch

`write-ahead-log` is a bookmark that names a destination the code never reached. It points at an early commit on the mainline and carries no write-ahead-log implementation. The durability mechanism lives in the branch name as an intention, not in any source file.

## What it explores

The intended idea is durability through a write-ahead log: record each change to an append-only log before applying it to the data files. A crash mid-write then leaves a log the store can replay. A write-ahead log pairs naturally with the transaction thinking in the project README, which points to the memento pattern as "the key to transactions."

No code on the branch implements this. The branch sits zero commits ahead of [[Branch-main]] and four behind it, so its tip is an ancestor commit of `main` — a marker dropped on the trunk, not a line of divergent work. Its tip commit, `added refernces to readme and added some bob martin stuff to the diagram for later`, touches the README and the dependency diagram, not a log.

## State

99 commits, all shared with `main`'s history. Stalled in September 2021. The recent history reads `commented out graph code until tomorrow`, `document test build and pass`, and `working out the dependencies between graph business logic and file storage` — general mainline work, with nothing specific to a write-ahead log.

All projects target .NET 5. The build behaves exactly like [[Branch-main]], which is unsurprising for an ancestor commit of it: the libraries compile, and the same two test projects fail with the same 62 errors.

## Relationship to other branches

This branch records a planned feature, not an exploration of one. Treat it as a note pinned to the trunk: you want durability by write-ahead log, and no branch has built it yet. The closest related thinking is the transaction design in the project README and the binary storage engine on [[Branch-events]], which is the layer a write-ahead log would protect.
