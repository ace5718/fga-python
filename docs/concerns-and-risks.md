# 此做法的問題與注意事項

**fga-python 為父專案**；上游 FGA 以 git submodule（`upstream/FGA/`）鎖定 release tag。並用多份 docs 拆分「核心撰寫 / 功能同步」，整體方向合理，但需事先接受以下風險與成本。

## 1. 父專案與 upstream submodule

| 問題 | 說明 | 建議 |
|------|------|------|
| **Submodule 操作** | 克隆需 `--recurse-submodules`；升級 FGA 要在子目錄 checkout tag 再於父 repo commit 指標 | `UPSTREAM.md` 與 README 寫清流程；CI 使用 recursive submodule |
| **Detached HEAD** | submodule 通常停在 release tag，非 branch 尖端 | 預期行為；升級時明確切換 tag |
| **路徑固定** | 程式與文件引用 `upstream/FGA/...` | 勿移動 submodule 路徑而不更新引用 |

## 2. 「功能完全對等」的定義漂移

| 問題 | 說明 | 建議 |
|------|------|------|
| **無單一真相來源** | FGA 持續更新（新活動 UI、新 `Images`），Python 版易落後 | `sync/step-07` 固定節奏比對上游 commit / tag |
| **文件 ≠ 測試** | 計畫寫滿勾選表，若無自動測試仍可能「以為對等」 | Parity 矩陣每一列需對應 **測試或手動 checklist** |
| **CEBomb 等低成熟度功能** | 上游亦標註測試不足 | 矩陣中標 **parity 等級**（P0/P1/P2），避免無限 scope |

## 3. 核心 vs 同步兩線並行

| 問題 | 說明 | 建議 |
|------|------|------|
| **重複規劃** | 兩套 step 若各寫一遍 Battle，易不一致 | 用 [docs/README.md](README.md) 交叉對照表；Battle 細節以 **core** 為實作、**sync** 為驗收 |
| **過早同步** | 在 Automata API 未穩定前大量 port 腳本，會反覆改 | 完成 core Step 04 後再放大 sync Step 04–05 |
| **過晚同步** | 核心寫太久才對 FGA，座標/資產可能整批重寫 | 從 Step 02 起就固定模擬器解析度並 **複用 FGA 模板圖** |

## 4. 資產與授權

| 問題 | 說明 | 建議 |
|------|------|------|
| **模板圖不在 Git** | FGA 的 `assets/` 常需從 APK 提取，體積大 | `.gitignore` 排除 `assets/`；文件寫清 **提取腳本與 FGA 版本號** |
| **授權** | 邏輯與圖像來自 FGA 社群專案 | 保留 LICENSE / NOTICE；fork 條款遵循上游 |
| **使用者支援圖** | 路徑與命名需與 FGA 一致 | sync Step 03 定義目錄結構 |

## 5. ADB 方案固有限制（無法靠文件消除）

- 截圖延遲高於 in-process → Fine-tune 預設值可能與 FGA **不同**，「對等」指**行為結果**而非毫秒數相同。
- 預設僅涵蓋 **模擬器**；實機 ADB 可作 P2。
- 無 Android 浮動 Play 鈕 → 需 Runner（CLI/Web）替代，屬**體驗對等**而非 UI 對等。

## 6. 多檔案計畫本身的維護成本

| 優點 | 缺點 |
|------|------|
| 可依 step 分工、PR 對應單檔 | 改架構時需改多檔 |
| 核心/同步職責清晰 | 新人需先讀 README 索引 |

**建議**：每個 step 檔末尾固定「完成定義（DoD）」與「依賴的上游 FGA 路徑」；重大變更只改一處並更新 parity 矩陣。

## 7. 結論：這樣做可以嗎？

**可以**，且適合長期與 FGA 並行維護。主要前提是：

1. 接受 **父 repo + FGA submodule** 的治理方式（見 `UPSTREAM.md`）。  
2. 用 **Parity 矩陣 + 測試** 定義「對等」，而非僅靠文件勾選。  
3. 核心與同步 **交錯交付**，並從早期就綁定 FGA 資產/座標。  
4. 升級 FGA 時只更新 **submodule 指標 + UPSTREAM.md**，勿在 `upstream/FGA` 內混入 Python 程式碼。

若以上可接受，按 `docs/core/` 與 `docs/sync/` 的 step 順序執行即可。
