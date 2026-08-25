---
navLabel: "Document Storage"
title: Document Storage — Op Log, Snapshots & the Source of Truth
teaser: An ever-growing stream of tiny edits is a terrible thing to store forever and a terrible thing to reload from — how do you persist a document so both loading and history stay fast?
category: scaling
order: 1
techChoices: ["Append-Only Op Log", "Periodic Snapshotting", "Document Sharding", "Object Storage (Blob)", "Compaction", "Revision Numbering"]
---

## Overview

Editing Model and Real-Time Sync together produce a fact: a durable,
ordered log of every operation ever accepted for a document. This
subsystem answers the question neither of them needs to: **where does
that log actually live, and how does opening a document that's been
edited fifty thousand times not mean replaying fifty thousand operations
before the user sees a single character?** The answer is the same shape as
most systems that have both a write-heavy event stream and a read-heavy
"give me the current state" need: keep the log for correctness and
history, but periodically compact it into a **snapshot** so a normal
document open is one read, not a replay.

## From Op Log to Loadable Document

Assume every accepted operation is already durably appended to the
`doc_ops` table introduced in Editing Model. The question this subsystem
exists to answer is: **how does opening a document turn into fast, current
content, and how does the system avoid the op log growing without bound
for a document that's been actively edited for years?**

