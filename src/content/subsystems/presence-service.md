---
navLabel: "Presence"
title: Presence & Live Collaboration — Cursors, Selections & Who's Here
teaser: How do you show ten people each other's live cursor and selection in the same document without that constant, throwaway traffic competing with the actual edits that must never be lost?
category: scaling
order: 2
techChoices: ["Ephemeral State Channel", "In-Memory Store (Redis)", "Heartbeat / TTL", "Separate Pub/Sub Topic", "Connection Sharding", "Session Affinity"]
---

## Overview

A colored cursor with someone's name floating next to it is what makes
Google Docs *feel* live, but it's fundamentally a different kind of data
than an edit: **presence is disposable.** If a cursor-position update is
lost, nothing is broken — the next one, a fraction of a second later,
fully supersedes it. If an edit operation is lost, that's real,
unacceptable data loss (Editing Model exists specifically to prevent
this). Treating both as the same kind of message would mean either
over-engineering cursor updates with durability they don't need, or —
worse — under-engineering edits by routing them through infrastructure
built for the more relaxed presence guarantees. This subsystem exists to
give ephemeral, high-frequency, loss-tolerant data its own path.

## From Mouse Movement to Every Collaborator's Screen

Assume a client already has a live connection to a document (Real-Time
Sync). The question this subsystem exists to answer is: **how does a
user's cursor position, text selection, and online/offline status reach
every other collaborator with acceptably low latency, at a message rate
far higher than actual edits, without that traffic ever needing to touch
the durable op log?**

- **Route cursor updates through the same path as edits** — treat a
  cursor move as just another operation appended to `doc_ops`. Reuses
  existing infrastructure, but pollutes the durable, replayable edit
  history with high-frequency ephemeral noise — a document's true edit
  history now has thousands of meaningless "cursor moved" entries mixed
  into revisions that actually matter for version history.
- **Poll for collaborator positions** — periodically ask the server where
  everyone's cursor is. Simple, but cursor movement is exactly the kind
  of thing where polling latency is visually obvious — a jumpy,
  lagging cursor is worse than no cursor at all.
- **A separate, ephemeral broadcast channel** — reuse the same open
  WebSocket connection from Real-Time Sync, but carry presence messages
  on a distinct message type, backed by in-memory state instead of the
  durable log, with no expectation that any individual message is ever
  retried or guaranteed delivered.

```
Cursor move ──▶ Presence message (in-memory, not logged) ──▶ Fan-out to same document's other subscribers ──▶ Render on their screen
```

Everything below is about how that ephemeral channel is kept cheap enough
to run at a much higher message rate than actual edits, and how it
recovers cleanly when a client's connection drops.

## API Design

Presence rides the same socket opened in Real-Time Sync, distinguished by
message type, so no separate connection is needed per document:

```
WS /docs/{doc_id}/stream
  -> (client send) { type: "presence", cursor: {index}, selection: {from, to} }
  <- (server push) { type: "presence", clientId, name, color, cursor, selection }
  <- (server push) { type: "presence_left", clientId }

GET /docs/{doc_id}/presence
  -> 200 { collaborators: [{ clientId, name, color, cursor, selection, lastSeen }] }
     -- used once on initial page load, before the socket is fully live
```

Presence messages are sent far more often than edit operations — every
mouse move or arrow key, versus every meaningful text change — which is
exactly why they need their own lightweight path rather than sharing the
edit pipeline's durability guarantees.

## In-Memory State, Not a Database Table

```
-- Redis, keyed by document, TTL'd — not SQL, not durable
doc:{doc_id}:presence -> {
  clientId_1: { name, color, cursor, selection, lastHeartbeat },
  clientId_2: { name, color, cursor, selection, lastHeartbeat },
  ...
}
```

There is deliberately no SQL table here. Presence state only matters
while a client is actively connected; the moment they disconnect, it
should disappear, which is precisely what an in-memory store with a
**TTL** (time-to-live) gives for free — a key that isn't refreshed by a
heartbeat within the TTL window simply expires, with no explicit cleanup
logic required.

## Basic Approach — Cursor Updates Through the Edit Pipeline

### How it works

Represent a cursor move as an operation, submitted through the same
`POST /docs/{doc_id}/ops` path as a real edit, and broadcast it the same
way.

```
Cursor move ──▶ Operation ──▶ Sequencer ──▶ doc_ops row ──▶ broadcast
```

### Tradeoffs

- **Pro**: Zero new infrastructure — reuses the entire pipeline that
  already exists.
- **Con**: Every cursor move now permanently occupies a row in the
  durable op log meant for meaningful edit history, at a message rate an
  order of magnitude higher than real edits — a document's version
  history becomes mostly noise.
- **Con**: Routes low-stakes, loss-tolerant data through the sequencer's
  ordering and transform machinery, which exists specifically to protect
  data that actually needs it.

