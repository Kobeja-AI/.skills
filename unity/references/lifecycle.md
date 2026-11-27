# Unity lifecycle and ownership

## Initialization
Use Awake for local initialization and references, OnEnable for enable-scoped setup, Start for work that can wait until the first enabled frame. Do not assume an arbitrary component's Awake, Start or registration has already happened, especially for runtime instantiation and inactive objects. Use explicit initialization/readiness when ordering matters; avoid global script execution order as a substitute for dependency management.

Use Update for frame-dependent logic, FixedUpdate for fixed-step simulation and appropriate physics operations, and LateUpdate when behavior depends on preceding frame updates. Physics callbacks and input sampling have different timing; capture input and consume it in the correct simulation phase. Use the relevant scaled/unscaled time source; do not multiply by deltaTime when an API already integrates time.

## Ownership table
| Lifetime | Typical setup | Cleanup |
| --- | --- | --- |
| Enabled component | OnEnable | OnDisable |
| Object | Awake or explicit initialization | OnDestroy or explicit disposal |
| Pool lease | Rent / activation | Return / deactivation |
| Scene | Scene composition | Scene unload / disposal |
| Application service | Bootstrap | Explicit shutdown |

OnDestroy is not guaranteed for every object or every application termination path. Do not rely on it alone to save critical data. Pair cleanup with actual ownership; make cleanup safe after partial initialization and repeated calls. Disable-scoped subscriptions should not be removed only at destruction. Do not dispose shared services from a consumer that does not own them.

## Destroyed objects and pooling
UnityEngine.Object overloads equality; a destroyed native object can leave a managed reference that compares equal to null. Null-conditional and null-coalescing operators do not use that overloaded equality. Use Unity-aware checks for engine object references, especially after awaits. Do not apply these semantics to ordinary C# objects.

For pooled objects reset timers, state, animation, physics velocity where appropriate, callbacks, subscriptions and pending operations. A stale callback must not mutate the next lease; use cancellation and/or lease identity. Do not destroy an object owned by a pool without coordinating with it.

## Scenes, static state and application lifetime
Handle additive scenes and duplicate persistent objects explicitly. Unsubscribe scene events and remove stale references on unload. Account for disabled domain/scene reload in Editor play mode: static fields and event handlers may persist between sessions. Reset owned static state through appropriate runtime initialization hooks when required. Treat application pause/focus changes as distinct from shutdown; mobile OS termination can occur without a quit callback.

## Verification
Exercise repeated enable/disable, pool reuse, runtime instantiation, scene unload during async work, and repeated Play Mode entry where relevant. Check for duplicate registration, leaked references and ordering assumptions.
