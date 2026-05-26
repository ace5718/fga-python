# Core Step 01 — 專案基礎

## 目標

建立可安裝、可測試的 Python 套件骨架，與上游 FGA 模組概念對齊（`libautomata` / `scripts` / `prefs` / `app` → runner）。

## 建議目錄結構

```
fga_python/
  __init__.py
  adb/           # 裝置抽象
  vision/        # 截圖處理、OpenCV
  automata/      # Region, Pattern, API
  scripts/       # entrypoints + modules（對應 FGA scripts）
  config/        # 設定模型與載入
  runner/        # 執行控制
tests/
docs/            # 本計畫
```

## 任務

- [ ] 選定 Python 版本（建議 ≥ 3.11）
- [ ] `pyproject.toml`：`opencv-python-headless`、`numpy`、`pydantic`（或 dataclasses）、`pyyaml`
- [ ] 開發依賴：`pytest`、`ruff` / `black`
- [ ] 統一 logging 格式（對應 FGA 的 Timber 除錯需求）
- [ ] 定義 `GameServer` enum（與 `GameServerEnum.kt` 一致）
- [ ] 定義 `ScriptModeEnum`（與 `ScriptModeEnum.kt` 一致）
- [ ] README：環境需求（ADB、模擬器、FGO 全螢幕）

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `settings.gradle.kts` modules | `fga_python` 套件分包 |
| `scripts/enums/` | `fga_python/scripts/enums/` |

## 完成定義（DoD）

- `pip install -e .` 成功
- `pytest` 可跑空測試
- `python -m fga_python --help` 或 placeholder CLI 存在

## 依賴

無（第一步）。

## 同步檢查（見 sync）

- [sync Step 01](../sync/step-01-parity-matrix.md)：建立 Parity 矩陣空白表
