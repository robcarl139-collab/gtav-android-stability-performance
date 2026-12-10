# Native resolution failure — reverse-engineering notes

Date: 2026-12-10  
Target: Samsung Galaxy A52s SM-A528B / Android 14 / Adreno 642L  
Binaries: GTA VOTM 1.61.1 perf3 vs GTA V 1.73.0 Hybrid

## Confirmed crash path

The crash report identifies:

- `InvalidNative(rage::scrThread::Info&)+16` at `libgtav.so + 0x2e7be30`
- `rage::scrThread::Run(int)+3320` at `+0x2e7b2a0`
- `GtaThread::Update(int)+400` at `+0x18249a0`
- `rage::scrThread::UpdateAll(int)+200` at `+0x2e7bf2c`
- `CTheScripts::Process()+6400` at `+0x182ac18`
- `CGame::InitSession(int, bool)+360` at `+0x06fa218`

Fatal message:

```
Fatal Error: Attempted to execute missing NATIVE function.
You should have seen errors when this script was loaded.
```

The fault is a deliberate `SIGTRAP` from the game's missing-native handler, not a random Vulkan access violation.

## Key static-analysis finding

The 1.73.0 `rage::scrProgram::scrProgram(rage::datResource&)` constructor is at `0x2e78840`. Its native-binding loop contains the following logic:

1. It reads each script-native hash from the program's native table (`[program + 0x40]`).
2. It selects a registry bucket using the low byte of the 64-bit hash (`hash & 0xff`).
3. It searches the registered command chain and compares the full hash.
4. If no matching registered command is found, it selects the `InvalidNative` function pointer.
5. It writes that pointer into the program's native dispatch table.

Relevant 1.73.0 instructions:

| Address | Operation | Meaning |
|---|---|---|
| `0x2e78fb8` | `adr x10, InvalidNative` | Prepare missing-native fallback |
| `0x2e78fe4` | `ldr x12, [x11, x8, lsl #3]` | Read script native hash |
| `0x2e78fec` | `ldr x13, [x9, x13, lsl #3]` | Select registry bucket |
| `0x2e79068` | `mov x12, xzr` | Mark lookup as unresolved |
| `0x2e78fc8` | `csel x12, x10, x12, eq` | Choose `InvalidNative` on miss |
| `0x2e78fcc` | `str x12, [x11, x8, lsl #3]` | Store selected handler |

During script execution, `rage::scrThread::Run(int)` loads a handler from the program's native table and calls it indirectly. In the crashing 1.73.0 build, the relevant call is `blr x8` at `0x2e7b2a0`. That call reaches `InvalidNative`, which terminates the process.

**This establishes the immediate mechanism:** at least one native hash requested by a loaded script has no matching registered handler in the 1.73.0 runtime registry. The crash report does not reveal the hash value or script name yet.

## APK comparison results

All three APKs were inspected locally:

- `game_android_final.apk` — 1.73.0 source APK
- `GtaVOTM-v4-perf3.apk` — 1.61.1 perf3 APK
- `GTA_V_Hybrid_1.73_Perf3_FIXED.apk` — experimental hybrid

The hybrid and 1.73.0 source APK have the same 282 ZIP entries. Their payload differences are limited to:

- `AndroidManifest.xml`
- `META-INF/MANIFEST.MF`
- APK signing files (`.RSA` / `.SF`)
- `assets/touch/atlas.bin`

The hybrid's `lib/arm64-v8a/libgtav.so` is byte-identical to the 1.73.0 source library. Therefore, the hybrid packaging operation did not alter the native code responsible for this crash.

The APKs do not contain `.rpf` or `.ysc` game data; those files are supplied externally by the installed game-data set. The version and integrity of that external data remain unverified.

## Native wrapper comparison

ELF symbol-table comparison:

| Metric | 1.61.1 perf3 | 1.73.0 |
|---|---:|---:|
| `scrWrapped_*::Call` wrapper symbols | 6,439 | 6,643 |
| Shared wrapper names | 6,439 | 6,439 |
| Present only in 1.61.1 | 0 | — |
| Present only in 1.73.0 | — | 204 |

The 204 additional 1.73.0 wrappers are mostly build-3889-era command additions. The old wrapper names are all present in the newer binary. This does **not** prove that every hash used by the external scripts is registered: the native hash itself must still be resolved.

The `scrCommandHash::Insert` implementation was inspected at:

- 1.61.1: `0x2e5dcc4`
- 1.73.0: `0x2e7bfb8`

Both show the same broad hash-bucket/chain insertion structure. The `scrProgram` constructors are both 2,592 bytes and show the same broad resource-fixup and native-binding flow. The relevant addresses differ because the binaries are different builds.

## Working hypothesis

The immediate failure is an unresolved script-native hash. The most important unknown is the source of the script program/data being loaded:

- The 1.73.0 APK contains the newer native registry.
- The game data is external to the APK.
- The exact external `.rpf` / `.ysc` build has not yet been verified.
- The crash happens while `CGame::InitSession` is processing script threads.

A mismatched, incomplete, or damaged external script/data set is a plausible cause, but it is **not yet proven**. Another possibility is that the 1.73.0 binary itself omits a native expected by one of its own scripts.

## Next experiment — do not change drivers

Keep the GPU driver fixed during this investigation. The R18 driver is the stability control; the custom A6xx driver is a separate performance variable.

1. Inventory the external game-data directories for both package IDs.
2. Record exact names, sizes and timestamps of RPF/script files; do not delete or overwrite them.
3. Confirm which data set is used by the 1.73.0 app and whether it came from 1.61.1.
4. Capture a clean log from the 1.73.0 run and inspect any script/native registration warnings before the crash.
5. If the data set is confirmed compatible and the missing hash remains unknown, instrument the native-binding miss path to log the 64-bit hash before it is replaced with `InvalidNative`.

## Confidence labels

- **Confirmed:** crash enters `InvalidNative` through the script VM's native dispatch.
- **Confirmed:** the constructor maps an unresolved script-native hash to `InvalidNative`.
- **Confirmed:** the hybrid retains the exact 1.73.0 `libgtav.so`.
- **Confirmed:** 1.73.0 has 204 additional wrapper symbols and no removed 1.61.1 wrapper names.
- **Unconfirmed:** external game-data version mismatch is the cause.
- **Unknown:** exact missing native hash and script name.


## Additional artifact fingerprints

| Artifact | Build stamp | `libgtav.so` SHA-256 |
|---|---:|---|
| 1.61.1 perf3 | `1795376864` | `22bc703f46a79e95deb1e615296c747fcefa5e059a2030374b8af4c457fb144f` |
| 1.73.0 source | `1796633364` | `d033400197c52d7baeafadea0097baca63786a44cd313a0068d7fda54b9ef5bf` |
| 1.73.0 hybrid | `1796633364` | Same as 1.73.0 source |

The two APKs contain no `.rpf`, `.ysc`, `.awc`, `.ydr` or `.ytd` game-data files. Their game-data files must come from external storage or another installed data package. This makes the on-device data inventory the next required check.
