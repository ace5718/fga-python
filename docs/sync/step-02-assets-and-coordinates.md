# Sync Step 02 — 資產與座標同步

## 目標

Python 版使用的模板圖、座標、game area 規則與 FGA **同源**，並可追溯到特定 FGA **版本/tag**。

## 模板圖（`Images.kt`）

### 來源

- 上游路徑：`app/src/main/assets/{En,Jp,Cn,Tw,Kr}/*.png`
- 若 repo 未含 assets：從 [FGA release APK](https://fate-grand-automata.github.io) 解包

### 本專案存放

```
assets/
  En/
  Jp/
  ...
```

（已在 `.gitignore`，不進 Git）

### 同步規則

| 規則 | 說明 |
|------|------|
| 檔名 | 與 `Images.path` 完全一致 |
| Fallback | 與 `ImageLoader.kt` 相同：伺服器無圖 → `En` |
| 解析度 | 模板為 **720p**（見 CONTRIBUTING） |
| 版本鎖 | `assets/VERSION` 記錄 FGA commit/tag |

## 使用者支援圖

| 種類 | FGA 路徑慣例 | 本專案 |
|------|--------------|--------|
| Servant | `servant_{name}.png` | `support_images/servant/` |
| CE | `ce_{name}.png` | `support_images/ce/` |
| Friend | `friend_{name}.png` | `support_images/friend/` |

對照 `StorageProvider.kt`、`SupportImageKind`。

## 座標

- 邏輯座標：**1440p**，與 `scripts/locations/*.kt` 一致
- 移植方式：可半自動轉 Kotlin → Python（常數表），或維護 YAML 由 codegen 產生
- 任何新座標遵循上游 CONTRIBUTING「Photopea 量測」流程

## 素材圖（MaterialEnum）

- FGA 在 `R.drawable.mat_*`；Python 需同等圖供 `MaterialsTracker`
- 可從 APK drawable 提取至 `assets/materials/`

## 任務

- [ ] 撰寫 `tools/extract_assets.py`（輸入 APK 路徑 → 輸出 `assets/`）
- [ ] 撰寫 `assets/VERSION` 與 FGA tag 對照表
- [ ] 驗證：隨機 10 張模板在對應 fixture 上 match 率與 FGA 一致
- [ ] 文件：標準模擬器解析度 + game area 截圖範例

## 完成定義（DoD）

- `extract_assets` 可重現完整 `assets/En`（至少）
- 座標檔與上游 `locations` 差異為 0（自動 diff 或 codegen）

## 依賴

- Core Step 03 進行中或完成

## 與上游衝突時

FGA 更新 `Images.kt` 或 locations → 本步驟重新提取 + 更新 VERSION + 跑回歸測試。
