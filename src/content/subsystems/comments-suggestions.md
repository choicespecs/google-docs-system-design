---
navLabel: "Comments & Suggestions"
title: Comments & Suggested Edits
teaser: How does a comment or a suggested edit stay correctly anchored to a specific piece of text even as the document keeps changing underneath it?
category: auxiliary
order: 1
techChoices: ["Anchor via Op Transform", "Thread / Reply Model", "Suggestion as Tracked Op", "Resolved State", "Notification Fanout"]
---

## Overview

A comment anchored to the word "budget" needs to stay attached to that
word even after someone inserts three paragraphs above it — the anchor
can't be a fixed character index, because every edit before it shifts
that index. This turns out to be the same core problem Editing Model
already solved for concurrent typing: an anchor is a position in the
document that needs to move correctly as operations are applied around
it. Comments and suggestions are best understood not as a new data model,
but as a second kind of thing that rides the *same* transform machinery
that already keeps concurrent edits correct.

## Anchoring to a Moving Target

Assume operations are already being transformed and applied in order
(Editing Model). The question this subsystem exists to answer is: **how
does a comment's or suggestion's position stay correct as the document
changes, and how is a suggested edit different from a real edit if both
are, underneath, just operations?**

- **Store a fixed character index** — a comment remembers "attached to
  index 340." Simple, but any edit before index 340 (an insert, a
  delete) invalidates it instantly — the comment silently drifts onto
  the wrong text with no way to detect that it happened.
- **Store the anchored text itself and re-search on load** — remember
  "attached to the substring 'Q3 budget'" and find it again each time the
  document is displayed. Survives some edits, but breaks the moment that
  exact substring appears twice, or is itself edited even slightly (a
  typo fix inside the anchored phrase).
- **Transform the anchor alongside every operation, same as a cursor** —
  represent an anchor as a position that gets adjusted by the transform
  function every time an operation is applied, exactly the way Editing
  Model already transforms concurrent operations against each other and
  Presence transforms cursor positions.

```
Anchor at position P ──▶ Operation applied elsewhere in doc ──▶ Transform(anchor, op) ──▶ Anchor still correct at new position P'
```

Everything below is about the comment and suggestion data model built on
top of that already-solved anchoring primitive.

## API Design

```
POST /docs/{doc_id}/comments
  Body: { anchorStart, anchorEnd, text }
  -> 201 { commentId, threadId }

POST /docs/{doc_id}/comments/{threadId}/replies
  Body: { text }
  -> 201 { replyId }

PATCH /docs/{doc_id}/comments/{threadId}
  Body: { resolved: true }
  -> 200

POST /docs/{doc_id}/suggestions
  Body: { baseRevision, ops: [Operation, ...] }
  -> 200 { suggestionId, appliedRevision }
     -- ops are transformed and stored exactly like real edits, but flagged
        as suggested rather than applied to the visible document directly

POST /docs/{doc_id}/suggestions/{suggestionId}/accept
  -> 200   -- the suggested op is now applied as a real, un-flagged operation
POST /docs/{doc_id}/suggestions/{suggestionId}/reject
  -> 200   -- the suggested op is discarded, document is unaffected
```

The key design decision is visible in `POST /suggestions`: a suggestion
is submitted through the *same* transform pipeline as a real edit — it
gets a `baseRevision`, gets transformed against anything concurrent, and
is assigned a revision — but it's stored with a flag that keeps it
rendered as a proposed change (strikethrough/underline) rather than
silently becoming the document's actual content.

## Database Schema

```sql
CREATE TABLE comment_threads (
  thread_id     BIGINT PRIMARY KEY,
  doc_id        BIGINT NOT NULL,
  anchor_start  INT NOT NULL,   -- kept in sync via the same transform function as cursors
  anchor_end    INT NOT NULL,
  resolved      BOOLEAN NOT NULL DEFAULT FALSE,
  created_at    TIMESTAMPTZ NOT NULL
);

CREATE TABLE comment_replies (
  reply_id    BIGINT PRIMARY KEY,
  thread_id   BIGINT NOT NULL REFERENCES comment_threads(thread_id),
  author_id   BIGINT NOT NULL,
  body        TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL
);

CREATE TABLE suggested_ops (
  suggestion_id  BIGINT PRIMARY KEY,
  doc_id         BIGINT NOT NULL,
  revision       BIGINT NOT NULL,   -- assigned by the same sequencer as real edits
  op_payload     JSONB NOT NULL,
  status         TEXT NOT NULL DEFAULT 'pending'  -- 'pending' | 'accepted' | 'rejected'
);
```

`comment_threads` is durable, unlike Presence's in-memory cursor
state — a comment needs to survive a server restart and outlive the
session that created it, which is exactly the opposite durability
requirement from a cursor position.

## Basic Approach — Fixed Character Index

