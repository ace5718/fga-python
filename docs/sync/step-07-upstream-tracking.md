# Sync Step 07 — 上游 FGA 追蹤

## 目標

FGA 更新時，Python 版可**系統化**判斷要同步什麼，避免無聲漂移。

## 追蹤元資料

在 repo 根目錄維護 `UPSTREAM.md`：

```markdown
## FGA upstream（見 repo 根目錄 UPSTREAM.md）
- Repository: https://github.com/Fate-Grand-Automata/FGA
- Submodule: upstream/FGA @ tag vXXXX
- Tracked tag/commit: <hash>
- Assets extracted from: FGA vX.Y (versionCode N)
- Last sync date: YYYY-MM-DD
```

## 同步觸發條件

當上游出現以下變更時，**必須**執行 sync 流程：

| 變更類型 | 動作 |
|----------|------|
| `Images.kt` 增刪 | 重新提取 assets + 實作比對 |
| `scripts/locations/*` | 更新座標 / codegen |
| `AutoBattle` / entrypoints 邏輯 | port diff + 回歸測試 |
| `GameServerEnum` | 更新 enum + package 表 |
| `IBattleConfig` / prefs | 更新 schema + importer |

## 建議工作流（每 2–4 週或 FGA release）

1. `git submodule update --remote upstream/FGA` 或於 `upstream/FGA` 內 `git fetch && git checkout <新 tag>`
2. `git diff <old>..<new> -- scripts/ app/src/main/assets`
3. 更新 `UPSTREAM.md` commit
4. 執行 `tools/extract_assets.py`
5. 跑 full pytest + 手動 E2E checklist
6. 更新 `parity-matrix.md` 與 `known-differences.md`

## 任務

- [ ] 建立 `UPSTREAM.md` 模板
- [ ] 可選：`tools/diff_upstream.sh` 列出影響檔案
- [ ] Release note：Python 版標註「基於 FGA commit xxx」

## 完成定義（DoD）

- 每次發布 Python 版附 upstream commit
- 有書面流程，新人可依文件完成一次 sync

## 依賴

- Sync Step 01–06 已建立

## 與「完全對等」的關係

對等不是一次達成，而是 **upstream 變更 + 本倉 sync 流程** 的持續契約。
