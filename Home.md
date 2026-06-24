---
title: Giraffe
summary: "Giraffe is an experiment in a file-based graph database in C#; this wiki documents what each branch explores and where it stopped."
tags: [giraffe, graph, graph-database, file-based-storage, csharp, index]
created: 2026-06-24
status: draft
---

# Giraffe

Giraffe is an experiment in building a graph database that stores everything in plain files. No embedded engine, no server. It takes the element model from an earlier in-memory graph project and works out how to make nodes, edges, and their attributes durable on disk.

This repository holds several years of weekend work. Each branch chases a different answer to one question: how do you lay a graph out in files so reads, writes, and traversals stay cheap? Two storage strategies emerged — a JSON-document-per-element store and a binary store backed by memory-mapped files. Neither reached completion. This wiki records what each branch reaches for and where it stops.

## Where to start

Returning after a long gap? Read the branch pages below. Each one names the idea its branch explores, points to the code, and records the state you left it in.

Want the storage design instead of the branch history? [[Storage-Design]] explains the two strategies the branches split along — a JSON document store and a binary memory-mapped record store — and the trade-off between them.

## Branches

The mainline and four explorations, each on its own page:

- [[Branch-main]] — the published baseline: the element model plus the document store.
- [[Branch-events]] — the furthest-along line: an observer layer, the source/sink boundary, and the binary memory-mapped spike.
- [[Branch-dev]] — where the source/sink layer between the graph and the document store was first worked out.
- [[Branch-main-deleted]] — the original mainline, carrying a repository pattern with optimistic concurrency.
- [[Branch-write-ahead-log]] — a bookmark naming a durability mechanism that no code reached.

## About this wiki

These pages serve you, returning to abandoned work. They explain what each branch means, grounded in the source on that branch. Where a page infers state from commit messages instead of a fresh build, it says so.
