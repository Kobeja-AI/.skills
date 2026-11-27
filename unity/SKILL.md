---
name: unity
description: Implement, debug, test and review Unity C# projects, including lifecycle, serialized assets, asynchronous operations, runtime performance, editor tooling and player builds.
version: 1.0.0
metadata:
  hermes:
    tags: [unity, csharp, gamedev, mobile]
---

# Unity Engineering

## Scope

Use for Unity runtime, editor, tooling, asset and SDK tasks. Apply the `software-engineering` skill for universal implementation standards and repository policy for authorization. This skill specializes those standards; it does not replace them.

## Establish the environment

- Read ProjectSettings/ProjectVersion.txt, Packages/manifest.json, Packages/packages-lock.json when present, relevant assembly definitions and repository instructions.
- Identify target platforms, render pipeline, scripting backend, installed packages and existing conventions from evidence. Do not assume Unity 6, UniTask, Addressables, DOTS, URP or a dependency injection framework is installed.
- Identify whether the Editor and required platform modules are executable. Do not open a project with a different Editor version or launch a competing Editor against an open project.
- Inspect affected scenes, prefabs, ScriptableObjects and serialized fields before compatibility-sensitive changes.

## Essential Unity rules

- Prefer plain C# for logic independent of engine APIs; use MonoBehaviour for engine integration and ScriptableObject for appropriate asset-backed data.
- Pair initialization, subscriptions, cancellation and resource release with the actual ownership lifetime (object, enable period, scene, pool lease or application).
- Account for UnityEngine.Object destroyed-object semantics and unspecified cross-object initialization order.
- Preserve serialized data, GUIDs, file IDs and .meta files. Move metadata with its asset; never fabricate references to existing assets.
- Keep editor-only APIs out of player assemblies. Respect assembly and platform boundaries.
- Access main-thread-only APIs only from the Unity main thread. Avoid blocking it on asynchronous operations.
- Use the existing asset loading and async frameworks; release owned handles and instances through the correct mechanism.
- Evaluate frame-time, allocation and memory costs on affected hot paths; profile significant optimizations on representative target devices when available.
- Treat Editor success, Edit Mode tests, Play Mode tests and player builds as distinct evidence. Standalone .NET compilation is not Unity compilation.
- Do not upgrade the Editor, replace global packages or change project-wide build/serialization settings without repository authorization.

## Reference selection

Read only the references needed for the current work. Paths are relative to this skill directory; use the skill loader's reference-reading mechanism when available. Do not load every reference by default.

| Reference | When to read |
| --- | --- |
| references/architecture.md | Gameplay features, UI/state, composition, SDK boundaries, service design. |
| references/lifecycle.md | Initialization, object lifetime, pooling, scenes, static state, physics timing. |
| references/serialization.md | Inspector fields, ScriptableObjects, prefab/scene data, type or field migrations. |
| references/async-programming.md | Tasks, UniTask, Awaitable, coroutines, cancellation, threading. |
| references/events-and-messaging.md | Event subscriptions, callbacks, messaging and reentrancy. |
| references/performance.md | Frame spikes, GC, memory, profiling, UI, rendering or physics optimization. |
| references/asset-management.md | Addressables, Resources, asset loading, GUIDs and metadata. |
| references/assembly-definitions.md | asmdefs, reusable packages, compilation dependencies and test assemblies. |
| references/editor-tooling.md | Inspectors, property drawers, importers, asset/scene editing and automation. |
| references/platform-compatibility.md | IL2CPP, AOT, stripping, mobile lifecycle, platform APIs and SDK builds. |
| references/testing.md | Test design, Editor batch mode, CI and verification evidence. |

## Task procedure

1. Establish the Unity version and project conventions; choose relevant references.
2. Identify affected runtime ownership, serialized contracts, assemblies and target platforms.
3. Implement the smallest compatible solution, preserving existing asset references and behavior outside scope.
4. Add appropriate Edit Mode, Play Mode or device-level verification for the affected behavior.
5. Inspect the diff, including metadata, scenes, prefabs, package manifests and settings. Apply code-review and repository quality gates.
6. Report actual Unity validation results and explicitly identify unverified Editor, asset or player behavior.

## Unity completion checks

Apply only relevant checks: correct API/version compatibility; lifecycle and resource ownership; serialization integrity; runtime/editor separation; platform compatibility; targeted tests; no unrelated asset churn. Escalate missing mandatory checks through repository policy rather than treating static inspection as equivalent to execution.

## Documentation

Use documentation matching the installed Editor and package versions. Start with https://docs.unity3d.com/Manual/ and https://docs.unity3d.com/ScriptReference/; for packages, consult installed package documentation or https://docs.unity3d.com/Packages/.
