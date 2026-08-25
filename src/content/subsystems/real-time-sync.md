---
navLabel: "Real-Time Sync"
title: Real-Time Sync — Broadcasting Edits to Every Open Client
teaser: How does one user's keystroke reach every other open tab within milliseconds, in the right order, without the server holding open connections becoming the bottleneck?
category: data-flow
order: 2
techChoices: ["WebSockets", "Per-Document Pub/Sub Topic", "Connection Sharding", "Client Revision Cursor", "Acknowledgment + Retry", "Reconnect Backoff"]
---

## Overview

Editing Model solves *what happens* when two operations collide — this
subsystem solves *how every other open client finds out an operation
happened at all*, fast enough that collaborative editing feels live rather
than like refreshing a page. The naive answer, polling, means every
client asking "did anything change?" on a timer, which is both slow (edits
only appear on the next poll) and wasteful (most polls find nothing new).
The real answer is a **persistent connection** the server can push through
the instant an operation is accepted — turning the direction of
information flow from "client asks" to "server tells."

## From Accepted Operation to Every Open Tab

Assume an operation has already been transformed and accepted by the
sequencer (Editing Model) and appended to the op log at some revision
number. The question this subsystem exists to answer is: **how does that
one accepted operation reach every other client with this document open,
in the same order it was applied, without every client hammering the
server to find out?**

- **Polling** — every client asks `GET /docs/{doc_id}/ops?since=rev` on a
  fixed interval (say every 2 seconds). Trivial to implement and stateless
  on the server, but latency is bounded by the poll interval, and a
  popular document with many viewers turns into a constant stream of
  mostly-empty requests.
- **Long polling** — a client's `GET` request is held open by the server
  until either a new operation arrives or a timeout fires, then the
  client immediately re-issues the request. Cuts latency close to zero
  for the common case, but still costs one HTTP request per round trip
  and one open connection per waiting client.
- **Persistent WebSocket connection** — the client opens one long-lived,
  bidirectional connection per document session; the server pushes new
  operations down that same connection the instant they're accepted, with
  zero per-push connection or request overhead.

```
Operation accepted at revision N ──▶ Fan-out to every subscriber of doc_id ──▶ Push down open connection ──▶ Client applies at revision N
```

Everything below is about how that fan-out is actually implemented once a
single popular document can have thousands of simultaneous viewers.

## API Design

```
WS /docs/{doc_id}/stream?since=rev
  <- (server push) { type: "op", revision: rev, op: Operation }
  <- (server push) { type: "presence", ... }   (see Presence & Live Collaboration)
  -> (client send) { type: "op", baseRevision: rev, ops: [Operation, ...] }
  -> (client send) { type: "ack", revision: rev }

GET /docs/{doc_id}/ops?since=rev
  -> 200 { ops: [Operation, ...], latestRevision: rev }   (reconnect catch-up — see Editing Model)
```

Opening the socket with `?since=rev` means a client that already has the
document open to some revision doesn't need a separate catch-up call on a
clean connect — the server can immediately backfill anything it missed
before switching to live push. `ack` matters more than it looks: without
an application-level acknowledgment, the server has no signal that a
client actually applied an operation rather than just having a TCP
connection that hasn't dropped yet, which matters for detecting a client
that's silently stuck.

## Fan-Out Architecture

```sql
-- which server process currently holds each client's live connection
-- (in-memory / Redis, not a durable table — rebuilt on reconnect)
doc_id -> set of { connection_id, server_node, last_ack_revision }
```

A single document's subscriber set doesn't live in a SQL table — it's
runtime state on whichever server node holds each connection. The
mechanism that gets an accepted operation from the sequencer to every one
of those connections, even when they're spread across many server
processes, is the actual scaling problem this subsystem solves.

## Basic Approach — Polling Every Few Seconds

### How it works

Each open tab calls `GET /docs/{doc_id}/ops?since=rev` on a fixed
interval and applies whatever new operations come back.

```
Client timer fires ──▶ GET ops since last-known revision ──▶ apply any results
```

### Tradeoffs

- **Pro**: Completely stateless on the server — no connection to manage,
  trivial to load balance across any number of servers.
- **Con**: Latency is bounded by the poll interval — a 2-second interval
  means a collaborator's edit can take up to 2 seconds to appear, which
  does not feel "real-time."
- **Con**: Wasteful at scale — most polls against a quiet document return
  nothing, but the server still has to handle the request.

## Scaled Approach — WebSocket Fan-Out Through a Pub/Sub Layer

### How it works

