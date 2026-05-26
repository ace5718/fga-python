# Core Step 05 — 設定系統

## 目標

承載與 FGA **等價**的所有設定項，支援多組 Battle Config、每伺服器蘋果與上限。

## 設定分層（對應 FGA）

### 全域 `IPreferences`

- `script_mode`, `game_server`, `show_game_servers`
- `story_skip`, `withdraw_enabled`, `stop_on_ce_get`, `stop_on_first_clear_rewards`
- `boost_item_selection_mode`
- `skill_delay`, `screenshot_drops`, `screenshot_bond`, …
- `max_gold_ember_*`, `should_limit_fp`, `limit_fp`
- `stage_counter_similarity`, `wait_before_turn`, `wait_before_cards`
- `platform_prefs`: `min_similarity`, `wait_multiplier`, `swipe_multiplier`
- `gestures`: click/swipe 時序（Fine-tune）
- `ce_bomb_target_rarity`, `servant` 強化相關

### `IPerServerConfigPrefs`（每伺服器）

- 蘋果種類與數量、`wait_for_ap_regen`
- `should_limit_runs/mats/ces` 與對應 limit

### `IBattleConfig`（可多組）

- `skill_command`, `card_priority`, `servant_priority`
- `brave_chains`, `shuffle_cards`, `party`, `materials`
- `support`（`ISupportPreferences` 全欄位）
- `spam`（`ServantSpamConfig`）
- `auto_choose_target`, raid delay

## 任務

- [ ] Pydantic / dataclass 模型與 FGA 欄位 1:1
- [ ] 載入/儲存 YAML 或 JSON（`config/default.yaml` + `config/local.yaml`）
- [ ] `export()` / `import()` 與 FGA battle config 匯出格式相容（見 sync Step 03）
- [ ] `GameAreaMode`、debug mode

## 上游對照

| FGA | 本專案 |
|-----|--------|
| `prefs/` module | `config/` |
| `PrefsCore.kt` | `config/store.py` |

## 完成定義（DoD）

- 所有 `IPreferences` / `IBattleConfig` 欄位有預設值且可序列化 round-trip
- 至少 1 份範例 config 可載入

## 依賴

- Core Step 01

## 同步檢查

- [sync Step 03](../sync/step-03-fga-config-import.md)
