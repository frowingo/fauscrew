# Mobile

[← Back to overview](../README.md)

FausCrew is **native on both platforms**: SwiftUI on iOS, and Jetpack Compose on Android, which
is in progress.
Neither UI imitates the other. What the two platforms share is everything *below* the UI,
written once in Swift.

## One core, two native shells

```mermaid
flowchart TB
    subgraph iOS
        SUI["SwiftUI views<br/>SpriteKit scenes"]
        IVM["ViewModels · stores · coordinators"]
        IAD["Adapters: URLSession · URLSessionWebSocketTask · Keychain"]
    end

    subgraph Android
        CMP["Jetpack Compose UI"]
        KVM["Kotlin state holders"]
        AAD["Platform adapters: OkHttp · secure storage"]
        BR["swift-bridge<br/><sub>swift-java / JNI bindings</sub>"]
    end

    CORE(["FausCrewCore (Swift package)<br/><sub>models & API contracts · use cases · validation<br/>realtime codec · deterministic game simulations</sub>"])

    SUI --> IVM --> CORE
    IVM --> IAD
    CMP --> KVM --> BR --> CORE
    KVM --> AAD
```

- **`FausCrewCore`** holds the auth, user, house and chore models, the API request and response
  contracts, use cases, validation, the realtime wire codec, and game simulations that are free
  of SpriteKit and UIKit.
- **Ports and adapters.** The core defines ports for HTTP, sockets, secure storage, preferences,
  clock and logging. Each platform supplies its own adapters, so `URLSession` and `Keychain`
  never leak into shared code.
- **Android build.** The same package is compiled with the **Swift Android SDK** and exposed to
  Kotlin through generated JNI bindings. A dedicated CI workflow pins the Swift, NDK and Gradle
  versions, verifies checksums, runs the shared and bridge test suites, and fails if the
  generated bindings drift.
- **Migration without a freeze.** The iOS app kept working while the core was extracted, one
  vertical slice at a time. An iOS code path was only removed once both platforms passed the same
  characterisation tests and golden JSON fixtures.

## Games on the client

- Rendering uses **SpriteKit** on iOS, while the rules live in the core: fixed timesteps, seeded
  randomness and deterministic outcomes, tested on both platforms.
- **Offline mode** runs the same simulation locally against bots. **Online mode** sends inputs
  over the realtime protocol and renders server frames.
- Each game has its own written design surface: palette, typography, controls and orientation.
  Examples are House Rockets' landscape course that turns every 25 seconds and Faus Switch's
  mint gravity track.

## Product details that took engineering

- **Localization** comes from the server with local fallbacks, so copy can change without an
  app release (Turkish and English).
- **Sign-in** with Apple, Google, Facebook and Snapchat. Providers that hide the email address
  finish sign-up through email verification.
- **Chore review photos** are uploaded to object storage and shown only to members of the
  same house.
- **Push notifications** for reminders, reviews and announcements, delivered by durable
  backend jobs.
