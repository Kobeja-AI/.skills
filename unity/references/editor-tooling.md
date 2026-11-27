# Unity Editor tooling

Use editor-only assemblies and APIs. Follow the existing tooling conventions (IMGUI or UI Toolkit) and confirm version compatibility. Custom inspectors and property drawers should support normal serialization, prefab overrides and multi-object editing where applicable.

## Editing safely
Use SerializedObject/SerializedProperty for serialized fields where appropriate; update before reading and apply modifications after editing. For direct object changes, record Undo before mutation, use appropriate Undo APIs for creation/destruction, record prefab instance modifications when required, and mark changed assets/scenes dirty using suitable APIs. Do not mark everything dirty or save unrelated assets. Avoid writing files during mere inspection or repaint.

Prefer supported AssetDatabase and PrefabUtility operations for asset moves and prefab edits. Distinguish prefab assets, instances and prefab stage context. For loaded prefab contents, save only intended changes and unload contents reliably. Use try/finally for paired operations such as StartAssetEditing/StopAssetEditing or temporary asset scopes. Avoid triggering recursive imports from import callbacks.

## Automation
Make menu commands and batch entry points explicit, scoped and repeatable. Validate paths and target objects before mutation; offer a dry run for broad operations. Obtain authorization for destructive/bulk changes. Keep generated outputs deterministic when practical, and avoid hardcoded machine-specific paths. Do not introduce automatic Editor startup actions with unexpected network or destructive side effects.

For custom inspectors, minimize expensive work in repaint and avoid allocations or repeated reflection where measured. Handle null/missing serialized properties gracefully and preserve normal Inspector behavior. Use main-thread Editor APIs in supported contexts; do not assume serialization callbacks can invoke arbitrary Editor operations.

## Verification
Test Undo/Redo, prefab overrides, multi-selection, invalid input and repeat execution when relevant. Inspect the asset diff and run Editor compilation. For batch tools, verify exit status, logs and generated outputs; do not claim success from a menu invocation alone.
