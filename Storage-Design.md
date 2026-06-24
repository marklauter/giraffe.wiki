---
title: Storage design
summary: "Giraffe's two file storage strategies — a JSON document store and a binary memory-mapped record store — and the trade-off between them."
tags: [giraffe, graph, concept, storage, document-store, binary-storage, memory-mapped-files, file-based-storage]
created: 2026-06-24
status: draft
---

# Storage design

Giraffe stores a graph in plain files. The open question across the project is how to lay the graph out on disk. Two strategies emerged, and the branches split along them. This page is the canonical description, so the branch pages link here instead of repeating it.

## The shared model

Both strategies persist the same thing: nodes, edges, and the attributes attached to them. A node owns a list of its edges. An edge connects a source node to a target node, and it may be directed. The strategies differ in the on-disk shape and in how you find a record.

## Document store

Each graph element serializes to its own JSON document. The pieces:

- A document is one element's state — an `EdgeState`, an `AdjacencyListState`, an `IncidenceListState`, a `QualifiedState`, or a `ClassifiedState`.
- A document collection (`IDocumentCollection`) holds documents and looks them up by key.
- An IO layer reads and writes each document as a file (`src/Documents.IO/Files`), with JSON encoders and decoders (`src/Documents.IO/Encoding`).
- A source/sink boundary binds the graph model to the collection. A source reads a state document and rebuilds the live element; a sink writes a live element back (`src/Graphs.IO`).

The strength is simplicity. Each element is a readable JSON file, and the collection and IO layers stay small. The cost is overhead: one file and a serialize round trip per element, and key lookup rather than direct addressing.

This line runs through [[Branch-main]], [[Branch-dev]], and [[Branch-main-deleted]]. [[Branch-main-deleted]] takes it furthest, adding a repository and ETag optimistic concurrency.

## Binary record store

Each node and edge is a fixed-layout binary record in a shared file. The pieces:

- A node record is `[FirstEdgeOffset, IsDeleted, Degree]`. An edge record is `[NextRecordOffset, IsDeleted, Source, Target]`.
- Edges form an interspersed linked list. A node holds the file offset of its first edge, and each edge holds the offset of the next edge for the same source.
- A record's address is its byte offset in the file, so you reach it with a seek instead of a key lookup.
- A memory-mapped file backs the store, so the operating system pages the file in and out of memory.

The strength is density and direct addressing: fixed records, no per-element files, and offset-based reads. The cost is rigidity: fixed-size records, manual offset bookkeeping, and the resize wall below.

This line lives on [[Branch-events]] under `src/MemoryMappedFileExperiments`.

## The trade-off and the open question

The document store works today against files and in-memory streams. The binary store is denser and faster in principle, but it's an unfinished spike. Its blocker is the memory-mapped file's fixed capacity. A memory-mapped file can't resize in place, so growing it means disposing every view, disposing the file, and reopening it larger. That fights an append-at-end design, which a plain `FileStream` satisfies for free.

The open question for the project: finish the binary engine — for example, with chunked growth that resizes in large steps instead of once per append — or fall back to a `FileStream`-backed store and keep the document model. [[Branch-events]] is where you'd pick this up.
