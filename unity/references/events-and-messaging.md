# Unity events and messaging

Prefer direct calls for explicit local dependencies; use events when publishers should not depend on consumers or multiple independent consumers genuinely need notifications. Select existing C# events, UnityEvent or messaging infrastructure based on the contract. UnityEvent may be appropriate for Inspector wiring; inspect serialized persistent listeners before changing callback signatures.

## Ownership
Subscribe and unsubscribe symmetrically for the actual lifetime. Do not repeatedly subscribe in OnEnable without matching cleanup. Store delegate instances when removing lambdas. Static publishers may retain destroyed components; reset owned static subscriptions when domain reload is disabled. Do not clear a shared publisher's entire subscriber list from one consumer.

## Contracts
Define whether an event is a notification of committed state or a request for work. State the payload, timing, publisher and expected thread. Avoid mutable payloads that consumers can accidentally modify. Do not rely on subscriber order unless explicitly guaranteed by the contract. Distinguish initial state retrieval from future notifications so late subscribers can initialize correctly.

C# events normally invoke subscribers synchronously; callbacks can reenter the publisher, throw or change state. Finish invariants before publishing, and define behavior for reentrancy when relevant. Avoid a global catch that hides every subscriber failure; use an explicit isolation policy if independent delivery is required. Background callbacks must marshal to the main thread before accessing Unity objects.

## Verification
Test duplicate subscription, unsubscription, destroyed listeners, rebind/pool reuse, late subscribers and repeated scene transitions. When ordering or reentrancy matters, test those contracts directly. Inspect Inspector persistent listeners after serialized event changes.
