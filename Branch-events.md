---
title: events branch
summary: "The furthest-along line: an observer layer over every mutation, the source/sink persistence boundary, and a binary memory-mapped storage engine that hit the fixed-capacity wall."
tags: [giraffe, branch, events, graph, event-sourcing, memory-mapped-files, binary-storage, csharp]
created: 2026-06-24
status: draft
dotnet: [net6.0, net5.0]
build-status: fails
extends: "[[Branch-dev]]"
---

# The `events` branch

`events` is the furthest-along line of work and the last one touched. It builds on [[Branch-dev]]: it keeps the `Graphs.IO` source/sink boundary and adds two big ideas. An observer layer emits events on every mutation, and a binary storage engine runs on memory-mapped files. The branch name comes from the first idea.

## What it explores

Three ideas stack here.

### An observer layer over every mutation

Every place the graph or the store changes state raises a typed event through an event-source interface. The pattern repeats at each level:

- Graph elements — `IQualifiableEventSource`, `IClassifiableEventSource`, and `IConnectionEventSource` raise `QualifiedEventArgs`, `ClassifiedEventArgs`, `ConnectedEventArgs`, and their inverses (source: `src/Graph/Elements/Attributes/Events`, `src/Graph/Nodes/Connections/Events`).
- Graphs — `IGraphEventSource` and `INodeEventSource` raise `NodeAddedEventArgs`, `NodeRemovedEventArgs`, and `ElementChangedEventArgs` (source: `src/Graph/Graphs/Events`).
- Documents and cache — `IDocumentCollectionEventSource` raises `DocumentAddedEventArgs`, `DocumentRemovedEventArgs`, and `DocumentUpdatedEventArgs`. `IDocumentCacheEventSource` raises cache access and eviction events (source: `src/Documents/Collections/EventArgs`, `src/Documents.Cache/EventArgs`).

The events feed change tracking. [[Branch-dev]] introduced a `GraphEventConsumer`, and this branch carries that idea forward.

### The source/sink persistence boundary

`src/Graphs.IO` splits reading from writing for each kind of element. A `DocumentAdjacencyListSource` reads an `AdjacencyListState` document from an `IDocumentCollection` and rebuilds the adjacency list. A matching sink writes it back (source: `src/Graphs.IO/Nodes/Adjacency`). The same split covers edges, incidence lists, qualified attributes, and classifications. Each element's persisted shape is a small serializable state class — `EdgeState`, `AdjacencyListState`, `IncidenceListState`, `QualifiedState`, `ClassifiedState` — annotated for JSON (source: `src/Graphs.IO/Edges/EdgeState{TId}.cs`). This is the document-store side of [[Storage-Design]].

### A binary memory-mapped storage engine

`src/MemoryMappedFileExperiments` drops JSON for fixed-layout binary records — the binary-store side of [[Storage-Design]]. The central insight, recorded in a comment in `Program.cs`, is that every structure becomes a linked list in a file:

- A node record is `[FirstEdgeOffset, IsDeleted, Degree]`. An edge record is `[NextRecordOffset, IsDeleted, Source, Target]` (source: `src/MemoryMappedFileExperiments/NodeRecord.cs`, `EdgeRecord.cs`).
- Edges form an interspersed linked list. A node points to the offset of its first edge, and each edge points to the next edge for the same source. `Connect` writes the edge in both directions and walks the list to append. Delete sets a tombstone flag (source: `src/MemoryMappedFileExperiments/EdgeStream.cs`).
- `NodeStream` and `EdgeStream` work over any `System.IO.Stream`. That's what lets the design run against a `MemoryStream` in tests before it touches the disk.

## Where it stalled

The stream-based engine works against a `MemoryStream`. `StreamAndStructExperiment` builds nodes, connects them, and reads the edges back. A `//todo` marks breadth-first traversal as the next step (source: `src/MemoryMappedFileExperiments/Program.cs`).

The memory-mapped variant is where the branch stops. `MMFExperiment` maps `nodes.dat` and `edges.dat` at a fixed five-megabyte capacity, and `Main` never calls it — it runs an in-memory binary-tree spike instead. The wall is the fixed capacity, described under [[Storage-Design]]: to grow a memory-mapped file you dispose every view and accessor, dispose the file, and reopen it larger, because the API has no resize. A bookmarked runtime issue (`dotnet/runtime#24805`) sits in the comments as evidence the limit is real, not a misuse.

## State

146 commits — the most of any branch. The last design commits in March 2023 read `document tests pass`, then `no idea`, `experiments`, and finally `added zip of old code`. The document layer's tests passed at last record, and the memory-mapped engine is an unfinished spike.

The .NET conversion is unfinished. The commit `converted projects to .net 6.0` moved 16 projects to .NET 6 but left three on .NET 5 — `Graphs.Traversals`, `Collections.Concurrent`, and `Collections.Concurrent.Tests`. That mismatch fails the build at restore: the .NET 5 `Graphs.Traversals` can't reference the now-.NET 6 `Graphs` project (`NU1201`). Finishing the bump to .NET 6 clears restore and then exposes 18 source errors in `Graphs.Traversals` and `Graph.Tests`, where a half-done refactor left references to types — `Node<>`, `IElementSource<>`, `IIdGenerator<>` — that no longer exist. The build fails either way.

## Relationship to other branches

`events` extends [[Branch-dev]], which first worked out the source/sink layer. It's the only branch with the binary storage engine. To restart the project, begin here: the document store works, and the open question in [[Storage-Design]] is whether to finish the binary engine or fall back to a `FileStream`-backed store.
