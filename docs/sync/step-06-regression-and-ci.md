# Sync Step 06 — 回歸測試與 CI

## 目標

「功能對等」可**重複驗證**，不依賴單次手動刷本。

## 測試金字塔

| 層級 | 內容 | 工具 |
|------|------|------|
| 單元 | `AutoSkillCommand.parse`、座標轉換、game area | pytest |
| 元件 | `ImageMatcher` on fixture | pytest + PNG |
| 整合 | 單畫面 `AutoDetect`、單模組 | pytest |
| E2E | 真實模擬器刷 N 場 | 手動 / nightly CI |

## 從 FGA 移植的測試

| FGA 測試 | Python |
|----------|--------|
| `SupportSelectionTest` | `tests/test_support_selection.py` |
| `GameServerTest` | `tests/test_game_server.py` |
| `BraveChainsTest` | `tests/test_brave_chains.py` |
| `FaceCardPriorityTest` | `tests/test_face_card_priority.py` |
| `ShuffleCheckerTest` | `tests/test_shuffle_checker.py` |

## Fixture 管理

```
tests/fixtures/
  En/menu/
  En/battle/
  ...
```

- 體積大：Git LFS 或外部 zip + CI 下載
- 每張圖註明來源 FGA 版本

## CI 建議（GitHub Actions）

```yaml
# 概念
- lint (ruff)
- pytest -m "not e2e"
- optional: e2e on self-hosted runner with emulator
```

E2E 在雲端 CI 成本高 → 預設 nightly；PR 只跑 fixture 測試。

## 任務

- [ ] pytest markers: `unit`, `integration`, `e2e`
- [ ] PR 模板：要求更新 parity-matrix
- [ ] 失敗時 dump 截圖到 `logs/`

## 完成定義（DoD）

- CI 綠燈通過 unit + integration
- parity-matrix P0 每列有對應測試 ID

## 依賴

- Core Step 04 起逐步累積
