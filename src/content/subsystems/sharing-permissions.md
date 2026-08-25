---
navLabel: "Sharing & Permissions"
title: Sharing, Permissions & Access Control
teaser: How does sharing a document with a specific person, a link, or an entire organization turn into an enforceable, fast permission check on every single edit?
category: auxiliary
order: 2
techChoices: ["ACL Table", "Role Hierarchy", "Capability Link Token", "Domain-Wide Sharing", "Permission Cache", "Audit Log"]
---

## Overview

Every other subsystem in this guide assumes an operation is allowed to
happen. This one is what actually decides that — and it has to decide it
on the hot path, on every single keystroke's operation, on every socket
connection attempt, and on every document open, without becoming the
thing that makes editing feel slow. Google Docs sharing has three
distinct shapes that all have to reduce to the same yes/no check: sharing
with a specific person, sharing via a link anyone with it can use, and
sharing with an entire organization's domain — and the role granted
(owner, editor, commenter, viewer) has to be enforced consistently across
all three.

## From "Share With" Click to Enforced Permission

Assume a document already exists and has an owner (Document Storage).
The question this subsystem exists to answer is: **how is "who can do
what to this document" represented, and how is it checked fast enough to
sit in front of every edit, every comment, and every socket connection
without adding meaningful latency to any of them?**

- **A flat allow-list per document** — a document stores the exact list
  of user IDs allowed to access it. Simple, but doesn't distinguish
  *what* each person can do (view vs. edit vs. comment), and doesn't
  represent link-based or domain-wide sharing at all — every grant has to
  be an explicit row per person.
- **Role-based ACL rows** — a document stores rows of
  `(principal, role)`, where a principal can be a specific user, a
  link-token, or a domain, and role is one of a small fixed hierarchy
  (owner > editor > commenter > viewer). This handles all three sharing
  shapes uniformly and lets every downstream check ask one question:
  "does this principal have at least role X on this document?"
- **A cached, denormalized check on the hot path** — because the ACL
  table itself is a database read, and permission has to be checked on
  every operation, cache the resolved "does this user have at least
  editor access" answer close to the sequencer, invalidated whenever the
  underlying ACL changes.

```
Share dialog ──▶ ACL row: (principal, role) ──▶ Permission check on every op/comment/connect ──▶ cached close to the hot path
```

Everything below is about how that ACL model represents all three
sharing shapes, and how the permission check stays cheap enough to run on
every single operation.

## API Design

```
POST /docs/{doc_id}/permissions
  Body: { principalType: "user"|"domain", principal: id, role: "editor"|"commenter"|"viewer" }
  -> 201 Created

POST /docs/{doc_id}/permissions/link
  Body: { role: "editor"|"commenter"|"viewer" }
  -> 201 { linkToken, url }

DELETE /docs/{doc_id}/permissions/{principalId}
  -> 204 No Content

GET /docs/{doc_id}/permissions/check
  -> 200 { role: "owner"|"editor"|"commenter"|"viewer"|"none" }
     -- called internally by the sequencer and the WebSocket connect handler,
        not by end-user clients directly
```

`GET /permissions/check` is the one endpoint everything else in this
guide silently depends on — the sequencer calls it before accepting an
operation (Editing Model), the WebSocket handshake calls it before
accepting a connection (Real-Time Sync), and comment creation calls it
before allowing a reply. It has to answer in the low single-digit
milliseconds, because it sits in front of every one of those paths.

## Database Schema

```sql
CREATE TABLE doc_permissions (
  doc_id          BIGINT NOT NULL,
  principal_type  TEXT NOT NULL,   -- 'user' | 'domain' | 'link'
  principal_id    TEXT NOT NULL,   -- user_id, domain name, or link token
  role            TEXT NOT NULL,   -- 'owner' | 'editor' | 'commenter' | 'viewer'
  granted_by      BIGINT NOT NULL,
  granted_at      TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (doc_id, principal_type, principal_id)
);

CREATE TABLE permission_audit_log (
  doc_id      BIGINT NOT NULL,
  actor_id    BIGINT NOT NULL,
  action      TEXT NOT NULL,   -- 'granted' | 'revoked' | 'role_changed'
  target      TEXT NOT NULL,
  occurred_at TIMESTAMPTZ NOT NULL
);
```

A single row can represent any of the three sharing shapes because
`principal_type` distinguishes them — a specific user, an entire domain,
or a link token — while `role` stays the same small enum across all
three, which is what lets every downstream check treat them uniformly.

## Basic Approach — Per-Document Flat Allow-List

### How it works

Each document stores a plain list of user IDs permitted to open it, with
no distinction between viewing and editing.

```
Open request ──▶ user_id in doc.allowed_users? ──▶ yes: full access, no: denied
```

### Tradeoffs

- **Pro**: Trivial to implement and to check.
- **Con**: No role distinction at all — anyone on the list can edit,
  which doesn't match the product reality of view-only or comment-only
  sharing.
