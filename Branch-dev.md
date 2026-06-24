---
title: dev branch
summary: "Where the source/sink middle layer between the graph and the document store was first worked out, with a GraphEventConsumer driving writes from events."
tags: [giraffe, branch, dev, graph, persistence-boundary, event-sourcing, document-store, csharp]
created: 2026-06-24
status: draft
dotnet: net5.0
build-status: libraries-build-tests-fail
extends: "[[Branch-main]]"
---

# The `dev` branch

`dev` is where you worked out the middle layer between the graph and the document store. It answers one question — how does the in-memory graph become documents on disk? — with a source/sink boundary. It's the direct predecessor of [[Branch-events]].

## What it explores

`dev` introduces `src/Graphs.IO`, the persistence boundary that [[Branch-main]] left open. The commit history names the move: `worked out the concept of element source and middle layer between graph and documents`, then `added GraphEventConsumer` and `added event handlers to event consumer`.

Two ideas land here:

- The source/sink split — each kind of graph element gets a source that reads its state document and a sink that writes it. A `DocumentAdjacencyListSource` reads an `AdjacencyListState` from an `IDocumentCollection` and rebuilds the adjacency list. The matching sink persists it. The same pattern covers edges and incidence lists (source: `src/Graphs.IO`). This is the document store described in [[Storage-Design]].
- Event consumption — a `GraphEventConsumer` subscribes to the graph's change events and drives persistence from them. Writing to disk follows from mutating the graph, instead of being a separate call.

This branch restructures the graph as `src/Graph` and drops the `src/Graph.Elements` layout that [[Branch-main]] keeps. That's part of working out where the business logic ends and storage begins.

## Notable code

- `src/Graphs.IO/Nodes/Adjacency` and `src/Graphs.IO/Nodes/Incidence` — source and sink pairs for the two node representations.
- `src/Graphs.IO/Edges` — `EdgeState`, `DocumentEdgeSource`, and `DocumentEdgeSink`.
- The `GraphEventConsumer` and its handlers — the bridge that turns graph events into document writes.
- `KeyBuilder` — moved to its own unit on this branch. `TypedValue` became `SerializableValue`, per the commit `moved keybuilder to own unit and renamed typedvalue to serializablevalue`.

## State

115 commits. Stalled at the end of September 2021, with `added events folder` as its last commit — the event-source work that [[Branch-events]] later expanded started right here. The branch sits 16 commits ahead of [[Branch-main]] and 4 behind it.

All projects target .NET 5. This is the closest to green of any branch. With the .NET 5 reference packs restored under a current SDK, the libraries compile, and only `Graphs.Tests` fails — two errors, a missing `Documents` reference and a missing `Graphs.Data` namespace.

## Relationship to other branches

`dev` is the seed of [[Branch-events]]: the `Graphs.IO` source/sink layer and the event-consumer idea both start here and grow on that branch. It diverges from [[Branch-main]], which kept the `Graph.Elements` layout and never adopted the middle layer.
