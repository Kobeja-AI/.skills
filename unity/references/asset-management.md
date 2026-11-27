# Unity asset management

## Identity and metadata
Assets and their .meta files form a coupled source-controlled unit. Preserve GUIDs on moves and renames, including folder metadata when relevant. Prefer AssetDatabase.MoveAsset in Editor tooling. If moving files directly, move corresponding metadata and let the correct Editor import changes. Do not regenerate existing metadata, invent references, hand-edit Library databases or commit unrelated reimports. For new assets without generated metadata, use Unity import and verify generated .meta files before a completed commit; do not fabricate metadata solely to pass a gate.

## Ownership
Establish who owns each asset, instantiated object and loading operation. Scene references, Resources, Addressables and AssetBundles have different lifetime mechanisms. Use the project's existing mechanism. Keep caches bounded and define invalidation and release at feature or scene teardown. Do not destroy shared assets from a consumer. Release owned instances and native resources with their supported APIs.

## Addressables (when installed)
Retain handles for operations the caller owns. Balance successful loads and acquired references with the appropriate release; account for failure paths according to the installed package's API. For InstantiateAsync use the appropriate ReleaseInstance path; for manually instantiated clones from a loaded prefab, destroy clones and retain the prefab load handle until dependent instances are no longer needed. Do not release the same ownership twice or use a released handle. Releasing an operation is not necessarily cancellation of underlying loading; handle late completion safely.

Check operation status before using results. Share in-flight loads only with explicit ownership/ref-count semantics. Avoid synchronous WaitForCompletion where it can stall or deadlock, particularly remote downloads, scene loading and unsupported platforms. Do not assume all platforms support the same await/task interfaces.

For remote catalogs and bundles, verify version compatibility, cache behavior, offline failure paths and update strategy. Do not modify production endpoints, global groups or deployment catalogs without authorization. Test content builds separately from player builds when required.

## Other asset APIs
Resources.UnloadUnusedAssets can be expensive and is not a substitute for releasing references. AssetBundle unloading semantics differ depending on whether loaded objects are also unloaded; avoid invalidating live consumers. Use existing loading conventions rather than mixing lifetime systems casually.

## Verification
Exercise missing assets, failed loads, repeated load/release, cancellation/scene teardown and pooled instances. Inspect metadata and serialized diffs. Verify affected references in the Editor and profile retained assets when investigating leaks.