- **Replay the entire log on every open** — reconstruct the document by
  applying every operation from revision 0 forward. Correct by
  construction (it's literally the source of truth), but a document with
  years of history means replaying tens of thousands of operations before
  a single character renders — unacceptable load latency.
- **Store only the latest full content** — keep one row with the current
  text, overwritten on every edit. Loading is instant, but there's no
  history at all, no way to answer "what did this look like an hour ago,"
  and no way to catch up a client that's behind by replaying just the
  ops it missed.
- **Snapshot plus tail** — periodically persist a full-content snapshot at
  a known revision, and keep only the operations *since* that snapshot in
  the active log. Loading means "snapshot, then replay a small tail," and
  history is still fully reconstructable by replaying from any earlier
  snapshot.

```
doc_ops (revisions 0..N) ──▶ Snapshot at revision K ──▶ Load = snapshot(K) + replay(K+1..N)
```

Everything below is about how snapshotting is actually scheduled and
stored, and what changes once a single organization has millions of
documents rather than one.

## API Design

```
GET /docs/{doc_id}
  -> 200 { content, revision, lastSnapshotRevision }
     -- server internally does: load nearest snapshot, replay tail, return result

GET /docs/{doc_id}/history?atRevision=rev
  -> 200 { content, revision: rev }
     -- reconstructs the document as of an arbitrary past revision, for version history

POST /docs/{doc_id}/snapshot   (internal, called by the compaction job)
  Body: { revision }
  -> 201 Created
```

The public-facing `GET /docs/{doc_id}` call is intentionally simple — a
caller never needs to know whether the result came from a snapshot plus a
short replay or a longer one; that decision is entirely internal to how
recently this document was last compacted.

## Database Schema

```sql
-- one row per document, pointing at its most recent full-content snapshot
CREATE TABLE doc_snapshots (
  doc_id            BIGINT NOT NULL,
  revision          BIGINT NOT NULL,      -- the revision this snapshot represents
  content_blob_key  TEXT NOT NULL,        -- pointer into object storage, not inline in SQL
  created_at        TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (doc_id, revision)
);

-- doc_ops (from Editing Model) becomes the "tail" once a recent snapshot exists:
-- only rows with revision > latest snapshot's revision are needed for a normal load.
```

Snapshot content lives in **object storage** (a blob store), not inline in
a SQL row — document content can be arbitrarily large, and object storage
is the right tool for large, immutable, infrequently-written blobs, the
same way it's the right tool for the block data in a file-sync system.

## Basic Approach — Full Replay on Every Load

### How it works

Keep only `doc_ops`. Loading a document means fetching every row for that
`doc_id` in revision order and applying each one to an empty document.

```
Load request ──▶ SELECT * FROM doc_ops WHERE doc_id = ? ORDER BY revision ──▶ replay all ──▶ return content
```

### Tradeoffs

- **Pro**: Zero extra storage or scheduled jobs — the log is the only
  thing that exists, and it's unquestionably correct.
- **Con**: Load latency grows linearly with a document's entire edit
  history. A document edited daily for three years can have hundreds of
  thousands of operations to replay before it opens.

## Scaled Approach — Periodic Snapshotting with a Compaction Job

### How it works

A background job runs per document (triggered by op-count threshold, e.g.
every 500 operations, or a time interval, whichever comes first): it loads
the current snapshot, replays the tail of ops since it, and writes the
result as a new snapshot at the latest revision. Once the new snapshot is
durably written, the tail before it becomes historically inert — it's
still kept (for version history), but no longer needed for a normal load.

```
Every N ops since last snapshot ──▶ Compaction job: load snapshot + replay tail ──▶ write new snapshot ──▶ old tail no longer needed for load path
```

### Tradeoffs

- **Pro**: Load latency becomes bounded by "distance since the last
  snapshot," not "distance since document creation" — a document edited
  for years loads just as fast as one created yesterday, as long as
  compaction keeps running.
- **Pro**: The op log doesn't need to be deleted for this to work — it's
  purely an optimization layered on top, which means version history
  (reconstructing any past revision) keeps working unchanged.
- **Con**: Compaction is now a scheduled job that can fall behind under
  load — if compaction stalls for a very active document, load latency
  degrades gracefully back toward the basic approach rather than failing
  outright, which is the right failure mode but still worth naming.
- **Con**: Snapshotting introduces eventual duplication — a snapshot and
  the tail ops it was built from both exist simultaneously for a while,
  which is a deliberate storage-for-latency tradeoff.

## Advanced Approach — Sharding by Document at Massive Scale

### How it works

At the scale of hundreds of millions of documents, no single database
instance holds all of `doc_ops` or `doc_snapshots`. Shard by `doc_id`
(hashed, not sequential, to avoid hot spots from bulk-created documents
landing on the same shard) so that everything about one document —
its op log, its snapshots, its compaction schedule — lives on one shard
and never needs a cross-shard query. This mirrors the same principle a
file-sync metadata service uses when sharding by namespace: pick a
shard key that matches the access pattern that actually matters, which
here is "everything about one document at a time," never "everything
across all documents."

```
doc_id ──▶ hash(doc_id) ──▶ shard N ──▶ that shard owns this doc's ops, snapshots, and compaction schedule
```

### Tradeoffs

- **Pro**: Every real operation — load a document, append an op, compact
  a snapshot — is a single-shard operation. No document's data is ever
  split across shards, so there's no scatter-gather query on the hot
  path.
- **Pro**: Compaction jobs scale horizontally by shard — each shard runs
  its own compaction independently, with no coordination needed between
  shards.
- **Con**: An unusually large single document (rare, but real — a
  years-old, heavily-edited shared doc) still lives entirely on one
  shard and can become a hot shard on its own; sharding by document
  doesn't fix a single document's own scale limits, only the aggregate
  system's.

## Tech Choices

- **Append-Only Op Log** — the actual source of truth; every other
  representation (snapshot, current content) is a derived optimization
  built from it, never the other way around.
- **Periodic Snapshotting** — the mechanism that decouples load latency
  from total edit history length.
- **Object Storage (Blob)** — snapshot content is large and
  infrequently-written relative to how often it's read, which is exactly
  the access pattern object storage is built for.
- **Document Sharding** — keeps every real operation single-shard at
  scale, the same principle a file-sync metadata service uses when
  sharding by namespace rather than by individual record.
- **Compaction** — the background process that keeps the "distance since
  last snapshot" bounded, so load latency stays flat as a document's
  total history grows.
- **Revision Numbering** — the same monotonic counter from Editing Model
  is what lets a snapshot say precisely "I represent everything up to and
  including revision K," with no ambiguity about what's included.

## How to Vocalize This in an Interview

Open with the distinction that matters: "the op log is the source of
truth, but it's the wrong thing to read from on every document open — a
snapshot is a derived, disposable optimization built from it, not a
second source of truth." Then walk the escalation: naive replay is
correct but gets slower forever as a document accumulates history;
periodic snapshotting bounds load latency to "since the last snapshot";
sharding by document is what lets that same design hold at hundreds of
millions of documents without any cross-shard coordination. Naming that
a snapshot and the op log can briefly duplicate the same content on
purpose — and that this is a deliberate storage-for-latency tradeoff, not
an oversight — is what shows you've actually reasoned about the
consequences of the design, not just described a caching layer.
