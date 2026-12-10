# Turnip A6xx driver comparison

Metadata extracted from the two supplied driver archives. The archives themselves are not stored in this repository.

## Driver packages

| Field | Turnip R18 | Custom A6xx Optimized |
|---|---|---|
| Archive | `Turnip-24.1.0.adpkg_R18.a6xx.zip` | `Turnip-A6xx-Otimizado.1 (1).zip` |
| Package name | Turnip driver v24.1.0 - R18 - fix for a6xx | Turnip-A6xx-Otimizado.1 |
| Author in metadata | KIMCHI | custom |
| Mesa version/ref | 24.1.0 package | Mesa 26.2.8 |
| Mesa commit | Not stated in package metadata | `36cc09f44f` |
| Driver version | Vulkan 1.3.280 | Vulkan 1.4 |
| Target profile | A6xx fix | A650 / A6xx |
| Optimization metadata | Compiled from source; includes patches | O3, LTO disabled |
| Overclock / voltage | Not stated | No OC / voltage |
| Minimum Android API | 27 | 30 |
| Library filename | `vulkan.ad07XX.so` | `vulkan.adreno.so` |

## What the test establishes

The custom package was loaded by the hybrid app on the SM-A528B and the Vulkan log reported 182/182 entry points. The game then crashed with a missing native-function error. That is not enough to conclude the driver is defective or fully compatible.

The R18 package is the stability control because the tester reports that 1.61.1 perf3 + R18 is stable. The custom package is the higher-performance experiment and has also produced crashes in the user's testing.

## Can these two drivers be merged?

Not by simply combining their ZIP contents. They expose different library filenames and identify different Mesa versions/build configurations. A meaningful merge would require source-level patch integration, matching dependencies and build configuration, then a fresh build and validation on the target GPU. Copying one library over the other would merely replace the active driver, not combine their optimizations.

## Recommended comparison method

- Keep R18 unchanged as the control.
- Test the custom package separately with the same game build, scene, resolution and settings.
- Compare frame-time stability and thermals, not peak FPS alone.
- Do not combine a game-version change and a driver change in the same A/B test.
