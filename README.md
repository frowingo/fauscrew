<p align="center">
  <img src="assets/banner.png" alt="FausCrew — shared homes, played together" width="100%" />
</p>

<p align="center">
  <a href="https://fauscrew.iworf.com"><strong>fauscrew.iworf.com</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/architecture.md">Architecture</a>
  &nbsp;·&nbsp;
  <a href="docs/realtime-multiplayer.md">Realtime multiplayer</a>
  &nbsp;·&nbsp;
  <a href="docs/mobile.md">Mobile</a>
  &nbsp;·&nbsp;
  <a href="docs/decisions.md">Decision log</a>
</p>

<br />

**FausCrew** is a native app for people who share a home: a family, flatmates, any small crew.
It keeps chores, announcements and members in one shared space, and adds a set of short
arcade games you can play offline against bots or online against each other in real time.

The idea that ties these together is the **chore challenge**: once the chores are on the
board, the house can play for them, and the match results decide who takes which chore.

> [!NOTE]
> This is a showcase repository. The backend and mobile source code are private. This
> repo explains what was built, how it works and why it was built that way. A code
> walkthrough is available on request.

<br />

## At a glance

<table>
  <tr>
    <td width="25%" align="center"><h3>~82k</h3><sub>lines of Go in the backend</sub></td>
    <td width="25%" align="center"><h3>~75k</h3><sub>lines of Swift in the app</sub></td>
    <td width="25%" align="center"><h3>590+</h3><sub>backend tests, run with <code>-race</code> in CI</sub></td>
    <td width="25%" align="center"><h3>33</h3><sub>written architecture decisions</sub></td>
  </tr>
  <tr>
    <td width="25%" align="center"><h3>72</h3><sub>versioned MongoDB migrations</sub></td>
    <td width="25%" align="center"><h3>60 Hz</h3><sub>server-authoritative game loop</sub></td>
    <td width="25%" align="center"><h3>−75%</h3><sub>snapshot bytes after WebSocket compression</sub></td>
    <td width="25%" align="center"><h3>2</h3><sub>platforms, one shared Swift core</sub></td>
  </tr>
</table>

<br />

## The product

<img src="assets/features.jpg" alt="FausCrew home screen: today's chores, announcements and the house header" width="100%" />

| | |
|---|---|
| **Houses and invites** | Create a house, invite your crew with a code, belong to more than one house. |
| **Chores with review** | Chores move through *in progress → in review → done*. Housemates vote on reviews, can ask for a photo as proof, and get reminders before deadlines. A built-in chore catalog helps you get started. |
| **Announcements** | A pinned, house-wide board for plans and reminders, so they don't get lost in the group chat. Unread items stay on top. |
| **Games** | Short arcade rounds: offline against bots, or live online with the people in your house. |
| **Chore challenges** | Turn the chore list into a match. The results table decides who takes what. |
| **Accounts** | Email sign-up plus Apple, Google, Facebook and Snapchat sign-in, account linking, self-service account deletion, and Turkish and English throughout. |

<img src="assets/games.jpg" alt="FausCrew games: offline vs bots, online with housemates, and the game catalog" width="100%" />

<br />

## How it is built

```mermaid
flowchart LR
    subgraph Clients
        iOS["iOS app<br/><sub>SwiftUI · SpriteKit</sub>"]
        AND["Android app<br/><sub>Jetpack Compose</sub>"]
        CORE(["FausCrewCore<br/><sub>shared Swift package</sub>"])
        iOS --- CORE
        AND -. JNI .- CORE
    end

    subgraph Fly["Fly.io"]
        API["Go API<br/><sub>Fiber · CQRS-lite</sub>"]
        GW["WebSocket gateway<br/><sub>room runtime · 60 Hz tick</sub>"]
        JOBS["Background jobs<br/><sub>Asynq</sub>"]
    end

    MONGO[("MongoDB<br/><sub>replica set · source of truth</sub>")]
    VALKEY[("Valkey<br/><sub>leases · streams · pub/sub · queues</sub>")]
    S3[("Object storage<br/><sub>review photos · avatars</sub>")]
    FCM["Push<br/><sub>FCM</sub>"]

    Clients -- "HTTPS / JSON" --> API
    Clients <-- "WebSocket" --> GW
    API --> MONGO
    GW --> MONGO
    GW <--> VALKEY
    JOBS <--> VALKEY
    API --> S3
    JOBS --> FCM
```

