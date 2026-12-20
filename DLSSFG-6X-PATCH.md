# Magpie Experimental v0.7.1 — local DLSSFG 6x patch

This tree is a modified copy of [SAOG0721/Magpie](https://github.com/SAOG0721/Magpie)
(`v0.7.1-experimental`, GPLv3). It raises the application-side DLSS Frame
Generation ceiling from 4x to 6x at the user's request.

Changes compared with upstream:

- `src/Magpie.Core/include/DlssgSm86Policy.h`: max generated-frame ceiling 5
  (6x); requested multiplier clamp raised to 2..6.
- `src/DlssgSm86/native.ini`, `src/DlssgSm86/forward.ini`:
  `MaxGeneratedFrames=5` (was 3). Package hashes in
  `src/Shared/DlssgSm86Package.h` updated to match.
- `src/Magpie.Core/DLSSFrameGenerator.cpp`: five generated-frame slots
  (`SLOT_COUNT=5`), interpolation-disable/diagnostic arrays sized for 6x,
  diagnostic log generalized. `src/Magpie.Core/Renderer.cpp`: parse clamp
  raised to 2..6. `src/Magpie.Core/DlssgSm86Runtime.cpp`: log text updated.
- `src/Magpie.Core/PassThroughFrames.h`: `MAX_SLOTS` 6 -> 8 so a 6x real
  frame plus frontend/backend slack fits.
- `src/Effects/DLSSFG/DLSS_FrameGeneration.hlsl`: parameter `multiplier`
  `MAX` 6 (was 4). English and Simplified Chinese effect-catalog summary
  strings updated to 2x-6x.
- `tests/DlssgSm86PolicyTests.cpp`: policy expectations updated for 6x.
- `.github/workflows/build-6x.yml`: MSVC x64 build with only
  `EnableDLSSFrameGeneration=true`; fetches NVIDIA DLSS SDK 310.9.16 files,
  official NVAPI headers, and the pinned `dlssg_for_sm86` 0.4.0 runtime.

The upstream backend must still report five generated frames through NGX;
if it reports fewer, Magpie logs the effective supported multiplier and
falls back to that value. This patch was compiled in CI but NOT run on a
Windows GPU in this environment. GPLv3 source and build files are included.
