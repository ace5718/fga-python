# Sync Step 01 — Parity 矩陣

## 目標

建立**單一真相表**：每一項 FGA 功能對應 Python 實作狀態、測試方式、優先級。

## 優先級定義

| 級別 | 說明 |
|------|------|
| **P0** | 無此項則不能稱「對等」；發布阻斷 |
| **P1** | 多數使用者需要；第二階段必須完成 |
| **P2** | 少數情境 / 上游亦標註不成熟 |

## 矩陣模板（維護於 `docs/sync/parity-matrix.md` 或 issue board）

實作時請建立 `parity-matrix.md` 並填寫。下表為初始骨架：

### 腳本模式

| 功能 | FGA 參考 | P | 狀態 | 測試 |
|------|----------|---|------|------|
| AutoDetect | `AutoDetect.kt` | P0 | ⬜ | fixture 各模式一張 |
| Battle | `AutoBattle.kt` | P0 | ⬜ | 50 連刷 |
| FP | `AutoFriendGacha.kt` | P0 | ⬜ | 限次召喚 |
| Lottery | `AutoLottery.kt` | P0 | ⬜ | 至幣用完或箱滿 |
| PresentBox | `AutoGiftBox.kt` | P0 | ⬜ | OCR 數量驗證 |
| SupportImageMaker | `SupportImageMaker.kt` | P1 | ⬜ | 輸出 png 比對 |
| CEBomb | `AutoCEBomb.kt` | P2 | ⬜ | 手動 |
| ServantLevel | `AutoServantLevel.kt` | P1 | ⬜ | 手動 |

### 設定（全域）

| 功能 | FGA 參考 | P | 狀態 | 測試 |
|------|----------|---|------|------|
| game_server En/Jp/Cn/Tw/Kr | `GameServerEnum.kt` | P0 | ⬜ | 各一 fixture |
| BetterFGO 變體 | `GameServerEnum.kt` | P1 | ⬜ | package 對照 |
| Fine-tune 全套 | `PlatformPrefs` + gestures | P0 | ⬜ | 調參後可比對 |
| Game area Default/Duo/Custom | `GameAreaMode` | P0 | ⬜ | 三種截圖 |
| 多組 battle config | `IBattleConfig` | P0 | ⬜ | 匯入匯出 |
| Per-server 蘋果/上限 | `IPerServerConfigPrefs` | P0 | ⬜ | mock AP 空 |

### Battle 子功能（摘錄，完整列表見 Step 05）

| 功能 | P | 狀態 |
|------|---|------|
| skill_command DSL | P0 | ⬜ |
| card_priority per wave | P0 | ⬜ |
| support Preferred + 圖片 | P0 | ⬜ |
| refill AP | P0 | ⬜ |
| materials limit | P1 | ⬜ |
| screenshot drops/bond | P1 | ⬜ |
| withdraw | P1 | ⬜ |

## 任務

- [ ] 建立 `parity-matrix.md` 並從本表複製
- [ ] 每個 core step 完成時更新狀態欄
- [ ] 每項至少標註：自動測試 / 手動 checklist / 不測（附理由）

## 完成定義（DoD）

- 矩陣涵蓋 `Images.kt` 每一枚舉是否使用
- 矩陣涵蓋 `IPreferences` 每一欄位

## 依賴

- 無（應與 Core Step 01 同時啟動）
