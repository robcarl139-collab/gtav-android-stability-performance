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
