---
title: main-deleted branch
summary: "The original mainline, preserved after a history reset, carrying the fullest document store: a repository pattern with ETag optimistic concurrency."
tags: [giraffe, branch, main-deleted, graph, repository-pattern, optimistic-concurrency, document-store, csharp]
created: 2026-06-24
status: draft
dotnet: net5.0
build-status: fails
---

# The `main-deleted` branch

`main-deleted` is the original mainline, preserved under a new name after a history reset. It carries the fullest version of the document store — a repository pattern with optimistic concurrency. Its name records that it once was `main`, before the trunk was replaced.

## What it explores

This branch pushes the document store furthest toward a complete persistence API:

- A repository — `src/Documents.Repository` is a standalone project. It separates the store's public surface from the collection internals. Later branches fold this project back in; here it stands on its own.
- Document collections as first-class projects — `src/Documents.Collections` holds `DocumentCollection`, `IDocumentCollection`, and a `HeapDocumentCollection`, with matching `Documents.Collections.Tests`. Later branches inline these under `src/Documents/Collections` (source: `src/Documents.Collections/DocumentCollection{TMember}.cs`).
- Optimistic concurrency — `ETagMismatchException` guards writes with an entity tag. A write that races another fails instead of overwriting it (source: `src/Documents/Collections/ETagMismatchException.cs`).

The shape here is closer to a document database's external API — repository, collections, ETag concurrency — than the storage-engine focus the later branches take. See [[Storage-Design]] for where this fits.

## Notable code

- `src/Documents.Repository` — the repository project that exists only on this branch as a separate unit.
- `src/Documents.Collections/HeapDocumentCollection.cs` — a heap-backed collection.
- `src/Documents/Collections/ETagMismatchException.cs` — the optimistic-concurrency guard.

## State

100 commits. Its tip, `commented out graph code until tomorrow (#3)` from September 2021, is a pull-request merge — the `(#3)` and the earlier `dev to main (#1)` show this branch took merged work. The history note `most tests won't compile` from the same period marks the build as broken when you set it aside.

All projects target .NET 5. The build fails with 68 errors, and a library breaks, not only the tests. The parallel collection projects are the cause: `Documents` and `Documents.Collections` define the same types, so `Documents.csproj` fails with duplicate-definition errors (`CS0101`, `CS0111`). The test projects fail on top of that, matching the `most tests won't compile` note. This is the only branch where the consolidation that later branches did — folding the collections back under `src/Documents` — is the difference between a library that compiles and one that doesn't.

## Relationship to other branches

The name marks this as the trunk that [[Branch-main]] replaced. The repository and separate collection projects here were later consolidated — [[Branch-main]], [[Branch-dev]], and [[Branch-events]] all inline the collections under `src/Documents`. The ETag concurrency idea didn't carry forward in an obvious form, so this is the branch to read if you want that optimistic-concurrency design again.
