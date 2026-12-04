# garimpo

Dig for what matters :)

## What?

`garimpo` is a distributed search engine in Java, using only the JDK, with no
Lucene. It speaks a subset of the Elasticsearch and OpenSearch REST APIs:
index and bulk APIs, mappings, analyzers, the query DSL (match, term, bool,
range, phrase), aggregations, and vector search. Indices are split into
shards and replicated across nodes.

## Why?

Elasticsearch is built on Lucene, and Lucene's scoring is the reference for
what "relevant" means in most search systems. `garimpo` rebuilds the whole
stack, from the inverted index to the cluster, and uses Lucene's own scores
as the grader.

## Hardcore feature

Exact ranking in a distributed index:

- Its own segment format: inverted index with skip lists, stored fields, doc
  values, and segment merging with a tiered merge policy
- BM25 that matches Lucene exactly, including Lucene's one-byte length norms
  and its document-order tie-breaking
- HNSW vector search with deterministic graph construction, and hybrid
  keyword and vector queries
- Shards, primary/replica replication, and its own consensus for cluster
  state, so nodes can fail without losing acknowledged documents

## Verifiable

- On public benchmark collections (MS MARCO passages and BEIR datasets),
  BM25 rankings and scores match Lucene's exactly for the same analyzer.
- Vector search reaches the same recall@10 as Lucene's HNSW on the same data,
  with fixed seeds.
- Elasticsearch's official clients and a subset of its REST API tests run
  against `garimpo` unchanged.
- Jepsen-style tests with crashes and partitions show that no acknowledged
  document is lost and that searches never return a deleted document after
  the delete is acknowledged and refreshed.

## Scope

About 8 weeks: analyzers and segment format; BM25 and the query DSL;
aggregations; merging; HNSW and hybrid search; shards, replication and
cluster state; Lucene grading and fault tests.
