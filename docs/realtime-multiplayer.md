# Realtime multiplayer

[← Back to overview](../README.md)

FausCrew's online games are **server-authoritative**. The server runs the simulation and
clients send inputs. The system was designed to run on **several API instances from day one**
(ADR-009). That ruled out the usual shortcut of keeping rooms in one process's memory.

## Core idea: one writer per room

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Client A
    participant G1 as Instance 1 (gateway)
    participant V as Valkey
    participant G2 as Instance 2 (room owner)
    participant M as MongoDB

    G2->>V: acquire lease · fencing token n
    C1->>G1: WebSocket upgrade (JWT checked first)
    G1->>M: load snapshot + version
    G1-->>C1: gameSession.snapshot (seq = version)
    C1->>G1: input / command
    G1->>V: XADD room command stream
    V->>G2: deliver command (in order)
    G2->>M: apply via CQRS handler (optimistic version check + receipt)
    G2->>V: publish frame (Lua checks fencing token)
    V-->>G1: room event
    G1-->>C1: frame (shared projection)
```

- **Ownership.** Each active room is run by exactly one instance, which holds a Redis lease.
  Every new owner gets a strictly increasing **fencing token**. A stale owner's publishes are
  rejected inside Redis by a Lua check, so a paused or partitioned instance cannot corrupt a
  room.
- **Commands.** Inputs travel on a Redis Stream to the owner and are applied in order. They are
  acknowledged only after the application handler succeeds. Redelivered entries are harmless
  because **command receipts** make each command apply exactly once.
- **Deadlines.** Countdown and ready-window transitions run as a system actor with a
  deterministic command ID. If two instances both try the same transition during a failover,
  optimistic concurrency together with the receipt makes sure only one wins.
- **Source of truth.** Redis is only used for transport and ownership. MongoDB holds the
  versioned snapshot. If a pub/sub message is lost, the client simply resyncs from the
  persisted snapshot and version.
- **Safety by configuration.** The lease must outlast the renew interval, the command timeout
  and the retry budget combined. Any other configuration is rejected at startup.

## Gateway

| Concern | Behaviour |
|---|---|
| Auth | JWT validated before upgrade. House membership checked. `actorId` comes from the token and is never taken from the payload. |
| Protocol | Versioned envelope with a unique message ID. Unknown top-level fields are rejected. Results are `commandAccepted`, `snapshot` or `commandRejected`. |
| Join race | Events that arrive while the first snapshot loads are buffered. Older versions are dropped and newer ones delivered in order. |
| Back-pressure | 16 KiB inbound limit, per-connection rate limit, one writer per socket, a 64-message outbound queue. Slow consumers are disconnected. |
| Fan-out | One Redis subscription **per room per instance**, not per connection. |
| Compression | `permessage-deflate`, negotiated per connection and backward compatible. |

## Two game pipelines

The shared core owns lifecycle, ownership, persistence, transport and fan-out. A game only
supplies its rules, wire models and simulation (ADR-018), so **a new game does not change the
core**.

- **Tick pipeline**: continuous games such as *House Rockets*, *House Tanks* and *Faus Switch*.
  An in-memory simulation advances at a fixed step (60 Hz), checkpoints periodically, and
  rebuilds from the last checkpoint if ownership moves.
- **Turn pipeline**: turn-based games, first piloted with tic-tac-toe. There is no runtime in
  memory. The whole game state lives on the session document and is committed in the command
  that changes it, so recovery is just a read (ADR-021).

Game settings live in a `Game` collection and are **frozen onto each session** when it starts.
Games can be turned on, rolled out to specific houses or re-tuned without a deploy, and a
match in progress never changes rules (ADR-019).

Game-specific problems got their own decisions. One example is *Faus Switch*, where the only
input is a gravity flip whose result depends on the exact tick. Clients on mobile networks
fall behind the server, so the server **rewinds** to the client's tick within a bounded window,
validates the flip against that clipped tick and replays forward. A short grace window at the
finish line keeps late but legitimate inputs fair (ADR-031).

## Measured, then optimised

Each phase started from a repeatable baseline (Apple M2, Go 1.24, MongoDB 7 replica set). The
same commands are re-run after every change.

**Persistence cleanup (ADR-017)**

| Per 4-player match | Before | After |
|---|---|---|
| Documents left behind | 28 | 12 |
| Mongo write commands | 39 | 23 |
| Redis keys without TTL after cleanup | 1 | 0 |

**Two-instance load matrix (3 s runs, averaged per worker, `GOMAXPROCS=1`)**

| Rooms × players | CPU / worker | Redis cmds/s | ACK p95 bound |
|---|---|---|---|
| 1 × 8 | 4.6 % | 92 | 100 ms |
| 4 × 8 | 14.7 % | 367 | 100 ms |
| 8 × 8 | 20.0 % | 723 | 100 ms |

At 8 rooms × 8 players a physics step averaged **0.04 ms**, the tick interval held at
**16.67 ms** (60 Hz), and worker memory was 35 MB. Across every combination there were zero
overloads, checkpoint errors, slow-consumer kicks or admission rejections. The bottleneck was
serialisation and fan-out, not simulation, so that is where the next optimisations went:

- **Shared projection (ADR-020).** A frame is decoded once per hub. Connections that would see
  identical bytes are grouped, so the payload is encoded once and shared. Wire bytes stay
  identical, and a test pins that.
- **Local short-circuit.** The owning instance delivers to its own sockets from memory and
  skips Redis for periodic frames when no other instance has subscribers. Lease validity is
  still checked locally.
- **Compression (ADR-022).** Snapshot size fell **56 %** in 2-player rooms and **75 %** in
  8-player rooms (3,805 → ~950 bytes) for about 3.5 points of extra CPU. That made it possible
  to raise production capacity from 1 room / 8 connections to 4 rooms / 32 connections per
  machine.
- **Not done on purpose.** A shared tick scheduler was dropped. One ticker per room costs about
  480 wake-ups a second across 8 rooms, which is not measurable. The decision is written down
  together with the numbers behind it.
