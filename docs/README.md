# FGA Python — 開發計畫總覽

## 目標

在 PC 上透過 **ADB** 控制模擬器中的 FGO，達成與 FGA Android 版 **功能完全對等**（七種腳本模式、設定項、影像管線、多伺服器支援）。

## 兩大方向

| 方向 | 目錄 | 說明 |
|------|------|------|
| **核心功能撰寫** | [`core/`](core/) | 從零建立可運行的 Python 自動化核心：ADB、影像、座標、設定、腳本狀態機 |
| **功能同步** | [`sync/`](sync/) | 與上游 FGA 對齊：資產、座標、設定格式、行為 parity、測試、版本追蹤 |

兩者**交替進行**，不是「先做完核心再同步」：每完成一個核心步驟，應在 sync 側掛上對應的 parity 檢查項。

## 建議閱讀順序

### 核心功能撰寫（`docs/core/`）

1. [Step 01 — 專案基礎](core/step-01-project-foundation.md)
2. [Step 02 — ADB 裝置層](core/step-02-adb-device-layer.md)
3. [Step 03 — 影像管線](core/step-03-vision-pipeline.md)
4. [Step 04 — Automata API](core/step-04-automata-api.md)
5. [Step 05 — 設定系統](core/step-05-config-system.md)
6. [Step 06 — Battle MVP](core/step-06-battle-mvp.md)
7. [Step 07 — Battle 完整](core/step-07-battle-full.md)
8. [Step 08 — 其餘腳本](core/step-08-secondary-scripts.md)
9. [Step 09 — 執行與控制面](core/step-09-runner-and-control.md)

### 功能同步（`docs/sync/`）

1. [Step 01 — Parity 矩陣](sync/step-01-parity-matrix.md)
2. [Step 02 — 資產與座標同步](sync/step-02-assets-and-coordinates.md)
3. [Step 03 — FGA 設定匯入](sync/step-03-fga-config-import.md)
4. [Step 04 — 腳本模式對等](sync/step-04-script-modes-parity.md)
5. [Step 05 — 行為與邊界對等](sync/step-05-behavior-edge-cases.md)
6. [Step 06 — 回歸測試與 CI](sync/step-06-regression-and-ci.md)
7. [Step 07 — 上游 FGA 追蹤](sync/step-07-upstream-tracking.md)

## 交叉對照（核心 ↔ 同步）

| 核心 Step | 應同步完成的 Sync Step |
|-----------|------------------------|
| 01 專案基礎 | 01 Parity 矩陣（建立勾選表） |
| 02 ADB 層 | 02 資產（模擬器環境標準化） |
| 03 影像管線 | 02 資產與座標 |
| 04 Automata API | 05 行為邊界（比對 API 語意） |
| 05 設定 | 03 FGA 設定匯入 |
| 06–07 Battle | 04 腳本模式、05 行為邊界 |
| 08 其餘腳本 | 04 腳本模式 |
| 09 Runner | 06 回歸 CI、07 上游追蹤 |

## 風險與此做法的注意事項

見 [concerns-and-risks.md](concerns-and-risks.md)。

## 參考

- 上游 FGA（submodule）：[`upstream/FGA/`](../upstream/FGA/)（Android / Kotlin）
- 版本鎖定：[`UPSTREAM.md`](../UPSTREAM.md)
- 上游貢獻說明：[`upstream/FGA/CONTRIBUTING.md`](../upstream/FGA/CONTRIBUTING.md)（影像搜尋、座標系）
