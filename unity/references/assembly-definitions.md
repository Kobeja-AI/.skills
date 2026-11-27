# Unity assembly definitions and packages

## Boundaries
Inspect existing .asmdef and .asmref files before moving scripts. Use assemblies for meaningful module, platform, editor or test boundaries; do not create an assembly for every small feature. Unity's predefined assemblies and custom assemblies have specific reference rules: custom assemblies cannot depend on types compiled only into predefined Assembly-CSharp. Preserve dependency direction and avoid cycles.

Keep UnityEditor references in editor-only assemblies or correctly isolated conditional code. A folder named Editor inside a custom assembly hierarchy is not by itself a reliable substitute for explicit editor assembly configuration; verify actual compilation boundaries. Use include/exclude platforms, define constraints and version defines when justified. Verify referenced assemblies and package dependencies exist for supported versions.

## Changes
Prefer consistent reference style (GUID or name) with the existing repository. Preserve .asmdef metadata and evaluate assembly-name changes for serialized types, reflection and managed stripping. Do not casually change autoReferenced, overrideReferences or unsafe-code settings. Separate runtime, editor and test dependencies so test frameworks do not leak into player assemblies.

For reusable UPM packages, maintain package.json dependencies, Runtime/Editor/Tests organization where appropriate, public API compatibility and supported Unity versions. Avoid references to consumer-specific assemblies. Verify packages from a clean consumer project when practical. Do not edit PackageCache; change maintained source or use an authorized embedded/forked package.

## Verification
Compile in the actual Unity Editor and relevant target configuration. Check assembly graph, package resolution, editor/runtime separation and test discovery. For player-affecting changes, build the relevant target where possible. A generated IDE project build is not equivalent to Unity's compilation pipeline.
