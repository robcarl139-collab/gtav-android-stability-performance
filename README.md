# GTA V Android — Stability & Performance

Experimental notes for the **GTA V Android hybrid build**. The objective is maximum FPS without sacrificing stability on Adreno 6xx devices.

> **Status: EXPERIMENTAL — NOT A STABLE RELEASE.** The latest hybrid APK was tested, but the recorded run ended in a native crash. Do not treat the filename suffix `FIXED` as proof that the crash is resolved.

## Current build under investigation

| Field | Value |
|---|---|
| Local candidate | `GTA_V_Hybrid_1.73_Perf3_FIXED.apk` |
| Package | `com.gtav.hybrid` |
| Size | 81,684,927 bytes |
| Native ABI present | `arm64-v8a` |
| Intended hybrid | 1.73.0 engine / Java / Vulkan path with the 1.61.1 perf3 base |
| Manifest label | `GtaVOTM 1.61.1 (perf3)` (inherited label; not a reliable hybrid-version identifier) |
| SHA-256 | `a303f585b7c8b073ed9811a195bab3dc95d98e6db54081616dadc953e35f7451` |

The APK is **not attached to this repository as a downloadable release asset**. This repository currently contains project notes and verification data, not a redistributed game APK.

## Test device

- Samsung Galaxy A52s 5G — SM-A528B (a52sxq)
- Android 14 / API 34
- Qualcomm SM7325 platform; Adreno 642L

## Current findings

1. The custom `Turnip-A6xx-Otimizado.1` driver was discovered and loaded by the Vulkan path. The log reports **182 of 182 Vulkan entry points**.
2. That confirms driver loading, **not** successful gameplay or stability.
3. The recorded test then stopped with `SIGTRAP` and: `Fatal Error: Attempted to execute missing NATIVE function.`
4. The crash points to a missing native/game-script binding; it is not evidence that Vulkan initialization itself failed.
5. User-reported baseline: GTA VOTM 1.61.1 perf3 with Turnip R18 is stable. The custom A6xx build can produce more FPS but has crashed. These are user test observations, not universal compatibility claims.

See:
- [Native-resolution reverse engineering](docs/RE_NATIVE_RESOLUTION.md)
- [Device game-data inventory](docs/DEVICE_DATA_INVENTORY.md)
- [Test results](docs/TEST_RESULTS.md)
- [Turnip driver comparison](docs/DRIVER_MATRIX.md)
- [SHA-256 checksums](SHA256SUMS.txt)

## Next engineering priorities

1. Reproduce the native-function failure with a clean, controlled test.
2. Compare the 1.73.0 hybrid against the known-stable 1.61.1 perf3 baseline.
3. Keep the R18 driver as the stability control while testing the custom A6xx driver separately.
4. Record FPS, frame-time, GPU load, temperature and crash outcome under identical settings.
5. Only call a build stable after repeated launches and sustained gameplay tests.

## Distribution and rights

This repository does not include GTA game data, original game assets, the supplied APKs, or proprietary signing material. Use only files you are legally entitled to use. No rights to GTA V, third-party ports, or third-party drivers are claimed or granted here. The project notes do not relicense third-party components.

## Repository status

Documentation and test metadata only. A binary release is not published here yet.
