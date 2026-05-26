# FGA Python (ADB)

以 **Python + ADB** 控制 Android 模擬器，目標與 [Fate/Grand Automata (FGA)](upstream/FGA/README.md) **功能完全對等**。

本 repo 為**父專案**：上游 Android 原始碼以 submodule 放在 [`upstream/FGA/`](upstream/FGA/)（目前 **v3030** / commit `a8d1dbb`）。版本鎖定見 [`UPSTREAM.md`](UPSTREAM.md)。

```bash
git clone --recurse-submodules <本-repo-url>
```

## 文件

開發計畫見 [`docs/README.md`](docs/README.md)。

- **核心功能撰寫**：[`docs/core/`](docs/core/) — 引擎、ADB、腳本邏輯的實作步驟
- **功能同步**：[`docs/sync/`](docs/sync/) — 與 FGA 對等、資產、設定、回歸與上游追蹤

## 狀態

規劃階段，尚未開始實作。
