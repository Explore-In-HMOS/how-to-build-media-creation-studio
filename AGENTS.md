# How To Build Media Creation Studio

HarmonyOS smart watch codelab for the Media Kit capture and playback pipeline. The home screen has three entries: Record captures voice notes with `AVRecorder` (AAC in M4A, "Normal" 96 kbps or "High" 128 kbps, max 2 minutes) into the app sandbox; Gallery lists the bundled `sample.mp4` plus recorded clips (tap to play with `AVPlayer`, "x" to delete); Thumbnails extracts four frames of the sample at 8/36/64/90 % with `AVImageGenerator`; Stream plays the same MP4 through `AVPlayer.setMediaSource` with a custom `MediaSourceLoader`, showing download and playback progress. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` (provided as `pathStack`) and an in-page `PagesMap` builder |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`AVRecorder`, `AVPlayer`, `AVImageGenerator`, `AVMetadataExtractor`, `MediaSource`), Audio Kit (interrupts, volume, input device changes), Image Kit, Core File Kit (`fileIo`), Localization Kit (raw file descriptors), Crypto Architecture Kit (clip ids), Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.MICROPHONE` (requested at runtime before recording) |
| Bundle | `com.hmosdemos.wearable.how_to_build_media_creation_studio` |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry`; `Navigation`, home buttons, route builder |
| `entry/src/main/ets/pages/RecordPage.ets` | Profile pill, timer, record/stop button |
| `entry/src/main/ets/pages/GalleryPage.ets` | Clip list; video opens Thumbnails, audio opens AudioClip |
| `entry/src/main/ets/pages/AudioClipPage.ets` | Plays the selected sandbox clip, shows volume and mute state |
| `entry/src/main/ets/pages/ThumbnailsPage.ets` | Shows and releases extracted `PixelMap`s |
| `entry/src/main/ets/pages/StreamPage.ets` | Download and playback bars for the custom source |
| `entry/src/main/ets/services/RecorderService.ets` | `AVRecorder` lifecycle, ticker, interruption and device-disconnect handling |
| `entry/src/main/ets/services/StreamSourceService.ets` | `createMediaSourceWithUrl` with a fake `http://memory.local/sample.mp4` key, loader `open/read/close` served from the raw file in memory, replay by reloading |
| `entry/src/main/ets/services/ThumbnailService.ets` | Duration via `AVMetadataExtractor`, frames via `fetchFrameByTime` (96 x 96) |
| `entry/src/main/ets/services/` (others) | `AudioClipPlayerService`, `ClipRepository` (`filesDir/clips/clip_<id>.m4a`), `ClipSelectionService`, `PermissionService` |
| `entry/src/main/ets/constants/MediaConfig.ets` | Recorder profiles, file naming, thumbnail positions, colors |
| `entry/src/main/resources/rawfile/sample.mp4` | Bundled video (about 185 KB) for thumbnails and streaming |

## How the media flows work

- Every service owns its native objects and releases them in `release()`; pages call it in `aboutToDisappear` and guard state updates with a `disposed` flag. Keep that pairing when adding pages.
- `AudioClipPlayerService` and `StreamSourceService` prepare the player on the `initialized` state; `play()` before `ready` does nothing useful.
- The loader's `read` ignores the requested `length` and answers with everything from `offset` to the end, so the download bar usually jumps to 100 % at once.
- Recorded clips persist in the sandbox; the sample entry is synthetic (`source: 'rawfile'`) and cannot be deleted.
- `RecorderService` flags a clip as "empty audio" when a recording of 1 s or more is under 4096 bytes (typical on the simulator without a microphone).

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the simulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Colors live as constants in `MediaConfig.ets`, not in resources; follow that in this repo.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
