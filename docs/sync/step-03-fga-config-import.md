# Sync Step 03 — FGA 設定匯入

## 目標

使用者可將 FGA Android 版匯出的 **Battle Config**（及相關設定）匯入 Python 版，無需重做 Skill Maker / Card Priority。

## FGA 側參考

- `IBattleConfig.export()` / `import()`
- `BattleConfigListViewModel` JSON 讀寫
- Skill 字串格式：`AutoSkillCommand.parse`

## 任務

- [ ] 逆向或文件化 FGA export JSON schema（從 app 匯出一筆樣本）
- [ ] 實作 `config/importers/fga_json.py`
- [ ] 欄位映射表（1:1）：
  - `skill_command` → `skill_command`
  - `card_priority` / `servant_priority` 結構
  - `support.*` → `ISupportPreferences`
  - `spam` → `ServantSpamConfig`
- [ ] 不支援欄位：明確報錯或警告（勿靜默忽略）
- [ ] 反向匯出（可選 P1）：Python → FGA 可讀 JSON

## 全域設定

| FGA | Python |
|-----|--------|
| SharedPreferences / prefs XML | 手動對照表或匯出工具（P1） |
| Fine-tune | `config/global.yaml` |

Android SharedPreferences 無官方匯出時，可：

1. 文件列出「需在 Python 手動設定」項；或  
2. 提供 `adb backup` / root 讀取（P2，不建議 P0）

## 完成定義（DoD）

- 從 FGA 匯出 1 份含 skill + card priority + support 的 config，Python 載入後行為一致（同一節點錄影比對）

## 依賴

- Core Step 05
