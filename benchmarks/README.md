# ScunnerShooter native benchmark v1 — heavy workload specification
Status: design only; no runnable harness or APK yet.

## Purpose
Find the sustainable device performance ceiling, not a flattering peak FPS. Use identical deterministic fictional scenes for Godot Mobile and Compatibility builds. Keep artificial overload separate from game requirements. No real location geometry needed.

## Independent sweeps
All requested object/triangle counts are authored workload targets, NOT guaranteed visible/submitted values. Record actual counters, culling, batches and render resolution.
| Test | Workload steps |
|---|---|
| Geometry | 250k / 500k / 1M / 2M / 3M authored visible triangle targets; same material and scene framing |
| Object submission | 250 / 500 / 1000 / 2000 / 4000 individual instances; repeat with spatially bounded MultiMesh batches |
| Pixel/shader load | 540p / 720p / 900p / 1080p internal render heights, aspect preserved; simple opaque vs normal mapped vs wet-surface shader |
| Lighting | Baked/static baseline; 1 / 2 / 4 shadowed light test, if renderer supports it |
| Skinned characters | 8 / 16 / 32 / 48 / 64 animated fictional entities; compare shared animation vs independent |
| Physics | 25 / 50 / 100 / 200 / 300 active rigid bodies; repeat with sleeping and pools |
| Particles | 500 / 1000 / 2500 / 5000 visible particles, with controlled overdraw |
| Streaming | Repeat synthetic chunk/interior load/unload; compare synchronous and threaded load; log attachment spikes |
| Texture/memory | Incremental bounded 32 MiB steps, up to 128 MiB extra CPU buffers and up to 128 MiB extra texture source data; never assume texture source size equals resident GPU memory. Opt-in only. No deliberate OOM. Stop on memory pressure or 800 MiB PSS if measured; if pressure unavailable, default to modest fixed budgets. Free allocations between tests. |

## Mixed scenarios
Low: 250k triangle target, 250 independent instances, 8 animated NPC proxies, 25 physics bodies, 500 particles.
Balanced: 500k triangle target, 500 instances, 16 NPC proxies, 50 bodies, 1000 particles, periodic streamed assets.
High: 1M triangle target, 1000 instances, 32 NPC proxies, 100 bodies, 2500 particles.
Overload: 2M–3M triangle target, up to 4000 instances, 64 NPC proxies, 300 bodies, 5000 particles. Escalate progressively; never force a failing device to continue. Overload is diagnostic, not a required game workload.
Use generic procedural architecture; fixed camera trajectory, seeded placement and recorded configuration. A separate realistic game proxy should use texture atlases, LOD, batching, static lighting, simplified collisions and realistic object counts. Do not assume synthetic FPS predicts actual gameplay FPS.

## Protocol
- Quick calibration: warm each new configuration 5 s then measure 20–30 s; avoid mixing loading with steady-state samples. Sweep independent bottlenecks, increasing until threshold. Cap per-stage duration and allow cancel at all times.
- Sustained pass: 60 s warmup, 20 min at highest practical balanced setting, compare first and last five minutes. Separate optional overload run; do not combine memory pressure with maximum stress by default.
- Run both renderer APKs at matched settings. Distinguish capped gameplay pacing (30/60) from optional uncapped throughput; report vsync and display refresh. Test app background/resume and low-memory recovery separately.
- Stop escalating at persistent >66.7 ms p95, severe thermal status, Android low-memory signal, crashes, or user cancellation. If platform signals unavailable, mark unknown and keep stress runs short. Do not bypass Android thermal protections.
- Store JSON in app-local storage and offer Android share/export without account or USB requirement.
- Report frame time p50/p95/p99, average FPS, fractions above 16.7/33.3/50/100 ms, worst frame, draw calls, rendered primitives, physics counters, peak process PSS when available, engine allocations separately, thermal status, chunk load/attach durations, shader first-use stalls and dropped stages. Mark unavailable fields null. Do not claim engine allocation is process PSS or triangle estimates are actual GPU work.
- Include renderer/engine version, build commit, resolution, seed, hardware/OS, refresh/VSync, duration, test settings, and completion reason. Avoid collecting serial numbers or personal data.

## Acceptance
Provisional sustainable 30 FPS gate: p95 <= 33.3 ms (report frame-pacing jitter separately), no crashes or unbounded memory growth, target PSS <= 800 MiB. Stretch 60 FPS: p95 <= 16.7 ms. Use actual measured sustained results to set game content budgets; retain safety margin for real gameplay. No hardware validation yet.
## References
https://docs.godotengine.org/en/stable/tutorials/performance/using_multimesh.html
https://docs.godotengine.org/en/stable/classes/class_renderingserver.html
https://docs.godotengine.org/en/stable/classes/class_performance.html
https://developer.android.com/games/optimize/memory-monitoring
