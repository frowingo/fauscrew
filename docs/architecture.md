# Backend architecture

[← Back to overview](../README.md)

The FausCrew backend is a **modular monolith in Go**. The aim was to keep the operational
footprint of a single deployable service while keeping use cases, transport and
infrastructure clearly separated, so the system could grow from "one API" to
"several instances running real-time games" without a rewrite.

## Layers

```mermaid
flowchart TB
    subgraph Transport
        HTTP["HTTP controllers<br/><sub>parse · validate · auth · map response</sub>"]
        WS["WebSocket gateway<br/><sub>authenticated envelope → command</sub>"]
    end

    MED{{"Mediator<br/><sub>Sender · registered once per request type</sub>"}}

    subgraph Application["internal/application"]
        CMD["Commands<br/><sub>state changes · transactions · business validation</sub>"]
        QRY["Queries<br/><sub>read-only · no side effects</sub>"]
        POL["Policies<br/><sub>shared business rules, injected</sub>"]
    end

    subgraph Infrastructure["internal/infrastructure"]
        RT["Realtime runtime"]
        JOBS["Jobs runtime"]
        AUTH["Social auth"]
        PUSH["Push · email · storage"]
    end

    DATA[("internal/data<br/><sub>Mongo repositories · migrations</sub>")]

    HTTP --> MED
    WS --> MED
    MED --> CMD
    MED --> QRY
    CMD --> POL
    CMD --> DATA
    QRY --> DATA
    CMD -. ports .-> Infrastructure
```

| Package | Responsibility |
|---|---|
| `cmd/api` | A thin `main`: chooses `serve`, `worker` or `migrate` |
| `internal/bootstrap` | Composition root: wiring, routes, Swagger, jobs, migrations |
| `internal/controllers` | HTTP only, with no business logic |
| `internal/application/*` | Use cases grouped by feature: `auth`, `user`, `house`, `chore`, `choreCatalog`, `notification`, `game`, `imageAsset`, `localization`, `jobs` |
| `internal/infrastructure/*` | CQRS mediator, realtime, coordination, jobs, push, social auth, telemetry, middleware |
| `internal/data` | Entities, database access, 72 versioned migrations |

## CQRS-lite, in-process

This is not CQRS with separate read stores or event sourcing. It is a strict split *inside
one process*:

- A **command** is an intent that may change state. It owns its transaction boundary and its
  business validation.
- A **query** only reads.
- Every handler exposes a single `Handle(ctx, request) (result, error)`.
- Handlers never call other handlers, directly or through the mediator. Rules that several
  handlers share live in small injectable **policy** components.
- The mediator is not a global singleton. It is built in the composition root, a duplicate
  registration fails at startup, and controllers only receive the `Sender` interface.

These rules are not left to convention. The `tests/architecture` suite parses the source and
fails the build if, for example, a controller imports a repository or a handler depends on
Fiber types.

## Data and consistency

MongoDB is the **source of truth** and runs as a **replica set in every environment**,
including local and CI. Multi-document transactions are only possible there, and silently
running without transactions on a standalone node was ruled out (ADR-004).

Concurrency is handled in layers, from cheapest to most expensive (ADR-003):

1. Atomic single-document update operators.
2. Business rules moved into the update filter, such as capacity or the current status.
3. Optimistic concurrency with an `expectedVersion` check in the same write.
4. Multi-document transactions only where an invariant really spans documents.

Short-lived data is cleaned up by TTL indexes rather than background sweeps. For example,
command receipts expire after an hour and the footprint of a cancelled match after ten minutes.

## Background jobs

Email used to block requests on SMTP. Push notifications ran in fire-and-forget goroutines and
were lost on shutdown. Deadline checks ran on every machine at once. ADR-032 moved all three to
**Asynq on the Valkey instance that was already running**, so no new infrastructure was needed:

- durable jobs that are retried and survive restarts;
- one scheduler for chore deadlines and reminders instead of one ticker per machine;
- graceful shutdown that drains HTTP for 10 s, then gives running jobs 8 s to finish;
- a separate `worker` process group that is ready in `fly.toml` and can be enabled without
  code changes.

## Security

- JWT validated before any WebSocket upgrade. User identity is **never** taken from a request
  body or message payload.
- Rate limiting middleware and limits on login and verification-code attempts.
- Social sign-in verifies provider id-tokens against JWKS. The provider only proves identity:
  sessions and accounts are FausCrew's own (ADR-023).
- Self-service account deletion, Facebook data-deletion callbacks and Apple account
  notifications, as required by store review (ADR-024–027).
- Swagger UI sits behind its own auth in production.

## Delivery

```mermaid
flowchart LR
    PR["Pull request"] --> V["vet<br/>+ go test -race<br/>against Mongo & Redis containers"]
    M["Push to master"] --> W["Warm Go build cache"]
    M --> D["Validate secrets → stage on Fly"]
    D --> R["Release command:<br/>run migrations"]
    R --> N["Roll out machines<br/>readiness check: /health/ready"]
```

- A single Docker image runs every role (`serve`, `worker`, `migrate`).
- Migrations run as a Fly **release command**, so a failed migration stops the deploy before
  any new machine takes traffic.
- Machines scale to zero when idle. Open WebSockets count as connections, so a machine is
  never stopped mid-match.
- `tests/testAffected.sh` maps changed files to Go packages and walks the `go list -test`
  graph, so a local run only executes affected tests and prints *why* each one was chosen.
