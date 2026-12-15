# Research pass 01 — 2026-12-15
## Verified primary references
1. Godot 3D optimisation: https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html — LOD, HLOD and MultiMesh; do not assume Forward+-only features work on Mobile/Compatibility.
2. Godot renderer comparison: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html — select supported effects and compare the two candidate renderers on hardware.
3. Godot occlusion: https://docs.godotengine.org/en/stable/tutorials/3d/occlusion_culling.html — CPU rasterisation of simplified occluders; benefit is scene/view dependent. Run on/off test.
4. Android game optimisation: https://developer.android.com/games/optimize — frame pacing, tracing, memory and sustained performance.
5. Android thermal framework: https://developer.android.com/games/optimize/adpf — monitor thermal headroom/status where available; integration is optional and must be verified in the engine.
6. Poly Haven licence: https://polyhaven.com/en/license — CC0 textures, models and HDRIs; log individual asset provenance.
## Decisions
First build a synthetic representative urban scene. Establish renderer/resolution baseline, then compare batched geometry, LOD, occlusion, static lighting and compressed texture variants one at a time. Avoid expensive transparency and unnecessary dynamic lighting. Prefer modular original architecture and reusable CC0 textures.
## Open questions
Exact Godot version, renderer support on target OS, available GPU metrics, sustainable NPC budget, compressed texture support, peak memory and shader compilation stutter. All pending real hardware evidence. No assets or local geographic datasets acquired.
