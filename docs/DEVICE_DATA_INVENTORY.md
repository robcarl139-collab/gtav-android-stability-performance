# Device game-data inventory — 2026-12-10

Target device: Samsung Galaxy A52s SM-A528B, Android 14 (API 34).  
Installed app package: `com.gtav.hybrid`.

## Observed package metadata

- APK path resolved by Package Manager: `/data/app/.../com.gtav.hybrid.../base.apk`
- `versionCode=1730001`
- `minSdk=30`
- `targetSdk=36`

## Observed game-data paths

- Game data: `/sdcard/Android/data/com.gtav.hybrid`
- OBB: `/sdcard/Android/obb/com.gtav.hybrid`
- Reported directory usage: 31 GB under Android/data; 3.5 KB under OBB.

The following archive groups were observed under `files/game`:

- `android/audio/*.rpf`, including `audio_rel.rpf`, `occlusion.rpf`, `SCRIPT.rpf`, streamed vehicle/audio archives and radio archives.
- Main split archives `androida.rpf` through `androidw.rpf`.
- `common.rpf`
- `update/update.rpf`
- `update/update2.rpf`
- `android/metadata.dat`

No standalone `.ysc` files appeared in the first 100 paths returned by the inventory command. This does not establish that scripts are absent: they may be packed inside RPF archives.

## What this proves / does not prove

**Confirmed:** the installed package is versionCode 1730001 and the expected major RPF archive set is present.

**Not established:** the exact game-data build, whether every RPF is internally consistent with 1.73.0, whether any archive came from 1.61.1, or which script requests the missing native.

The 31 GB figure is the whole Android/data package directory size, not a verified sum of only the RPF archives.

## Next evidence to collect

1. Search the crash log for script-load/native registration warnings immediately before `InvalidNative`.
2. Record exact sizes and modification times for the main RPF archives and metadata file.
3. Compare these fingerprints with a known-good data set before changing or replacing any files.

No game files were modified or deleted during this inventory.


## Follow-up archive listing — 2026-12-10

A second device command recorded the following:

- Crash log repeats the same `InvalidNative(rage::scrThread::Info&)+16` failure and the same script VM call chain.
- The targeted grep did not expose a script-load warning or the missing 64-bit native hash before the abort.
- All split archives `androida.rpf` through `androidw.rpf` are present.
- `common.rpf`, `update/update.rpf`, `update/update2.rpf`, and `android/metadata.dat` are present.
- The listed main archives have filesystem modification dates on 2026-11-20, with times ranging from 01:55 to 07:57.
- Archive sizes range from tens of MB to approximately 1.7 GB.

Filesystem modification times are not build identifiers. They do not prove that these archives belong to the 1.73.0 data set or that they are mismatched. The exact archive content/build identity remains unknown.

The next diagnostic must inspect RPF headers/metadata and capture the process log around script loading. Do not replace the data set based on timestamps alone.


## RPF header and crash-log inspection — 2026-12-10

### Header bytes observed on device

The first 64 bytes were read from `android/metadata.dat`, `common.rpf`, `androida.rpf`, `update/update.rpf`, and `update/update2.rpf`.

