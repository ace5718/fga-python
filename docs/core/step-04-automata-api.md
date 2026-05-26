# Core Step 04 — Automata API

## 目標

實作與 `libautomata` 語意一致的腳本 API，使 FGA `scripts/` 邏輯可逐步移植為 Python。

## 核心型別

- `Region`, `Location`, `Size`, `Pattern`, `Match`
- `AutomataApi`：`find`, `find_all`, `exists`, `wait_vanish`, `click`, `wait`
- `use_same_snap_in`：單次截圖內多次比對
- `Pattern` 載入：灰階/彩色 flag（`ColorManager`）

## 任務

- [ ] OpenCV `matchTemplate` + 相似度閾值（預設 0.8，可配置 `minSimilarity`）
- [ ] `ImageMatcher.exists` 多圖邏輯（`requireAll`）
- [ ] `Swiper`：支援 `Support Swipe Multiplier`
- [ ] `Waiter`：`wait_multiplier` 套用
- [ ] `Region.detect_text` → Tesseract（Step 08 PresentBox 會用到）
- [ ] `ScriptAbortException` / 暫停旗標

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `AutomataApi.kt` | `automata/api.py` |
| `StandardAutomataApi.kt` | `automata/standard_api.py` |
| `ImageMatcher.kt` | `automata/matcher.py` |

## 完成定義（DoD）

- 對 `assets/En/menu.png`（提取後）在選單畫面 fixture 上 `exists == True`
- `use_same_snap_in` 只截圖一次（計數 mock 驗證）
- 與 FGA 單元測試概念對齊：`SupportSelectionTest` 等可逐步 port

## 依賴

- Core Step 03

## 同步檢查

- [sync Step 05](../sync/step-05-behavior-edge-cases.md)：API 語意 checklist