### How it works

A comment stores `anchorIndex: 340` at creation time. Rendering means
finding the run of text currently at index 340 and drawing a highlight
there — with no adjustment for anything that happened since.

```
Create comment ──▶ store fixed index ──▶ render at that literal index later
```

### Tradeoffs

- **Pro**: Trivial to implement and to reason about at creation time.
- **Con**: Any edit before that index — even one character — invalidates
  it instantly and silently. A comment meant for "the budget paragraph"
  can end up highlighting an unrelated sentence with no indication
  anything went wrong.

## Scaled Approach — Anchors Transformed Alongside Every Operation

### How it works

Treat a comment's `anchorStart`/`anchorEnd` exactly like a cursor
position in Presence: every time an operation is accepted by the
sequencer, run the same transform function used for concurrent edits
against every live anchor in that document, adjusting each one's position
to account for what just happened. An insert before an anchor shifts it
forward by the inserted length; a delete that fully contains an anchor's
range collapses it to a single point (the comment is still "there," even
though the specific text it was attached to no longer exists) rather than
pointing at arbitrary, unrelated content.

```
Operation accepted ──▶ Transform function applied to every live anchor in the doc ──▶ Anchors stay correctly positioned relative to surrounding text
```

### Tradeoffs

- **Pro**: Reuses the exact correctness machinery already built and
  proven for concurrent editing — no separate anchor-tracking algorithm
  to design, implement, and get right independently.
- **Pro**: Handles the full range of edit types (insert, delete,
  format) uniformly, because they were already handled uniformly for the
  editing model itself.
- **Con**: Every accepted operation now has to update every live anchor in
  that document, not just apply to the text — a document with hundreds of
  open comment threads pays a real, if small, per-operation cost that a
  document with none doesn't.

## Advanced Approach — Suggestions as Flagged, Reversible Operations

### How it works

A suggested edit is transformed and stored through the identical pipeline
as a real edit — same `baseRevision`, same transform function, same
revision assignment — but persisted with a `status: pending` flag rather
than being merged into the document's rendered content. The client
renders pending suggestions distinctly (strikethrough for a suggested
deletion, underline for a suggested insertion) by checking each
operation's status, not by maintaining a second parallel document.
**Accepting** a suggestion simply flips its status and lets it render as
normal content; **rejecting** it removes it from the rendered view
without ever having mutated the real document. Because suggestions live
in the same operation stream, they get transformed against concurrent
edits automatically — a suggestion made while someone else is typing
elsewhere in the document still lands in the right place.

```
Suggested op ──▶ same transform pipeline as real edits ──▶ stored with status=pending ──▶ rendered as proposed, not applied
Accept ──▶ status flips to accepted, renders as normal content
Reject ──▶ status flips to rejected, excluded from rendered content, document unaffected
```

### Tradeoffs

- **Pro**: No second editing engine to build — suggestions inherit
  correctness under concurrency for free, because they go through the
  exact same transform function real edits already use.
- **Pro**: Accept/reject is a metadata flip, not a document mutation,
  which means it's instant and trivially reversible before it's finally
  accepted.
- **Con**: Rendering has to distinguish pending-suggestion operations
  from applied ones at display time for every client, which is real
  client-side complexity layered on top of already-complex operational
  transform rendering.

## Tech Choices

- **Anchor via Op Transform** — the core reuse decision: comments and
  suggestions don't need a new positional model, they need the one
  Editing Model already built for concurrent operations.
- **Thread / Reply Model** — comments support ongoing discussion, not
  just a single note, which is why they're a thread with replies rather
  than a flat, single-message annotation.
- **Suggestion as Tracked Op** — the mechanism that lets "suggest mode"
  exist without a second, parallel editing engine.
- **Resolved State** — a comment thread's lifecycle (open → resolved) is
  explicit and durable, distinct from a suggestion's lifecycle
  (pending → accepted/rejected), because the two represent different
  kinds of collaboration.
- **Notification Fanout** — a new reply or an @-mention inside a comment
  thread needs to reach a collaborator even if they don't currently have
  the document open, which is a durable, asynchronous notification path
  distinct from Real-Time Sync's live-connection push.

## How to Vocalize This in an Interview

Open by naming the reuse, because it's the strongest part of the answer:
"a comment's anchor and a live cursor are the same underlying problem —
a position that has to stay correct as operations get applied around it —
so this subsystem doesn't invent new machinery, it reuses the transform
function Editing Model already had to get right." Then distinguish
comments from suggestions clearly: comments are durable metadata attached
to a position; suggestions are real operations that go through the exact
same pipeline as an edit but are flagged instead of merged, which is why
accept/reject can be instant. Naming what happens when a delete fully
consumes a comment's anchored text — it collapses to a point rather than
jumping to unrelated content — is the detail that shows you've thought
past the happy path.
