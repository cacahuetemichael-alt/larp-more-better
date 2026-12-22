# LMScenova-Larp RX 570 improvement port

## Goal

This is a source-to-source port of the complete LMScenova-Larp RX580/Polaris modification set onto the latest LARP More Better codebase. It is not a request to redesign LMScenova, invent a different compatibility layer, or independently optimize image quality/FPS.

The authoritative reference is the user's original `larp-rx580.patch` (35 changed files) plus the separate `vkd3d-proton-rx580.patch`. The task is to reproduce the same functional changes on the newer LARP More Better revision, adapting only the hunks whose surrounding code or APIs have changed. Keep unrelated newer LARP code intact. The result should behave like the LMScenova port, but run on the newer LARP More Better base.

## Verified baseline

- The newer tree already has a compute-based path for a narrow case: zero-geometry-shader rectangle draws, including `RectMode::ExpandTriangles` and `RectMode::MeshShader`, in `crates/larp-gpu/src/indirect.rs`.
- That rectangle path is not a general mesh-shader fallback.
- `crates/larp-gpu/src/host.rs` detects native mesh-shader support from D3D12 OPTIONS7 / shader model support.
- `crates/larp-gpu/src/pipeline/host.rs` currently refuses a title mesh pipeline when `host()?.mesh_shaders()` is false. Native mesh pipelines are otherwise built through `mesh_pipeline(...)`.
- The current shader emitter already has substantial mesh-specific lowering, mesh output/count handling, and `LARP_MESH_EXACT` machinery. The old patch was written against a different revision, so its hunks must not be applied mechanically.
- The original patch is broader than mesh emulation: it also changes runtime hooks/settings, draw scheduling, indirect dispatch splitting, ambient-light fallback, five replacement compute shaders, Wave32-on-Wave64 support, and related host/resource/barrier code. Those features are part of the port inventory, not optional extras.
- The old Polaris patch adds a separate mesh-output block layout, a compute lowering mode, and a generated vertex shader that pulls mesh outputs from a UAV. It also adds pipeline orchestration to dispatch compute groups and draw the generated triangles.

## Porting rules

1. Use the original LMScenova patch as the source of truth for intended behavior, not as code to apply blindly.
2. Inventory every changed file and feature in both patches; classify it as directly applicable, already present upstream, or requiring an API/architecture adaptation.
3. Port the complete behavior in small commits, including hooks, runtime/draw integration, shader replacements, Polaris workarounds, and the separate VKD3D compatibility changes where the packaged VKD3D version permits.
4. Preserve newer LARP More Better functionality outside the port. Do not silently drop a legacy patch feature just because its old hunk no longer applies.
5. Keep the native mesh path and non-AMD paths unchanged unless the original patch explicitly changes them.
6. Do not claim a successful build or RX 570 test until those have actually been run.

## Technical strategy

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

### Stage 3 — remaining Polaris-specific changes

Port and verify the original patch's ambient-light fallback, Wave32-on-Wave64 shader support, five replacement compute shaders, runtime settings/hooks, and resource/barrier/indirect changes. Check each against newer LARP equivalents before copying it.

### Stage 4 — optional VKD3D-Proton compatibility

The separate `vkd3d-proton-rx580.patch` targets VKD3D-Proton 3.2 and changes files under `libs/vkd3d/`. The current LARP More Better repository is a native Windows D3D12 runtime and contains no VKD3D-Proton source tree or submodule. Therefore that patch is not part of the Windows LARP port and cannot be applied to this repository. Keep it as a separate optional compatibility port only if a VKD3D-Proton-based build is later identified.

## Compatibility and safety constraints

- Gate Polaris-specific behavior by AMD/host capability; do not change NVIDIA or native mesh-shader behavior.
- Do not weaken PSO blob scoping or shader-cache identity rules.
- Register every new shader-emitter source in the translator source-digest machinery; otherwise stale shader translations could be reused.
- Keep the change split into reviewable commits. Do not copy the full legacy patch as one mega-change.
- Do not claim a successful build or RX 570 test until those have actually been run.

## Current status

Implemented on the working branch (not yet compiled or hardware-tested):

- Added `MeshLayout`, the reserved output UAV slot, the culled-primitive marker, and unit tests for the per-group block arithmetic.
- Added an unwind-safe `with_mesh_as_compute` translation mode.
- Added compute-form lowering for mesh shaders: primitive slots are initialized as culled, vertex/primitive exports are written to the output UAV, triangle indices are packed, and split dispatches account for `USER_GROUP_BASE`.
- Added `mesh_pull.rs`, which derives the block layout from PSV0 and generates a vertex-pull shader for the mesh output, with a pixel-link validation helper.
- Registered the new source in `crates/larp-shader/build.rs` so translator cache digests include it.
- Added a per-shader in-memory compute translation cache in `crates/larp-gpu/src/pipeline.rs`.

Not implemented yet:

- The host pipeline still refuses mesh shaders when native mesh support is absent.
- The compute and pull-vertex shaders are not yet assembled into a D3D12 pipeline.
- The output UAV allocation, mesh dispatch, barriers, and follow-up draw are not wired into draw recording.
- The VKD3D-Proton 3.2 Polaris compatibility patch remains a separate port.

The next implementation step is Stage 2: pipeline creation and draw recording. Do not treat this branch as runnable until the pipeline and draw path are complete and the project has been built and tested.
