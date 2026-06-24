---
title: main branch
summary: "The published baseline: the graph element model and the JSON document store side by side, last touched only for repository housekeeping."
tags: [giraffe, branch, main, graph, graph-database, document-store, csharp]
created: 2026-06-24
status: draft
dotnet: net5.0
build-status: libraries-build-tests-fail
supersedes: "[[Branch-main-deleted]]"
---

# The `main` branch

`main` is the published baseline and the branch GitHub shows by default. It carries the graph element model and the JSON document store side by side. Its last commits are housekeeping, not design work, so it captures the project at rest.

## What it explores

`main` holds the two halves of the document-store design without joining them:

- The element model in `src/Graph.Elements` — nodes, edges, classifiers, qualifiers, and identifiers. This is the in-memory graph carried over from the earlier project.
- The document persistence stack in `src/Documents`, `src/Documents.IO`, `src/Documents.Cache`, and `src/Documents.Collections.IO`. It gives you a document collection, a file-based reader and writer, and an in-memory cache with hooks for external caches such as Redis (source: `src/Documents.Cache.README.md`).

The two halves meet on other branches. `main` leaves the graph-to-storage binding open. At one point it even comments the graph code out — the commit `commented out graph code until tomorrow` sits in its history. For how the two storage strategies relate, see [[Storage-Design]].

## Notable code

- `src/Graph.Elements/Elements` — the node and edge types, split into `Nodes` and `Edges`.
- `src/Documents.IO/Files/AsyncSafeFileAccessor.cs`, with `AsyncFileReader`, `AsyncFileWriter`, and `AsyncFileDeleter` beside it — the file IO boundary for documents.
- `src/Documents.Cache/MemoryDocumentCache` — the in-memory cache. It implements `IDocumentCache` and raises `CacheAccessedEventArgs` and `CacheItemEvictedEventArgs`.
- `src/Collections.Concurrent` — a hand-rolled `ConcurrentHashSet` guarded by a `ReaderWriterLockSlim`. You wrote it because the NuGet options lacked the set operations the graph needed (source: `src/Concurrent.Collections.README.md`).

## State

103 commits. Active from September 2021, with a final touch in March 2023 that added a CodeQL workflow, Dependabot config, and a `testing git` commit — none of it design work. Several module README files sit empty, so the per-module docs were started and dropped.

All projects target .NET 5. With the .NET 5 reference packs restored under a current SDK, the libraries compile, but the two test projects — `Graphs.Elements.Tests` and `Graphs.Tests` — fail with 62 errors. The tests trail a refactor of the element model, with `Node<TId>` now needing a type argument the tests don't pass.

## Relationship to other branches

`main` is the trunk the explorations fork from. [[Branch-dev]] extends it with the `Graphs.IO` source/sink layer that binds the element model to the document store. [[Branch-events]] goes furthest, adding an observer system and a binary storage spike. [[Branch-main-deleted]] is an older mainline preserved under a different name.