**Backend.** Go 1.24 on Fiber, deployed to Fly.io. The app is a modular monolith: use cases
live in `internal/application` as small command and query handlers behind an in-process
mediator. Controllers only parse, authenticate and map responses. MongoDB is the source of
truth and runs as a replica set so writes can use transactions. Valkey (Redis-compatible)
handles everything short-lived: room ownership leases, command streams, live fan-out and the
job queue. → [Architecture](docs/architecture.md)

**Realtime.** Every game room is owned by exactly one API instance at a time, chosen through a
Redis lease with a fencing token. That instance runs the simulation at 60 Hz and is the only
one allowed to publish frames. Other instances relay to their own sockets. Clients recover from
any disconnect using the persisted snapshot and version, never local socket state.
→ [Realtime multiplayer](docs/realtime-multiplayer.md)

**Mobile.** A SwiftUI app with SpriteKit games. Models, API contracts, use cases, the realtime
codec and deterministic game simulations live in a shared Swift package, `FausCrewCore`. The
same package is compiled for Android with the Swift Android SDK and called from a Jetpack
Compose UI over JNI, so both platforms run one implementation of the rules.
→ [Mobile](docs/mobile.md)

<br />

## Engineering highlights

- **Decisions are written down.** 33 ADRs record context, options and consequences, including
  what was *deliberately not* added: no Kafka, no RabbitMQ, and no Redis until a measured need
  appeared. → [Decision log](docs/decisions.md)
- **Measured before optimising.** Every realtime phase came with a repeatable benchmark: Mongo
  documents per match, Redis keys left behind, ns and allocations per frame, and a two-instance
  load matrix up to 8 rooms × 8 players.
- **Correct under failure.** Optimistic concurrency, command receipts for idempotency,
  deterministic command IDs for deadline transitions, fencing tokens against stale owners, and
  bounded outbound queues that disconnect slow consumers.
- **Architecture enforced by tests.** A `tests/architecture` suite checks CQRS boundaries,
  mediator usage, HTTP error contracts, time handling and security rules on every change.
- **Fast feedback.** A custom script maps changed files to affected Go packages through the
  `go list -test` graph, so a local run takes only the tests that matter. CI runs the full
  suite with the race detector against real MongoDB and Redis containers.
- **Safe deploys.** Migrations run as a Fly release command before new machines start.
  Shutdown drains HTTP first, then waits for running jobs, so nothing is killed mid-run.

<br />

## Tech stack

| Area | Tools |
|---|---|
| Backend | Go 1.24 · Fiber · go-playground/validator · golang-jwt · swaggo (OpenAPI) |
| Data | MongoDB (replica set, transactions, TTL indexes) · Valkey · S3-compatible storage |
| Realtime | WebSockets (permessage-deflate) · Redis Streams · Pub/Sub · leases with fencing tokens |
| Jobs | Asynq on Valkey · cron scheduler · Firebase Cloud Messaging · SMTP |
| Auth | JWT · Sign in with Apple · Google · Facebook · Snapchat · OIDC/JWKS id-token checks |
| iOS | Swift 6 · SwiftUI · SpriteKit · Combine · Keychain · XCTest / Swift Testing |
| Android | Swift Android SDK · swift-java (JNI) · Kotlin · Jetpack Compose · Gradle |
| Delivery | Docker · Docker Compose · GitHub Actions · Fly.io (release commands, health checks) |

<br />

## Status

The marketing site is live at [fauscrew.iworf.com](https://fauscrew.iworf.com). The backend runs
in production on Fly.io. The iOS app is getting ready for the App Store and the Android app is
being built on the shared core.

<br />

<p align="center">
  <sub>Designed and built by <a href="https://github.com/frowingo">Emre Can Mece</a></sub>
</p>
