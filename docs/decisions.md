# Decision log

[← Back to overview](../README.md)

Every significant backend choice was recorded as an Architecture Decision Record (ADR) before
or while it was made. The full records are private. This page lists them with a one-line
summary, grouped by theme. Several of them are decisions **not** to add something.

## Foundations

| ADR | Decision |
|---|---|
| 001 | HTTP stays the main protocol. WebSocket is used only where low-latency two-way traffic is required, which means games. |
| 002 | Command and query separation is introduced gradually, inside the process. No separate services, read stores or event sourcing. |
| 003 | Concurrency is handled in layers: atomic updates, then rules in filters, then optimistic versions, then transactions. |
| 004 | MongoDB runs as a replica set in every environment, because transactions need it. Silently degrading on a standalone node is not allowed. |
| 005 | No Redis at the start. It was added later, once multi-instance realtime made it necessary. |
| 006 | No RabbitMQ. It is not a prerequisite for CQRS or WebSockets. |
| 007 | No Kafka. Nothing here needs a high-volume replayable stream. |
| 033 | Application wiring lives in an importable `internal/bootstrap` package, not in `package main`. |

## Multiplayer core

| ADR | Decision |
|---|---|
| 008 | Design the game protocol before building the infrastructure. |
| 009 | Build multi-instance coordination before the game domain. |
| 010 | `GameSession` is the shared lifecycle aggregate for every game. |
| 011 | Sessions use optimistic concurrency with an expected version on every write. |
| 012 | Session flows are CQRS handlers with command idempotency through receipts. |
| 013 | One writer per room: a Redis lease with a fencing token, and MongoDB as the source of truth. |
| 014 | WebSocket gateway: JWT before upgrade, identity from the token, bounded queues, one subscription per room per instance. |
| 015 | The server-side game catalog decides modes and limits, and each house has one active session. |
| 016 | Protocol v1 and an unfinished game were retired once nothing used them. |
| 017 | Retention periods for game data, and the unused outbox was removed: 28 → 12 documents per match. |
| 018 | Game module contract: the core owns lifecycle, ownership and transport, while games own rules and simulation. |
| 019 | Game config lives in the database and is frozen onto each session. No deploy is needed to tune a game. |
| 020 | Shared frame projection and a local short-circuit. Wire bytes are unchanged and pinned by a test. |
| 021 | A second, turn-based pipeline whose state lives entirely in the session document. |
| 022 | Per-connection WebSocket compression cut snapshots by 56–75 % and raised capacity per machine 4×. |

## Game-specific rules

| ADR | Decision |
|---|---|
| 028 | House Tanks rounds are module state, not new core phases. |
| 029 | In House Tanks a disconnect is not an elimination. The tank stays as a target until its player returns. |
| 030 | Lobby intents, such as choosing a colour, get their own session field and path. |
| 031 | Faus Switch rewinds to the client's tick within a bounded window, with a short grace window at the finish line. |

## Accounts and compliance

| ADR | Decision |
|---|---|
| 023 | Social sign-in: the provider only proves identity. Accounts and sessions are FausCrew's own. |
| 024 | Users can delete their own account in the app, as App Store review requires. |
| 025 | A Facebook data-deletion request always deletes the account. |
| 026 | Social sign-ups without an email address are completed only after the email is verified. |
| 027 | Explicit provider linking for signed-in users, and handling of Apple account notifications. |

## Operations

| ADR | Decision |
|---|---|
| 032 | Background jobs run on Asynq over the existing Valkey, giving durable email, push and a single deadline scheduler. |
