# Unity performance and memory

## Measure before changing
Establish the target device, frame rate, workload and baseline. A 60 FPS target corresponds to approximately 16.7 ms per frame, 30 FPS to 33.3 ms; CPU and GPU budgets depend on pipeline and concurrency. Profile representative player builds, not only the Editor. Use Unity Profiler, ProfilerMarker, Memory Profiler and Frame Debugger when available; avoid treating Deep Profile overhead as normal runtime cost. Compare like-for-like scenes, quality settings, device thermal state and build configuration.

## CPU and allocation costs
Inspect Update/FixedUpdate, UI refresh, physics queries, simulation and callback hot paths. Avoid repeated scene searches and unnecessary per-frame work. Cache stable component references where useful and invalidate caches when ownership changes. Assess closures, boxing, LINQ, temporary collections, string formatting and allocations in hot paths; do not ban them in cold paths. Reuse buffers where safe and bound their capacity. Avoid pooling trivial objects without evidence; pool expensive frequently created objects when lifecycle complexity is justified.

Use appropriate physics layers, query frequency and fixed timestep. For nonallocating query APIs, handle buffer saturation explicitly; silently dropping hits can change gameplay. Do not change physics timestep or global settings without evaluating correctness and authorization.

## Rendering and UI
Distinguish CPU-bound, GPU-bound and memory-bound symptoms. Inspect batches, shader variants, overdraw, fill rate, lighting and texture/mesh memory. UI optimizations should address actual layout/canvas rebuilds, unnecessary raycast targets or repeated updates. Do not split every canvas or change batching strategy without measurement. Consider mobile bandwidth, resolution and thermal throttling.

## Memory and assets
Measure managed and native allocations separately. A managed reference becoming unreachable does not immediately free every native resource. Track texture/mesh/audio residency, loaded scenes, Addressables handles and pooled instances. Release owned native resources correctly; avoid routine forced garbage collection or unloading as a substitute for ownership. Compare snapshots across repeated feature entry/exit to detect retention.

## Advanced optimization
Use Jobs/Burst/ECS, native collections or unsafe code only for a justified workload and compatible platform. Define ownership of NativeContainers, dependencies and disposal; avoid races and main-thread stalls from premature job completion. Preserve readable reference behavior and regression tests. Report measured before/after results, or label improvements as hypotheses if profiling is unavailable.
