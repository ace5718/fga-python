# Core Step 09 — 執行與控制面

## 目標

提供取代 FGA「浮動 Play 鈕 + ScriptRunnerService」的**執行控制**，支援啟動/暫停/停止與狀態顯示。

## 功能

- [ ] `Runner`：選擇 `serial`、`script_mode`（或 auto-detect）
- [ ] 暫停/恢復（對應 `ScriptAbortException` / Paused）
- [ ] 結束時輸出 `ExitState` 統計（對應 FGA overlay 訊息）
- [ ] CLI：`fga run --detect`、`fga run --mode battle --config xxx`
- [ ] 可選：簡易 Web UI（啟停、日誌、當前畫面縮圖）
- [ ] 可選：全域熱鍵暫停
- [ ] Debug：儲存失敗時截圖、highlight match region

## 非目標（體驗差異，文件註明即可）

- Android 無障礙 / MediaProjection 權限 UI
- 系統浮層覆蓋在 FGO 上
- Google Play 應用內更新

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `ScriptRunnerService` | `runner/service.py` |
| `ScriptRunnerOverlay` | CLI / Web status |
| `MainScreen` Start Service | `fga doctor` 檢查 ADB |

## 完成定義（DoD）

- 使用者僅靠 CLI 可完成：檢查環境 → 啟動 battle → Ctrl+C 安全停止
- 暫停後可從暫停點繼續（或明確定義為「停止後重啟」並與 FGA 一致）

## 依賴

- Core Step 06 至少；完整體驗需 Step 07–08

## 同步檢查

- [sync Step 06](../sync/step-06-regression-and-ci.md)
