---
navLabel: "Editing Model"
title: Editing Model — Operational Transformation vs. CRDTs
teaser: How do you let two people type into the same paragraph at the same moment and have both edits survive, with every client converging on identical text?
category: data-flow
order: 1
techChoices: ["Operational Transformation (OT)", "CRDT (RGA)", "Central Sequencer", "Transform Function", "Intention Preservation", "Tombstones"]
---

## Overview

The one idea underneath everything else in this design: **an edit is not a
new copy of the document — it's an operation.** A keystroke is represented
as a small, structured change like `insert("H", at: 12)` or
`delete(at: 40, count: 3)`, not as "here is the whole new paragraph." Once
edits are operations instead of blobs, two people editing the same
document at the same instant becomes a well-defined problem: take both
operations, transform one against the other so it still makes sense given
what the other one already did, and apply both. This single choice is what
makes real-time multi-cursor editing possible at all — without it, the
only options are locking a paragraph while someone edits it (which is not
what Google Docs feels like to use) or last-write-wins (which silently
destroys someone's sentence).

## Representing an Edit as an Operation

Assume a client already has a document open and a user is typing into it
(the sync subsystem's job — see Real-Time Sync). The question this
subsystem exists to answer is: **when two clients each produce an
operation against the same base document state at nearly the same time,
how does the system apply both without either one corrupting or
overwriting the other, and guarantee every client ends up with byte-for-
byte identical text?**

- **Whole-document snapshots** — every edit sends the entire new document
  content. Trivial to implement, but two concurrent edits are two entire
  documents with no way to tell which characters either user actually
  meant to change — the second one to arrive just overwrites the first.
- **Position-based operations, applied naively** — represent an edit as
  `insert(char, at: index)` / `delete(at: index, count)` and apply it
  directly at that index. Much smaller than a snapshot, but has one sharp
  edge covered below: if two operations are generated concurrently against
  the same base state, the second one's index is stale by the time it
  arrives, because the first one already shifted every character after it.
- **Operations plus a transform function** — before applying an operation
  that arrived out of sync with another one, run it through a **transform
  function** that adjusts its index/length to account for what the other
  operation already did, so both operations end up meaning the same thing
  they meant when the user typed them.

```
Keystroke ──▶ Operation {type, position, content} ──▶ Transform against concurrent ops ──▶ Apply to local buffer
```

Everything below is about how that transform step is actually implemented
at scale, and why the two dominant answers — OT and CRDTs — make different
tradeoffs.

## API Design

Editing itself (turning a keystroke into an operation object) is entirely
client-local. Everything past that point is a small, stateful surface
against the document's sequencer:

```
POST /docs/{doc_id}/ops
  Body: { baseRevision: rev, ops: [Operation, ...], clientId }
  -> 200 { appliedRevision: rev, transformedOps: [Operation, ...] }
     409 { reason: "revision_too_old", catchUpFrom: rev }

GET /docs/{doc_id}/ops?since=rev
  -> 200 { ops: [Operation, ...], latestRevision: rev }
```

`baseRevision` is the key field — it's the revision number the client's
operation was generated *against*, not the current server revision. That
gap is exactly what tells the server "these two edits were concurrent" and
need transforming, versus "this edit already knows about everything before
it" and can just be applied. `GET /docs/{doc_id}/ops?since=rev` is how a
client that's fallen behind (or just reconnected) catches up on everything
it missed, in order, with revision numbers intact — the same primitive the
real-time push path uses internally, covered in Real-Time Sync.

## Database Schema

```sql
-- append-only log of every accepted operation, ever, per document
CREATE TABLE doc_ops (
  doc_id       BIGINT NOT NULL,
  revision     BIGINT NOT NULL,          -- monotonically increasing per doc_id
  client_id    UUID NOT NULL,
  op_type      TEXT NOT NULL,            -- 'insert' | 'delete' | 'format'
  op_payload   JSONB NOT NULL,           -- position, content/length, attributes
  applied_at   TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (doc_id, revision)
);
```

`revision` is what makes the whole transform pipeline possible: it gives
every operation an unambiguous, totally ordered position in that
document's history, so "was this operation concurrent with that one" is
just "do they share the same `baseRevision`" — a comparison, not a guess.

## Basic Approach — Last-Write-Wins on a Shared Blob

### How it works

Store the document as a single text blob. Any client can `PUT` the whole
new content; the last write to land in the database wins and every other
client's version is discarded.

```
Client A edit ──▶ PUT whole doc ──▶ overwrite
Client B edit ──▶ PUT whole doc ──▶ overwrite (destroys A's edit if concurrent)
```

### Tradeoffs

- **Pro**: Trivial to implement — one column, one write.
- **Con**: Two concurrent edits mean one of them is silently deleted. For a
  product whose entire pitch is real-time collaboration, this is close to
  the worst possible failure mode.
- **Con**: No sense of "operations" at all, so there's no way to build
  cursors, comments, or version history off of it later — everything
  downstream needs edits to be structured events, not blob replacements.

## Scaled Approach — Operational Transformation with a Central Sequencer

### How it works

Every document has exactly one **sequencer** — a single logical process
(sharded per-document, not globally) that holds the authoritative
revision number and applies operations one at a time. A client generates
an operation locally against `baseRevision = N`, sends it to the
sequencer. If the server's current revision is still `N`, the op is
applied directly and the revision advances to `N+1`. If another client's
operation already advanced the server to `N+1` before this one arrived,
the server runs a **transform function** — `transform(opA, opB)` — that
adjusts the incoming operation's position to account for `opB` having
already been applied, then applies the transformed result and advances to
`N+2`.

```
Client A: insert("!", at: 5) based on rev 10
Client B: insert("?", at: 5) based on rev 10  (concurrent, same base)

Server has already applied A at rev 10 -> rev 11.
B arrives based on rev 10 -> transform(B, against A) -> insert("?", at: 6)
Server applies transformed B -> rev 12.
Both clients now agree the text is "...5:!  6:?..." in the same order.
```

The transform function itself is where the real complexity of OT lives:
it has to satisfy **TP1** (transforming `A` against `B` then applying, and
transforming `B` against `A` then applying, must produce the same
document) for any pair of concurrent operation types — insert/insert,
insert/delete, delete/delete — which is a genuinely hard correctness
property to get right by hand.

```
Client edit ──▶ Sequencer (per-document, ordered) ──▶ transform if stale ──▶ append to op log ──▶ broadcast (Real-Time Sync)
```

### Tradeoffs

- **Pro**: No edit is ever lost — every concurrent operation is
  reconciled, not overwritten, and the sequencer gives every client a
  single, unambiguous total order to converge on.
- **Pro**: Because the sequencer applies operations one at a time, each
  client only ever needs to transform against operations it hasn't seen
  yet, not against every other client directly — the sequencer is the one
  source of truth every transform is relative to.
- **Con**: The sequencer is a single logical bottleneck per document. It's
  fine because most individual documents have low concurrent edit rates,
  but it does mean one wildly popular shared document can't scale its
  write throughput past what one sequencer instance can process.
- **Con**: Getting the transform function correct for every operation-type
  pair is notoriously easy to get subtly wrong — a known source of
  real-world collaborative editing bugs.

## Advanced Approach — CRDTs for Peer-to-Peer Convergence

### How it works

A **Conflict-Free Replicated Data Type** (for text, typically an RGA —
Replicated Growable Array — or a Peritext-style tree) takes a different
approach entirely: instead of a central authority transforming operations
against each other, every character (or block) is given a globally unique,
totally-ordered identifier at creation time — typically
`(clientId, logicalClock)`. An insert names *which existing character it
goes after* by that character's unique ID, not by a numeric index. Because
every replica applies inserts and deletes by ID rather than by position,
and IDs have a deterministic total order, **any two replicas that have
seen the same set of operations converge to the same document, regardless
of the order those operations arrived in** — no transform function
required, no central sequencer required.

```
Client A: insert("!", after: charId_17)
Client B: insert("?", after: charId_17)   (concurrent, same anchor)

Both replicas independently order concurrent inserts at the same anchor
by a deterministic tiebreaker (e.g., clientId) -> both converge to the
same final order without ever talking to each other about it.
```

Deletes are handled with **tombstones** — a deleted character isn't
physically removed, it's marked dead, because a concurrent insert
elsewhere might still need to reference its ID as an anchor point.

### Tradeoffs

- **Pro**: No central sequencer needed for correctness — replicas can
  apply operations in any order (or even peer-to-peer, offline, with no
  server in the loop at all) and still converge.
- **Pro**: This is what makes true offline-first, server-optional
  collaboration possible — a genuinely different capability than OT
  offers, not just a different implementation of the same one.
- **Con**: Every character carries permanent per-character metadata (a
  unique ID, plus a tombstone if deleted) that never goes away, which is
  real memory and storage overhead a document accumulates over its entire
  edit history — a document that's been edited for years can have far more
  tombstones than live characters.
- **Con**: Because there's no central authority, there's no natural single
  point to enforce access control, rate limits, or a canonical revision
  number for version history — those all have to be bolted on separately.

## Why Google Docs Actually Uses OT, Not CRDTs

This is worth naming explicitly, because it's a common wrong assumption:
Google Docs' production editing engine is **Operational Transformation**
(descended from the Jupiter protocol used in Google Wave), not a CRDT.
The reason is exactly the tradeoff above: Google Docs already has a
server in the loop for every single edit — for storage, access control,
and revision history — so the "no central sequencer" benefit CRDTs offer
is not something the product actually needs. Given that a server is
already mandatory, OT's per-character metadata cost simply doesn't exist,
and the sequencer conveniently doubles as the natural place to enforce
permissions (Sharing, Permissions & Access Control) and assign the
canonical revision numbers that Document Storage persists. CRDTs earn
their added memory cost specifically in the case OT can't handle at
all — genuine peer-to-peer or fully offline multi-writer sync with no
server ever in the loop — which is a different product shape than a
web-based document editor.

## Tech Choices

- **Operational Transformation** — the actual production choice, because
  a central server is already mandatory for storage and permissions, so
  OT's central-sequencer requirement costs nothing extra while avoiding
  CRDTs' permanent per-character metadata overhead.
- **Central Sequencer (per document)** — sharded per-document rather than
  global, so one document's edit volume never contends with another's;
  this is the natural place to assign revision numbers and the first
  point where a permission check can be enforced.
- **Transform Function** — the core correctness-critical piece of OT;
  must satisfy TP1 for every pair of concurrent operation types.
- **Intention Preservation** — the design goal a correct transform
  function upholds: after transformation, an operation still does what the
  user meant it to do, not merely something that doesn't crash.
- **Tombstones** — the CRDT-world mechanism (named here for contrast) that
  lets a deleted element still serve as an anchor for concurrent inserts;
  OT avoids needing this by resolving concurrency at transform time
  instead of leaving markers in the data forever.

## How to Vocalize This in an Interview

Open by naming the core insight before any diagram: "an edit is an
operation, not a new copy of the document — that's what turns 'two people
typed at once' from data corruption into a solvable ordering problem."
When asked OT vs. CRDT, don't just pick one — explain that OT needs a
central sequencer to resolve concurrency while CRDTs resolve it via
per-element IDs with no central authority, *then* explain why Google Docs
picks OT specifically because a server is already mandatory for
permissions and storage, so CRDTs' main advantage (no server needed) isn't
a real advantage for this product. That's the detail that shows you
understand *why* a real system made the choice it made, not just that you
memorized two acronyms.
