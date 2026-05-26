# Parity 矩陣（工作副本）

> 隨開發更新。完整說明見 [step-01-parity-matrix.md](step-01-parity-matrix.md)。

**Upstream FGA**: [v3030](https://github.com/Fate-Grand-Automata/FGA/releases/tag/v3030) (`a8d1dbb`)  
**Python 版本**: _（尚未發布）_

狀態圖例：⬜ 未開始 · 🟨 進行中 · ✅ 完成 · ➖ 不適用 / P2 豁免

## 腳本模式

| 功能 | P | 狀態 | 測試 ID |
|------|---|------|---------|
| AutoDetect | P0 | ⬜ | |
| Battle | P0 | ⬜ | |
| FP | P0 | ⬜ | |
| Lottery | P0 | ⬜ | |
| PresentBox | P0 | ⬜ | |
| SupportImageMaker | P1 | ⬜ | |
| CEBomb | P2 | ⬜ | |
| ServantLevel | P1 | ⬜ | |

## 遊戲伺服器

| 伺服器 | P | 狀態 | 備註 |
|--------|---|------|------|
| En | P0 | ⬜ | |
| Jp | P0 | ⬜ | |
| Cn | P0 | ⬜ | |
| Tw | P0 | ⬜ | ignore notch |
| Kr | P0 | ⬜ | ok-kr.png |
| En BetterFGO | P1 | ⬜ | |
| Jp BetterFGO | P1 | ⬜ | |

## 設定匯入

| 項目 | P | 狀態 |
|------|---|------|
| Battle config JSON import | P0 | ⬜ |
| Global prefs 手動文件 | P1 | ⬜ |

## Battle 核心（摘錄）

| 項目 | P | 狀態 |
|------|---|------|
| skill_command DSL | P0 | ⬜ |
| card_priority | P0 | ⬜ |
| support Preferred | P0 | ⬜ |
| AP refill | P0 | ⬜ |
| materials tracker | P1 | ⬜ |
| screenshot drops | P1 | ⬜ |

_（其餘列請在實作時依 `IPreferences` / modules 擴充）_
