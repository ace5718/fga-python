# Sync Step 05 — 行為與邊界對等

## 目標

覆蓋 FGA 中**非主路徑**但會導致卡死的畫面與行為，避免「快樂路徑可跑、活動一來就停」。

## Battle 邊界（`AutoBattle.kt`）

| 場景 | 處理 | FGA 參考 |
|------|------|----------|
| 連線重試 | `ConnectionRetry` | `retry.png` |
| NP 動畫 skip | `isStartingNp` | |
| 羈絆畫面 + 截圖 | `handleBondScreen` | `screenshot_bond` |
| Bond10 CE | `bond10CEReward` | |
| CE 詳情 + stop | `ceRewardDetails` | `stop_on_ce_get` |
| 從者死亡動畫 | `isDeathAnimation` | 1–2 servant exist |
| Rank up | `isRankUp` | |
| Wave 間隔 | `isBetweenWaves` | |
| Friend request | `skipFriendRequestScreen` | |
| Ordeal out of pods | `ordealCallOutOfPods` | |
| Interlude end | interlude close click | |
| Quest close / limit runs | `isQuestClose` | |
| Boost item | `useBoostItem` | |
| Story skip | `needsToStorySkip` | `story_skip` pref |
| Inventory full（選關前） | `isInventoryFull` | En/Jp/Kr only |

## 支援選擇邊界

| 場景 | 說明 |
|------|------|
| Preferred 找不到 | fallback → Manual |
| Support list updating 倒數 | `ScriptNotify.SupportListUpdatingIn` |
| Refresh 迴圈 | `SupportScreenRefresher` |
| Scroll bar 偵測 | top/moved/bottom 圖 |
| Not found | `support_not_found.png` |

## 戰鬥內邊界

| 場景 | 模組 |
|------|------|
| Shuffle 卡池 | `ShuffleChecker` |
| Stun / Immobilized | 相關 Images |
| Stage counter 新/舊 UI | `stage_counter_new` pref |
| Raid turn delay | `addRaidTurnDelay` |
| Skip servant face card check | pref |

## 相似度例外

FGA 部分 `exists(..., similarity=0.75)` 等硬編碼 — Python 需**逐處對照**（如 `SupportConfirmSetupButton`、`Bond10Reward`），不可一律用全域 0.8。

## 任務

- [ ] 從 `scripts/` grep `similarity` 建立清單
- [ ] 每邊界：fixture 截圖 + 預期下一狀態
- [ ] 與 FGA 行為差異記錄於 `docs/sync/known-differences.md`（僅限 ADB 無法消除者）

## 完成定義（DoD）

- 邊界清單 ≥ 90% 有測試或手動 checklist
- `known-differences.md` 經使用者同意可接受差異

## 依賴

- Core Step 07
- Sync Step 04
