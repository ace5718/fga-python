# Core Step 08 — 其餘腳本

## 目標

實作 `ScriptModeEnum` 中除 Battle 外的所有 entrypoints，並實作 `AutoDetect`。

## 腳本列表

| 模式 | FGA 類別 | 要點 |
|------|----------|------|
| FP | `AutoFriendGacha` | 十連、每日免費、倉庫滿、FP 上限 |
| Lottery | `AutoLottery` | 大量點擊 spin、過渡、禮物箱滿 → PresentBox |
| PresentBox | `AutoGiftBox` | **OCR** 數量、金/銀果篩選、滾動 |
| SupportImageMaker | `SupportImageMaker` | 輸出 servant/ce/friend png |
| CEBomb | `AutoCEBomb` | 低優先；標註 JP 未校準 |
| ServantLevel | `AutoServantLevel` | 強化/再臨流程；JP 特殊路徑 |

## AutoDetect

Port `AutoDetect.kt` 條件順序與 `ScriptModeEnum` 對應完全一致。

## 任務

- [ ] 各 entrypoint `script()` 主迴圈
- [ ] 對應 `locations/*`（Lottery, FP, ServantLevel, …）
- [ ] PresentBox：`Region.detect_text(outlined=True)` + Tesseract `eng`
- [ ] Lottery 與 PresentBox 聯動（`receiveEmbersWhenGiftBoxFull`）

## 完成定義（DoD）

- 每種模式可在對應遊戲畫面由 `AutoDetect` 啟動並正常結束
- FP/Lottery/PresentBox 有獨立整合測試或錄影 checklist

## 依賴

- Core Step 07（Battle 完整後 port 較安全；SupportImageMaker 可並行）

## 同步檢查

- [sync Step 04](../sync/step-04-script-modes-parity.md) 全模式
