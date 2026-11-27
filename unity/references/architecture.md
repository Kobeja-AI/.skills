# Unity architecture

## Boundaries and composition
Use plain C# for gameplay rules, state transitions, calculations and service logic that does not need engine APIs. Keep MonoBehaviour adapters responsible for scene references, input, presentation and engine callbacks. Do not create a wrapper for every Unity API merely to make it mockable. Introduce a boundary when it makes ownership, portability or testing materially better.

Use the existing composition root (bootstrap scene, installer or explicit initialization service). Make dependencies visible through constructors for plain classes and serialized references or explicit initialization for components. Do not construct MonoBehaviours or ScriptableObjects using `new`. Use AddComponent, Instantiate or ScriptableObject.CreateInstance as appropriate. Avoid using service locators to hide mandatory dependencies. A singleton may be reasonable for a genuinely application-scoped service, but document initialization, shutdown and duplicate instance behavior.

## State and presentation
Keep authoritative runtime state separate from views. A UI refresh must not inadvertently execute a gameplay command. Treat ScriptableObject assets as shared configuration by default; use explicit runtime state objects or deliberate clones for mutable per-session state. Avoid accidental mutation of asset-backed configuration in Play Mode. Separate persistence contracts from engine objects and runtime state where the lifetimes differ.

Use a state machine when a feature has explicit mutually exclusive states and transitions (e.g. loading, ready, failed). Define legal transitions, cancellation and reentry behavior. Do not add a framework to represent a simple boolean state. For pooled views, reset presentation and detach old data subscriptions before rebinding.

## Integration boundaries
Wrap SDKs, network and platform services when their lifecycle, errors or API churn warrant isolation. Keep third-party DTOs at integration boundaries when their contracts differ from domain models. Distinguish SDK initialization from service readiness; handle unavailable services without preventing unrelated gameplay. For economy, entitlements and competitive multiplayer, do not treat client state as authoritative for security-sensitive decisions.

For reusable packages, separate public API from implementation, editor tooling and samples. Avoid dependencies on scene-specific bootstrap or project-specific tags. Declare dependencies through the package manifest and respect supported Unity versions. Consult assembly-definitions.md and platform-compatibility.md.

## Verification
Test pure rules independently; exercise engine adapters and scene wiring through Play Mode or representative integration tests. Check startup, teardown, reentry and missing optional services. Review dependency direction, prefab references and ownership rather than demanding a named architecture. For significant boundary changes, activate system-design.
