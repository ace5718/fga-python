# Sync Step 04 — 腳本模式對等

## 目標

七種 `ScriptModeEnum` + `AutoDetect` 的**啟動條件、主迴圈、退出原因**與 FGA 一致。

## AutoDetect 對照表

| 條件（順序） | FGA `AutoDetect.kt` | 模式 |
|--------------|---------------------|------|
| FriendSummon / FP continue | ✓ | FP |
| Lottery finished | ✓ | Lottery |
| Gold/Silver XP in ember region | ✓ | PresentBox |
| Support confirm setup button | ✓ | SupportImageMaker |
| Servant auto select / ascension banner | ✓ | ServantLevel |
| Empty enhance | ✓ | CEBomb |
| default | ✓ | Battle |

Python 必須保持**相同順序**（先匹配者勝）。

## 各模式驗收 checklist

### Battle（P0）

- [ ] 選關 → 支援 → 戰鬥 → 結算 → Repeat 閉環
- [ ] AP 用完 → refill 或 `APRanOut`
- [ ] `stop_on_ce_get` / materials limit / runs limit
- [ ] 所有 `ExitReason` 可觸發且訊息正確

### FP（P0）

- [ ] 首次十連、每日免費、繼續召喚
- [ ] `should_limit_fp` / `limit_fp`
- [ ] 倉庫滿 `InventoryFull`（En/Jp/Kr 圖）

### Lottery（P0）

- [ ] spin 連點、transition、箱滿分支
- [ ] `receive_embers_when_gift_box_full`

### PresentBox（P0）

- [ ] OCR 與 FGA 相同區域文字
- [ ] `max_gold_ember_stack_size` / `max_gold_ember_total_count`

### SupportImageMaker（P1）

- [ ] 輸出檔名與 FGA 一致

### CEBomb（P2）

- [ ] 文件標註風險；與 FGA 相同前置條件

### ServantLevel（P1）

- [ ] JP 專用 redirect（`GameServer.Jp` 分支）

## 任務

- [ ] 每模式建立 `tests/integration/<mode>/` fixture 目錄
- [ ] 更新 parity-matrix 對應列

## 完成定義（DoD）

- Parity 矩陣「腳本模式」區塊 P0 全綠
- AutoDetect 單元測試：每模式至少 1 張截圖 fixture

## 依賴

- Core Step 06–08
- Sync Step 01–02