- All four RPF archives begin with bytes `37 46 50 52` (the RPF7 magic in the file's byte order).
- `metadata.dat` begins with `00 00 00 01 4d 45 54 41` and contains the ASCII timestamp-like string `META2015-02-06T19:40:44`.
- The metadata string is not, by itself, a definitive game-version/build identifier.
- These headers show recognizable RPF signatures; they do not prove archive integrity, correct pairing with APK 1.73.0, or script compatibility.

### Crash details

Crash report identifies:

- App: `com.gtav.hybrid 1.73.0 Hybrid (1730001)`
- Build: `1796633364`
- Fatal message: `Attempted to execute missing NATIVE function. You should have seen errors when this script was loaded.`
- Native stack: `InvalidNative(rage::scrThread::Info&)` → `rage::scrThread::Run(int)` → `GtaThread::Update(int)` → `rage::scrThread::UpdateAll(int)` → `CTheScripts::Process()` → `CGame::InitSession(int, bool)`.
- Vulkan initialization logged the custom Turnip R18 A6xx driver and 182/182 entry points before the crash.
- Some Qualcomm gralloc/AHardwareBuffer warnings appeared during startup, but the fatal abort is explicitly the missing script NATIVE, not a reported Vulkan device-lost or shader failure.

### Current assessment

The immediate failure is in script execution during session initialization: a script requests a native that the running engine does not resolve. A script/native registration mismatch is a leading hypothesis, potentially involving scripts packed in the game/update archives and the 1.73.0 executable. This remains a hypothesis until the offending script/native hash and script-load warnings are captured.

Do not change the Vulkan driver or replace RPF files based on this evidence alone.

### Next diagnostic

Capture the complete startup log from process launch, including all GTAV/script-loader messages before the fatal abort, and inventory files whose names indicate scripts/logs/configuration. The prior grep was not sufficient to identify the missing native hash or offending script.


## Script-file search and startup-log capture attempt — 2026-12-10

### File search results

A recursive filename search under `/sdcard/Android/data/com.gtav.hybrid/files` for `.ysc`, `.sco`, names containing "script", `.log`, `.ini`, and `.json` returned:

- `game/android/audio/sfx/SCRIPT.rpf`
- `userdata/GameRun.log`
- `userdata/GameCrash.log`
- `userdata/GameRunPrev.log`
- Backup copies of those three logs under `userdata_backup_1796887545/`

No standalone `.ysc` or `.sco` files were returned by this search. This does not mean scripts are absent; they may be embedded in RPF archives or stored in formats not covered by the filename filter.

### Userdata directory snapshot

- `GameCrash.log`: 36 KB
- `GameRun.log`: 777 bytes
- `GameRunPrev.log`: 818 bytes
- `pc_settings.bin`: 1.0 KB
- `cache/` and `shader-cache/` directories present

### Full log capture attempt

A command that cleared logcat, force-stopped the app, launched it via `monkey`, waited 20 seconds, dumped all log buffers to `/sdcard/Download/GTA173_STARTUP_FULL.log`, and filtered relevant lines ended with a shell/tool timeout. No resulting capture contents were provided, so the full startup log is not yet available.

### Next step

Read the small `GameRun.log` and `GameRunPrev.log` files first, along with the backup copies if needed. Then capture logcat in shorter stages so the shell session does not exceed its execution timeout. Avoid changing game data or graphics drivers during diagnosis.


## Second crash reproduction and GameRun log review — 2026-12-10

### Second crash

A subsequent launch produced another crash at approximately 03:49:48:

- Fatal message: `Attempted to execute missing NATIVE function. You should have seen errors when this script was loaded.`
- Signal: `SIGTRAP` / `TRAP_BRKPT`.
- Stack again identifies `InvalidNative` → `rage::scrThread::Run` → `GtaThread::Update` → `CTheScripts::Process` → `CGame::InitSession`.
- The failure occurred about 7 seconds after the app process started.

The supplied crash log does not expose a script name, missing native hash, or preceding script-loader warning. This is a limitation of the captured log, not proof that no warning was emitted elsewhere.

### GameRun.log settings

The current `GameRun.log` reports:

- Asset set: `android`
- External arguments: `-width=1332`, `-height=600`
- `-androidFpsTarget=60`
- `-textureQuality=0`
- `-androidNoAffinity`
- It also logs `found dt1_03_carpark at slot idx 258`.

The previous and backup GameRun logs additionally contain low-graphics arguments such as `-cityDensity 0.0`, `-lodScale 0.5`, `-grassQuality 0`, `-shadowQuality 0`, `-postFX 0`, `-reflectionQuality 0`, `-SSAO 0`, `-particleQuality 0`, `-particleShadows 0`, `-tessellation 0`, `-waterQuality 0`, and `-anisotropicQualityLevel 0`. These are logged arguments, not proof that every setting was accepted by the engine.

### Graphics warnings

The crash log also contains Qualcomm gralloc/AHardwareBuffer warnings for 4x4 allocations and formats 56/59. They are recorded as concurrent startup warnings only. No evidence currently connects them causally to the missing-NATIVE abort.

### Assessment

The current evidence continues to point to a script/native resolution failure during session initialization. It does not identify the offending script or establish whether the cause is a game-data/executable mismatch, a missing native registration in the hybrid engine, or another script compatibility issue.

Do not replace RPF archives or change the Vulkan driver on the basis of this log alone. The next required evidence is a short logcat capture containing the engine's script-loader output before the fatal abort.
