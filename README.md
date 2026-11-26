# AudioAmbientGlow (Android)

[English](README.md) | [中文 (繁體)](README_zh.md)

An Android (`8.0+`) Kotlin / Jetpack Compose application (`v1.2.0`) providing a 144Hz screen-edge audio visualizer overlay and an Always-On Display (AOD) synced lyrics hub. Implements a 16-ring GPU vertex mesh (`drawVertices`) with Gaussian falloff, dual-buffer lyric transitions, and dual-mode audio perception (standard Android DSP and AuraFlow fallback for hardware-offloaded devices).

---

## Showcase

<img src="Screenshots/02_Portrait_AOD_Mode.jpg" width="320" alt="AudioAmbientGlow AOD mode with synced lyrics and edge lighting"/>

---

## File List and Component Roles

| Path | Role | Core Responsibility |
|---|---|---|
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/engine/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/engine/) | Rendering & Color Engines | `GlowPhysicsEngine.kt` (16-ring Gaussian mesh & 8x bass speed contrast), `ColorPaletteEngine.kt`, and `TrackGeometry.kt` |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/audio/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/audio/) | Audio Analysis | `AudioVisualizerManager.kt` and `FastFourierTransform.kt` for real-time audio spectrum capture |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/lyrics/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/lyrics/) | Synced Lyrics | `LyricsEngine.kt` driving `340ms` dual-buffer lyric transitions |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/service/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/service/) | Overlay & AOD Services | `GlowOverlayService.kt`, `AodGlowActivity.kt`, `GlowNotificationListenerService.kt`, and `GlowTileService.kt` |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/ui/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/ui/) | Jetpack Compose UI | Dashboard screen and configuration controls |
| [`CORE_ARCHITECTURE_AND_COMPATIBILITY.md`](CORE_ARCHITECTURE_AND_COMPATIBILITY.md) / [`ROADMAP.md`](ROADMAP.md) | Documentation | Architecture notes, device compatibility details, and feature roadmap |

---

## Technical Architecture and APK Builds

* **Dual-Buffer Lyrics**: Uses `Slot A / B` cross-fade (`340ms` rise/fade) in `20.5sp` bold white typography (`sans-serif-medium`), anchored below the clock in portrait mode and top-anchored in landscape mode.
* **16-Ring Dense Gaussian Mesh**: Uses GPU `drawVertices` with $e^{-3.2u^2}(1-u^3)$ falloff to prevent concentric banding on LCD panels while maintaining zero per-frame heap allocation.
* **8x Rhythm Contrast**: Cruises at `0.12 rev/s` and accelerates to `0.95–1.30 rev/s` on kick/sub-bass peaks; stops rendering immediately when playback pauses.
* **Dual-Mode Audio Perception**: Uses standard Android DSP (`~30ms` latency) where global audio mixing is exposed, and falls back to AuraFlow playback-driven perception on Samsung One UI / MediaTek devices where audio is hardware-offloaded.

### Prebuilt APKs (`v1.2.0`)

| APK File | Target Devices | Notes |
|---|---|---|
| [`手機音效氣氛燈_v1.2.0_全機型通用版.apk`](手機音效氣氛燈_v1.2.0_全機型通用版.apk) | Samsung Galaxy (One UI), LCD devices, Xiaomi, OPPO, POCO, Realme | Includes 16-ring anti-banding mesh, `2.8dp` outer edge, and AuraFlow perception fallback |
| [`手機音效氣氛燈_v1.2.0_OLED極致版.apk`](手機音效氣氛燈_v1.2.0_OLED極致版.apk) | vivo (OriginOS), Google Pixel, and OLED devices with standard global audio mix | Tuned for low-latency waveform response and wider edge feathering |

---

## Permissions and Usage

Grant the following permissions after installation:

1. **Notification Access**: Reads active track title, artist, and playback position from supported players (Spotify, YouTube Music, Apple Music, KKBOX, Poweramp, etc.).
2. **Display Over Other Apps**: Renders the screen-edge overlay over the launcher and apps.
3. **Unrestricted Battery Usage**: Prevents background service termination during AOD playback.

Tap **Start AOD Mode** in the app (or let playback trigger AOD), and **swipe up** on the center of the AOD screen to unlock back to the home screen.

---

## License

Released under the [MIT License](LICENSE).
