# Unity serialization and compatibility

## Inspector contracts
Prefer private [SerializeField] fields with controlled runtime access. Unity serializes supported fields, not arbitrary properties or object graphs. Verify supported field types and attributes for the actual Editor version. Do not assume dictionaries, multidimensional arrays or arbitrary generic containers serialize automatically. Use explicit serialized representations or an established serializer where appropriate.

Use [Serializable] for supported custom serializable types. Inline serialization of managed objects and [SerializeReference] have different reference identity, null and polymorphism behavior. Use SerializeReference only when its semantics are required; evaluate type migration and Inspector support. UnityEngine.Object references are serialized differently from inline managed values.

## Migrations
Before modifying serialized fields or types, inspect affected prefab, scene and ScriptableObject data. Use FormerlySerializedAs for compatible field renames; it is not a general type conversion mechanism. For class/namespace/assembly moves evaluate MovedFrom support and explicit migration needs. Preserve the script's .meta GUID when moving a script. Do not assume an unchanged GUID alone resolves every type migration.

For incompatible changes, provide a targeted migration with representative fixtures, backup/version-control recovery and validation. Preserve prefab overrides and references. Do not bulk reserialize the project without authorization. Never invent file IDs or GUIDs to repair unknown references.

## Runtime and save data
Distinguish asset serialization from external save/network formats. Use explicit versioned save DTOs where compatibility matters, validate untrusted data and migrate old versions deliberately. Do not persist scene instance IDs as stable identifiers. Keep configuration assets separate from mutable per-user state. Avoid modifying shared ScriptableObject assets as a side effect of gameplay.

OnValidate and serialization callbacks may run outside ordinary runtime lifecycle and sometimes off the main thread. Limit them to safe data validation/transformation; defer engine operations to a supported main-thread context. Avoid expensive asset writes or recursive validation.

## Verification
Load representative old and new assets, inspect missing scripts and references, verify prefab overrides and round-trip data where appropriate. Test save migration and corrupt input when affected. Report unverified serialized assets when Editor validation is unavailable.