Each client opens one WebSocket to whichever server node accepts the
connection (routed through a normal load balancer, no special affinity
needed for correctness). Because a document's many viewers can land on
many different server nodes, the sequencer doesn't push to sockets
directly — it publishes the accepted operation to an internal **pub/sub
topic** keyed by `doc_id`. Every server node that has at least one client
subscribed to that document also subscribes to that topic, receives the
published operation, and pushes it down every local socket for that
document.

```
Sequencer accepts op ──▶ Publish to topic "doc:{doc_id}" ──▶ Every subscribed server node ──▶ Push down each local socket for that doc
```

### Tradeoffs

- **Pro**: Decouples "which server accepted this operation" from "which
  server holds any given client's socket" — a document's viewers can be
  spread across hundreds of server nodes and every one still gets every
  update, because the pub/sub layer, not direct server-to-server calls,
  does the fan-out.
- **Pro**: A server node only pays fan-out cost for documents it actually
  has local subscribers for, so overall system cost scales with total
  connection count, not with (server count × document count).
- **Con**: A client that misses a push (a momentary network blip, a
  reconnect) needs an explicit catch-up path — the push channel itself is
  best-effort, not the source of truth. That's exactly what `?since=rev`
  on reconnect and the durable op log (Document Storage) exist for.
- **Con**: Every server node now holds live connection state, which means
  a node restarting drops every connection it was holding — covered next.

## Advanced Approach — Ordered Delivery with Ack-Based Retry and Reconnect Backoff

### How it works

Two failure modes need explicit handling once fan-out is real
infrastructure rather than a direct call: **lost pushes** and **thundering
herd on reconnect**.

For lost pushes: the client tracks the last revision it has applied and
sends periodic `ack` messages. If the server notices a client hasn't
acked in longer than expected, or the client itself detects a gap (it
received revision `N` then `N+2` with no `N+1`), the client falls back to
`GET /docs/{doc_id}/ops?since=rev` to fetch exactly what it's missing,
then resumes live push. The push channel is always a *latency*
optimization on top of a *durable, replayable* source of truth, never the
only copy of what changed.

For reconnect storms: when a server node holding many connections
restarts, every one of those clients gets disconnected simultaneously. If
they all reconnect immediately, the reconnect spike itself can overload
whatever node they land on next — a self-inflicted second outage. Each
client instead waits a randomized delay with **exponential backoff and
jitter** before reconnecting, spreading the reconnection load into a ramp
instead of a spike.

```
Gap detected (N, then N+2) ──▶ fall back to GET ops?since=N ──▶ backfill N+1 ──▶ resume live push
Server node restarts ──▶ every client disconnected ──▶ each waits jittered backoff ──▶ reconnect ramp, not spike
```

### Tradeoffs

- **Pro**: The system tolerates individual server restarts and momentary
  network loss without any client ever silently missing an operation —
  the durable log plus gap detection guarantees eventual delivery even
  though the live push path is best-effort.
- **Pro**: Jittered backoff turns a correlated failure (one node's
  restart) into an uncorrelated recovery, which is the difference between
  "brief blip" and "cascading outage."
- **Con**: Real added complexity on the client — it now has to track
  revision continuity and manage its own reconnect state machine, not
  just render whatever the socket hands it.

## Tech Choices

- **WebSockets** — a persistent, bidirectional connection is what turns
  "server tells" into a real option instead of "client repeatedly asks."
- **Per-Document Pub/Sub Topic** — decouples which server accepted an
  operation from which servers hold that document's viewer connections,
  which is what lets fan-out scale independently of connection count per
  node.
- **Connection Sharding** — no server needs global knowledge of every
  connection; it only needs to know about the documents it currently has
  local subscribers for.
- **Client Revision Cursor** — the client's own bookkeeping of the last
  applied revision, which is what makes gap detection and resumable
  catch-up possible without server-side per-client tracking.
- **Acknowledgment + Retry** — turns "the socket hasn't dropped" into "the
  client actually applied this," which is the real signal needed to
  detect a silently stuck client.
- **Reconnect Backoff (exponential + jitter)** — the specific mechanism
  that prevents a server restart from becoming a reconnect-storm outage.

## How to Vocalize This in an Interview

Open by separating the two questions explicitly: "Editing Model decides
what an operation means once it's accepted — this subsystem is purely
about getting an already-accepted operation to every other open client
fast." Then walk the escalation in one breath: polling is slow and
wasteful, long polling cuts latency but still costs a request per round
trip, WebSockets remove both costs but need a fan-out layer once one
document's viewers are spread across many servers. Close by naming the
failure modes unprompted — a client can miss a push, and a server
restarting can drop every connection it held at once — and the two fixes
(gap-detection fallback to the durable log, jittered reconnect backoff).
That's what separates "I know WebSockets exist" from "I've thought about
what happens when this infrastructure actually fails."
