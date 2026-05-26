# 核心功能撰寫

建立 Python 自動化**可執行核心**：不依賴 Android APK，可在模擬器上完成與 FGA 相同的遊戲操作序列。

## 步驟列表

| Step | 文件 | 產出 |
|------|------|------|
| 01 | [step-01-project-foundation.md](step-01-project-foundation.md) | 套件結構、依賴、logging |
| 02 | [step-02-adb-device-layer.md](step-02-adb-device-layer.md) | 截圖、點擊、滑動、多裝置 |
| 03 | [step-03-vision-pipeline.md](step-03-vision-pipeline.md) | 720p 灰階、game area 裁切 |
| 04 | [step-04-automata-api.md](step-04-automata-api.md) | Region/Pattern/find/exists API |
| 05 | [step-05-config-system.md](step-05-config-system.md) | 設定 schema、載入/儲存 |
| 06 | [step-06-battle-mvp.md](step-06-battle-mvp.md) | 最小可刷本迴圈 |
| 07 | [step-07-battle-full.md](step-07-battle-full.md) | 完整 Battle 狀態機 |
| 08 | [step-08-secondary-scripts.md](step-08-secondary-scripts.md) | FP/Lottery/PresentBox 等 |
| 09 | [step-09-runner-and-control.md](step-09-runner-and-control.md) | CLI、暫停、狀態回報 |

對應的驗收與上游對齊見 [`../sync/`](../sync/)。