## Scaled Approach — Ephemeral Channel Backed by In-Memory State

### How it works

Presence messages travel over the same WebSocket as edits, but as a
distinct message type that never touches `doc_ops`. The server holds
each client's latest cursor/selection in an in-memory store (Redis),
keyed by document, and fans it out to other connected clients for that
same document the same way an accepted operation fans out in Real-Time
Sync — through a per-document pub/sub topic, just a different one from
the edit-operation topic.

```
Presence message ──▶ Write to Redis (doc_id, clientId) ──▶ Publish to "presence:{doc_id}" ──▶ Fan-out to that document's subscribers
```

Each client sends a lightweight **heartbeat** — either a real presence
update or, if idle, a bare "still here" ping — on a regular interval.
Other clients render a collaborator as offline once their last heartbeat
exceeds a short timeout, without needing an explicit disconnect message,
which matters because ungraceful disconnects (a closed laptop lid, a
dead network) never get the chance to send one.

### Tradeoffs

- **Pro**: Presence traffic never touches durable storage or the
  sequencer, so its (much higher) message rate has no effect on edit
  latency or op-log size.
- **Pro**: Heartbeat-based expiry handles both graceful and ungraceful
  disconnects with the same mechanism — no special-casing "did they close
  the tab cleanly or did their laptop just die."
- **Con**: Presence state is now genuinely ephemeral — if the in-memory
  store for a shard restarts, all current cursor positions for that
  shard's documents are lost. This is an accepted tradeoff (the next
  heartbeat repopulates it within seconds) precisely because presence was
  never meant to be durable.

## Advanced Approach — Sharded Presence at High Collaborator Counts

### How it works

A document with a very large number of simultaneous viewers (a
company-wide announcement doc being read live by hundreds of people)
turns "broadcast every cursor move to everyone" into an O(n²) fan-out
problem — n collaborators each producing updates that get sent to the
other n-1. Two adjustments handle this: **throttle** presence updates
per client (cap to a fixed rate, e.g. 10/second, coalescing rapid
mouse movement into the latest position) rather than sending on every
raw input event, and **cap rendered cursors** past a threshold (show "12
others viewing" instead of twelve individually-rendered, constantly
moving cursors once the count gets high enough that individual cursors
stop being useful information anyway).

```
Raw input events ──▶ Client-side throttle (fixed rate) ──▶ Server fan-out ──▶ if viewer count > threshold: aggregate to a count instead of individual cursors
```

### Tradeoffs

- **Pro**: Keeps presence bandwidth bounded even as collaborator count
  grows, instead of growing quadratically with no ceiling.
- **Pro**: Aggregating past a threshold is also the right *product*
  decision, not just an engineering one — a screen with forty overlapping
  live cursors is not useful information to any of the forty people
  looking at it.
- **Con**: Throttling means a very fast, precise collaborative
  interaction (two people editing adjacent characters at high speed)
  sees very slightly staler cursor positions than an unthrottled system
  would show — an acceptable, deliberate latency-for-bandwidth trade
  given that cursor position, unlike edit content, doesn't need to be
  exact to be useful.

## Tech Choices

- **Ephemeral State Channel** — a distinct message type on the existing
  socket, chosen specifically so high-frequency, loss-tolerant data never
  shares infrastructure built for durability guarantees it doesn't need.
- **In-Memory Store (Redis)** — the natural fit for state that should
  vanish the moment a client disconnects, with TTL-based expiry doing
  that cleanup for free.
- **Heartbeat / TTL** — handles graceful and ungraceful disconnects
  identically, without relying on a disconnect event that isn't
  guaranteed to ever arrive.
- **Separate Pub/Sub Topic** — presence fan-out is isolated from edit
  fan-out, so a spike in cursor traffic can never add latency to actual
  edit delivery.
- **Connection Sharding** — the same per-node subscription model from
  Real-Time Sync applies here; a server only pays presence fan-out cost
  for documents it has local viewers for.
- **Session Affinity** — not required for correctness (presence, like
  edits, is fanned out via pub/sub, not direct socket-to-socket calls),
  but a client's rejoin does need to re-establish its heartbeat in the
  in-memory store on whichever node it reconnects to.

## How to Vocalize This in an Interview

Open by naming the core distinction: "presence is disposable, edits are
not — that difference in durability requirement is why they get separate
infrastructure, not because it's a different feature, but because mixing
them would either slow down edits or under-protect them." Then walk the
progression: routing cursors through the edit pipeline is simplest but
pollutes real version history with noise at a much higher message rate
than edits; an ephemeral, heartbeat-based channel backed by in-memory
state fixes that; at very high collaborator counts, throttling and
aggregating cursors past a threshold keeps bandwidth bounded and is
actually the better product decision too. Naming that TTL-based expiry
handles a dead laptop the same way it handles a closed tab — without a
disconnect event ever being required — is the detail that shows you've
thought about failure, not just the happy path.
