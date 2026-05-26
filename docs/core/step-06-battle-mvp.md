# Core Step 06 — Battle MVP

## 目標

**最小可刷本**：能從選關畫面開始，選支援（簡化）、打完一場、按 Repeat。用於驗證 ADB + 影像 + 座標端到端。

## 範圍（刻意縮小）

| 包含 | 不包含（留 Step 07） |
|------|----------------------|
| `AutoDetect` → Battle | Preferred 支援圖片搜尋 |
| `isInMenu` → 點選關卡 | 完整技能 DSL |
| 支援：**First** 或固定手動等待 | AP 蘋果 refill |
| 戰鬥：固定技能序列或僅普攻/NP 簡化 | 素材/CE 上限停止 |
| `isInResult` → 點完成 | 多數活動邊界畫面 |
| `isRepeatScreen` → Repeat | |

## 任務

- [ ] Port `AutoBattle.loop` 骨架（validator → action map）
- [ ] Port 最小 locations：`menu`, `battle`, `support`, `result`, `repeat`
- [ ] 載入 `Images` enum 對應子集（~15 張）
- [ ] `Battle.perform_battle` 簡化版：點攻擊 → 點卡
- [ ] `ConnectionRetry`（`retry.png`）

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `entrypoints/AutoBattle.kt` | `scripts/entrypoints/auto_battle.py` |
| `modules/Battle.kt` | `scripts/modules/battle.py` |

## 完成定義（DoD）

- 在標準模擬器上連續完成 **3 場** 同一節點（Repeat）
- 日誌可看出狀態轉換（menu → support → battle → result → repeat）

## 依賴

- Core Step 04、05

## 同步檢查

- [sync Step 04](../sync/step-04-script-modes-parity.md)：Battle P0 列勾選
