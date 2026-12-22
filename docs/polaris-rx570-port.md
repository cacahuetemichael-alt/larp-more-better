# RX 570 / Polaris mesh-shader emulation port

## Goal

Carry the LMScenova-Larp RX580/Polaris compatibility work into this newer LARP More Better tree, keeping the newer engine as the base. The first target is general title-provided mesh shaders on Polaris (RX 570/580), not the separate zero-GS rectangle optimization.

## Verified baseline

- The newer tree already has a compute-based path for a narrow case: zero-geometry-shader rectangle draws, including `RectMode::ExpandTriangles` and `RectMode::MeshShader`, in `crates/larp-gpu/src/indirect.rs`.
- That rectangle path is not a general mesh-shader fallback.
- `crates/larp-gpu/src/host.rs` detects native mesh-shader support from D3D12 OPTIONS7 / shader model support.
- `crates/larp-gpu/src/pipeline/host.rs` currently refuses a title mesh pipeline when `host()?.mesh_shaders()` is false. Native mesh pipelines are otherwise built through `mesh_pipeline(...)`.
- The current shader emitter already has substantial mesh-specific lowering, mesh output/count handling, and `LARP_MESH_EXACT` machinery. The old patch was written against a different revision, so its hunks must not be applied mechanically.
- The old Polaris patch adds a separate mesh-output block layout, a compute lowering mode, and a generated vertex shader that pulls mesh outputs from a UAV. It also adds pipeline orchestration to dispatch compute groups and draw the generated triangles.

## Port strategy

### Stage 1 — shader-side emulation

1. Introduce an unwind-safe, thread-local lowering mode for translating a mesh program as compute.
2. In that mode, preserve the mesh program's thread/group semantics while replacing mesh exports:
   - initialize each primitive slot as culled;
   - write packed triangle indices;
   - write per-vertex and per-primitive output records to a per-group UAV block;
   - add the group-base root value to mesh group-ID reads when dispatch is split into chunks.
3. Add a validated mesh-output block layout derived from the DXBC PSV/signature data.
4. Generate a vertex-pull shader that reads the block and exposes the correct vertex/pixel linkage, including culled-primitive handling.
5. Add focused tests for layout arithmetic, index packing, culling, signature linkage, and group-base addressing.

### Stage 2 — pipeline orchestration

1. Cache the additional compute-form translation separately from the native mesh translation.
2. On hosts without native mesh shaders only, build a compute PSO plus a vertex/pixel graphics PSO.
3. Preserve the mesh stage's root parameter indices and descriptors in the compute root signature so existing title bindings remain valid.
4. Allocate/resize the output UAV safely, dispatch mesh groups in bounded chunks, then draw `3 * primitive_count` vertices with one instance per group.
5. Keep the existing native mesh path unchanged for GPUs that support it. Keep the existing rectangle-specific path separate.

### Stage 3 — Polaris Vulkan compatibility

The separate `vkd3d-proton-rx580.patch` targets VKD3D-Proton 3.2. It must be ported and validated against the exact VKD3D-Proton version packaged with this LARP build; it should not be mixed into the LARP shader/pipeline change.

## Compatibility and safety constraints

- Gate Polaris-specific behavior by AMD/host capability; do not change NVIDIA or native mesh-shader behavior.
- Do not weaken PSO blob scoping or shader-cache identity rules.
- Register every new shader-emitter source in the translator source-digest machinery; otherwise stale shader translations could be reused.
- Keep the change split into reviewable commits. Do not copy the full legacy patch as one mega-change.
- Do not claim a successful build or RX 570 test until those have actually been run.

## Current status

This document records the verified baseline and port plan. No runtime code has been changed yet. The next implementation step is Stage 1, beginning with the current emitter's mesh prologue, mesh exports, and group-ID handling.
