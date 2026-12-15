# Provisional device budget (not measured)
Target class: Android, 4 GB RAM, Mali-G57 MC2 / Dimensity 6100+ class.
Default 30 fps (33.3 ms frame interval); 60 fps (16.7 ms) stretch only. Initial internal render heights 480/600/720 pixels with native-resolution UI. Aim for process PSS 600–800 MB, including assets; initial installed size <=1 GB. No guarantees until device tested.
Benchmark scene ladder: 50/100/200/400 visible synthetic props; 0/4/8/12/16 fictional NPCs; single vs layered weather; interior transition; vehicle; repeated saves. Sweep one variable at a time before mixed test.
Track p50/p95/p99 frame times, stutters, CPU/GPU where available, draw calls, triangles, PSS, peak memory, cold start, thermal status and loading spikes. Provisional gate: p95 <= 33.3 ms after 20 minutes at balanced settings, no crash or unbounded memory growth; log actual device/OS/renderer/commit and test conditions.
Reduce shadows, render scale, particles, distant detail and AI update frequency in measured order; use hysteresis. Do not reduce input/UI responsiveness. Compare cold and sustained runs.
