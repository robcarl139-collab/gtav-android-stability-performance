# Test results — 2026-12-10

## Device and build

- Device: Samsung SM-A528B (Galaxy A52s 5G, codename a52sxq)
- Android: 14 / API 34
- Platform: Qualcomm SM7325 / Adreno 642L
- APK tested: `GTA_V_Hybrid_1.73_Perf3_FIXED.apk`
- Package observed at runtime: `com.gtav.hybrid`

## Observed sequence

1. The game process started and loaded `libgtav.so`.
2. The custom driver path was selected:
   `Turnip-A6xx-Otimizado.1-Vulkan_1.4`.
3. The Vulkan loader reported:
   `vulkan.adreno.so ... (182 of 182 entry points)`.
4. The game later aborted with:
   `Fatal Error: Attempted to execute missing NATIVE function. You should have seen errors when this script was loaded.`
5. Android reported `SIGTRAP` / `TRAP_BRKPT`.

## Interpretation

- **Driver loading: passed.** The app found the custom driver and resolved the logged Vulkan entry points.
- **Game runtime: failed.** The process terminated because a native function expected by the game/script layer was missing.
- **Stable gameplay: not demonstrated.** No successful sustained gameplay result is established by this crash log.
- The failure must not be reported as a Turnip driver initialization failure without further evidence.

## What is not measured

This run does not provide a valid FPS benchmark, frame-time distribution, sustained thermal result, or long-session stability result. Those values remain **not measured**.

## Next reproducible test

Run the same scene and settings for each configuration:

| Test | Game build | Driver | Purpose |
|---|---|---|---|
| A | 1.61.1 perf3 | Turnip R18 | Stability control (user-reported stable baseline) |
| B | 1.61.1 perf3 | Custom A6xx optimized | Isolate driver impact |
| C | 1.73.0 hybrid | Turnip R18 | Isolate hybrid/game-version impact |
| D | 1.73.0 hybrid | Custom A6xx optimized | Full experimental combination |

For every run, record launch success, time to crash, average FPS, 1% low FPS, frame-time graph, GPU/skin temperature and whether the same scene was used. Change only one variable at a time.

## Evidence

The raw crash log is retained locally by the tester and is not copied into this public repository because device logs can contain personal/device-specific information.
