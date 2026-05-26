# Core Step 02 — ADB 裝置層

## 目標

封裝 ADB，提供穩定、可測試的**截圖**與**輸入**，支援多模擬器 `serial`。

## 任務

- [ ] `AdbDevice` 介面：`screenshot() -> np.ndarray`、`tap(x,y)`、`swipe(x1,y1,x2,y2,duration_ms)`
- [ ] 實作：`adb exec-out screencap -p`（優先）與 fallback
- [ ] 解析度偵測：`wm size`、`density`（記錄於 device profile）
- [ ] 多裝置：`adb -s <serial>` 選擇
- [ ] 逾時與重試（連線中斷、模擬器睡眠）
- [ ] 可選：偵測 FGO package（對照 `GameServer.packageNames`）

## 模擬器標準化（文件化）

與 FGA wiki「無黑邊、全螢幕」一致：

- 固定一種模擬器（如 BlueStacks `localhost:5555`）
- 固定橫向解析度（記錄實測 `wm size`）
- FGO 遊戲內解析度設定與 FGA 相同

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `ScreenshotService` / MediaProjection | `AdbDevice.screenshot()` |
| `GestureService` / Accessibility | `tap` / `swipe` |
| `PlatformImpl` | `adb/` 實作 |

## 完成定義（DoD）

- 對已啟動模擬器可連續截圖 100 次無崩潰
- 點擊座標誤差在 ±2px（與裝置解析度一致）
- 單元測試：mock subprocess 或錄製 fixture

## 依賴

- Core Step 01

## 同步檢查

- [sync Step 02](../sync/step-02-assets-and-coordinates.md)：記錄標準模擬器 profile
