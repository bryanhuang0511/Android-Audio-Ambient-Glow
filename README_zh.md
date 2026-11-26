# AudioAmbientGlow (手機音效氣氛燈)

[English](README.md) | [中文 (繁體)](README_zh.md)

支援 Android `8.0+` 的 Kotlin / Jetpack Compose 應用程式（`v1.2.0`），提供 144Hz 螢幕邊框音訊流光覆蓋層與常亮顯示（AOD）同步歌詞中樞。核心採用 GPU 16 環高斯頂點網格（`drawVertices`）、雙緩衝動態歌詞切換，以及相容標準混音與硬體直通裝置的雙模音訊感知架構。

---

## 實機畫面

<img src="Screenshots/02_Portrait_AOD_Mode.jpg" width="320" alt="AudioAmbientGlow AOD 模式實機畫面"/>

---

## 檔案清單與元件職責

| 路徑 | 角色定位 | 核心職責 |
|---|---|---|
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/engine/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/engine/) | 渲染與色彩引擎 | `GlowPhysicsEngine.kt`（16 環高斯網格與 8 倍低音變速）、`ColorPaletteEngine.kt` 與 `TrackGeometry.kt` |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/audio/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/audio/) | 音訊分析模組 | `AudioVisualizerManager.kt` 與 `FastFourierTransform.kt` 負責即時音訊頻譜擷取 |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/lyrics/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/lyrics/) | 同步歌詞引擎 | `LyricsEngine.kt` 驅動 `340ms` 雙緩衝歌詞平滑換行 |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/service/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/service/) | 懸浮與 AOD 服務 | `GlowOverlayService.kt`、`AodGlowActivity.kt`、`GlowNotificationListenerService.kt` 與 `GlowTileService.kt` |
| [`AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/ui/`](AudioAmbientGlow/app/src/main/java/com/example/audioambientglow/ui/) | Compose 使用者介面 | 主控面板與參數調整頁面 |
| [`CORE_ARCHITECTURE_AND_COMPATIBILITY.md`](CORE_ARCHITECTURE_AND_COMPATIBILITY.md) / [`ROADMAP.md`](ROADMAP.md) | 技術文件 | 核心架構相容性說明與後續開發路線圖 |

---

## 技術規格與 APK 版本

* **雙緩衝動態歌詞**：採用 `Slot A / B` 切換（`340ms` 上升淡入淡出）與 `#FFFFFF` `20.5sp` 粗體字型；直向置於中下視野區（最多 4 行），橫向鎖定頂部顯示。
* **16 環密集高斯網格**：使用 GPU `drawVertices` 搭配 $e^{-3.2u^2}(1-u^3)$ 衰減曲線，消除 LCD 面板常見的同心圓色階斷層並維持運行期零記憶體配置。
* **8 倍節奏速度對比**：平常以 `0.12 rev/s` 慢速流動，偵測到鼓點與重低音時加速至 `0.95–1.30 rev/s`；音樂暫停時立即停止渲染。
* **雙模音訊感知**：在開放全域混音通道的裝置（如 vivo、Pixel）使用標準 DSP（約 `30ms` 延遲）；針對 Samsung One UI 或聯發科等硬體直通裝置，自動切換至 AuraFlow 感知模式維持流光與節奏動態。

### 預編譯 APK（`v1.2.0`）

| 安裝包檔案 | 適用機型與面板 | 說明 |
|---|---|---|
| [`手機音效氣氛燈_v1.2.0_全機型通用版.apk`](手機音效氣氛燈_v1.2.0_全機型通用版.apk) | Samsung Galaxy（One UI）、LCD 面板機型、小米、OPPO、POCO、Realme | 內建 16 環抗斷層網格、`2.8dp` 亮邊緣與 AuraFlow 直通感知備援 |
| [`手機音效氣氛燈_v1.2.0_OLED極致版.apk`](手機音效氣氛燈_v1.2.0_OLED極致版.apk) | vivo（OriginOS）、Google Pixel 等支援標準全域混音之 OLED 旗艦機 | 針對低延遲波形反應與大範圍邊緣羽化調整 |

---

## 權限與操作方式

首次安裝開啟後請授予以下三項權限：

1. **通知存取權限**：讀取 Spotify、YouTube Music、Apple Music、KKBOX、Poweramp 等播放器的曲目資訊與時間軸進度。
2. **顯示在其他應用程式上層**：於系統桌面與一般 App 亮屏狀態呈現邊框流光。
3. **電池最佳化設為不受限制**：避免息屏 AOD 運作期間遭系統背景清理。

於 App 內點擊「啟動 AOD 模式」即可進入全屏 AOD 介面（或於息屏播歌時自動喚起）；在 AOD 畫面中央**向上滑動**即可解鎖返回桌面。

---

## 授權條款

本專案基於 [MIT License](LICENSE) 條款開源釋出。