- **Con**: No way to represent "anyone with this link" or "anyone in
  this company" without enumerating every individual user explicitly,
  which doesn't scale to domain-wide sharing at all.

## Scaled Approach — Role-Based ACL Across Three Principal Types

### How it works

Grant access by inserting a `doc_permissions` row for one of three
principal types. A specific person gets a `user` row. A public or
organization-wide link gets a `link` row, where the "principal" is an
unguessable token embedded in the URL itself — anyone presenting that
token is granted the row's role, with no user-identity check at all,
which is exactly what "anyone with the link" sharing means. An entire
company gets a `domain` row, checked by matching the accessing user's
verified email domain.

Every check reduces to the same question regardless of which shape
matched: **does any row granting this principal (user, their domain, or
a presented link token) meet or exceed the role required for this
action?** Editing requires at least `editor`; commenting requires at
least `commenter`; opening at all requires at least `viewer`.

```
Access attempt ──▶ resolve principal (user_id, user's domain, or link token) ──▶ look up matching ACL rows ──▶ take highest applicable role
```

### Tradeoffs

- **Pro**: One data model and one check path covers individual sharing,
  link sharing, and domain-wide sharing — no special-cased logic per
  sharing type anywhere downstream.
- **Pro**: Role hierarchy composes naturally — a user who is both
  individually granted `editor` and covered by a domain-wide `viewer`
  grant correctly gets `editor`, by simply taking the maximum across all
  matching rows.
- **Con**: A link token by itself carries no identity — revoking access
  for "anyone who had this link" means rotating the token, not removing
  a specific user, which is a coarser revocation than user-based sharing
  allows.

## Advanced Approach — Caching the Hot-Path Check

### How it works

`doc_permissions` is a database table, and the permission check has to
run in front of every accepted operation, every socket connection, and
every comment — a rate far higher than ACLs themselves change. Cache the
resolved role for a `(user_id, doc_id)` pair close to the sequencer (an
in-memory cache, or the same Redis tier Presence already uses),
invalidated explicitly whenever a `doc_permissions` row for that document
changes, rather than relying on a short TTL alone. This keeps the common
case — the same handful of collaborators repeatedly editing the same
document — down to a cache hit, while still reacting immediately when an
owner revokes someone's access mid-session.

```
Permission check ──▶ cache hit? ──▶ yes: return cached role
                                  ──▶ no: query doc_permissions, cache result
ACL row changes ──▶ explicit invalidation for that (user, doc) pair ──▶ next check re-queries
```

The revocation case is the one that actually matters for correctness: if
an owner removes someone mid-edit and the cache weren't explicitly
invalidated, that person could keep editing until a TTL happened to
expire — a real, user-visible security gap, not just a performance
concern.

### Tradeoffs

- **Pro**: The hot-path check that gates every operation, connection, and
  comment stays a cache hit in the common case, adding negligible
  latency to any of them.
- **Pro**: Explicit invalidation on write means revocation takes effect
  immediately, not "eventually, once a TTL expires" — closing the exact
  gap a naive TTL-only cache would leave open.
- **Con**: Every permission mutation now has to reliably trigger cache
  invalidation across every node that might be caching that
  `(user, doc)` pair — a missed invalidation path is a silent security
  bug, which is why this needs to be treated as a correctness-critical
  path, not a pure performance optimization.

## Tech Choices

- **ACL Table** — a uniform representation for individual, link-based,
  and domain-wide sharing, so every downstream consumer checks one thing
  regardless of how access was granted.
- **Role Hierarchy** — a small, ordered set of roles (owner > editor >
  commenter > viewer) that lets "does this principal have at least role
  X" be a single comparison, not a feature-specific check per action.
- **Capability Link Token** — an unguessable token *is* the grant for
  link-based sharing; possessing it is the credential, which is why
  revocation means rotating it rather than removing a specific identity.
- **Domain-Wide Sharing** — resolved by matching a verified email domain
  against a domain-level ACL row, letting one grant cover an entire
  organization without enumerating its members.
- **Permission Cache** — what keeps the hot-path check cheap enough to
  gate every single operation without adding perceptible latency.
- **Audit Log** — a durable record of every grant, revocation, and role
  change, which matters specifically because permission mistakes
  (over-sharing a sensitive document) need to be discoverable after the
  fact, not just prevented going forward.

## How to Vocalize This in an Interview

Open by naming what makes this subsystem different from the others: "this
one has to sit in front of every operation, every connection, and every
comment — so it can't just be correct, it has to be cheap enough to check
on the hot path without anyone noticing." Then show the three sharing
shapes reduce to one model: a specific person, a link token, and a
domain are all just different principal types on the same role-based ACL
row, checked with one comparison. Close on the caching tradeoff
unprompted: caching the check is necessary for latency, but a naive
TTL-only cache would let a revoked collaborator keep editing until the
TTL expires — which is why invalidation has to be explicit and immediate,
not just fast. That's the detail that shows you've reasoned about
security as a correctness property, not an afterthought bolted onto a
performance optimization.
