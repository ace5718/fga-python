# Core Step 03 — 影像管線

## 目標

複製 FGA 截圖後處理流程（見上游 `CONTRIBUTING.md`），使**同一模板圖**在相同遊戲畫面下得到相同比對結果。

## 管線步驟（必須一致）

1. 裝置原始解析度 RGB 截圖
2. 轉灰階，縮放至 **720p**（高度 720，寬按比例）
3. 依 `GameAreaManager` 邏輯裁切 **game area**（去黑邊/藍邊）
4. 搜尋時再裁 **search region**
5. 模板圖轉灰階（若為彩色）

## 任務

- [ ] `FgoGameAreaManager` 移植（`FgoGameAreaManager.kt`）
  - Default / Duo / Custom（`GameAreaMode`）
  - ignore notch（TW）
  - `isWide`、ultra-wide 判斷
- [ ] `Scale`：script 1440p ↔ image 720p 轉換
- [ ] `Location.x_from_center()` / `x_from_right()` 等
- [ ] 輸出 debug 圖（可選，對應 FGA highlight）

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `ScreenshotManager` | `vision/screenshot.py` |
| `Transformer` | `vision/transform.py` |
| `FgoGameAreaManager` | `vision/game_area.py` |

## 完成定義（DoD）

- 對固定 fixture 截圖，裁切後 game area 尺寸與 FGA debug 輸出一致（允許 ±1px）
- 1440p 座標 `(x,y)` 點擊經轉換後落在正確按鈕上（手動或 golden test）

## 依賴

- Core Step 02

## 同步檢查

- [sync Step 02](../sync/step-02-assets-and-coordinates.md)：驗證 game area 與上游 wiki 案例
