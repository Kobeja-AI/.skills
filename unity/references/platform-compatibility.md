# Unity platform compatibility

Determine actual target platforms, minimum OS, scripting backend, architecture, graphics APIs, managed stripping level and SDK versions from repository settings. Do not assume Editor/Mono behavior matches IL2CPP or a device player.

## AOT and stripping
IL2CPP uses ahead-of-time compilation; runtime code generation and some reflection-driven generic usage may not work as on JIT runtimes. Inspect serializer, DI and SDK requirements. Preserve types/members through narrowly scoped supported attributes or link.xml only when necessary; do not disable stripping globally to hide a problem. Ensure required generic instantiations are available. Test an actual target build for reflection-heavy paths.

## Mobile and other platforms
Account for application pause/resume, focus changes, low-memory notifications and termination without orderly shutdown. Persist critical state at appropriate checkpoints, not only OnApplicationQuit. Handle connectivity changes and offline operation according to feature requirements. Use safe-area and input conventions already in the project. Respect platform permissions, privacy disclosures and native SDK initialization order; do not modify signing, entitlements or production SDK settings without authorization.

Use Application.persistentDataPath or the project abstraction for writable data; do not assume ordinary file access to StreamingAssets on every platform. Platform-specific APIs, native plugins and threading support vary; isolate platform-specific code with existing compilation boundaries and test fallback paths. WebGL and other constrained platforms require particular care with threading and synchronous waits.

## Build verification
Inspect plugin import settings, native architecture compatibility, package requirements and build logs. Verify relevant player builds, installation and device behavior; use development builds for diagnosis and production-like settings for compatibility/performance confirmation. Do not expose signing credentials or use production endpoints in tests without permission. Report missing platform modules, licenses, devices or SDKs as blockers rather than claiming compatibility.
