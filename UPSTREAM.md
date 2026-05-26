# FGA Upstream Tracking

**fga-python 為父專案**；上游 Android 原始碼以 [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 固定在 `upstream/FGA/`。

| 欄位 | 值 |
|------|-----|
| Repository | https://github.com/Fate-Grand-Automata/FGA |
| Local path (submodule) | [`upstream/FGA/`](upstream/FGA/) |
| Tracked release | **[FGA 3030](https://github.com/Fate-Grand-Automata/FGA/releases/tag/v3030)**（2026-05-25，GitHub `releases/latest` 截至 2026-05-26） |
| Tracked tag / commit | **v3030** → [`a8d1dbb`](https://github.com/Fate-Grand-Automata/FGA/commit/a8d1dbb54025aba1814753404fb28bf1cf654112) |
| versionName / versionCode | **3030**（以 release APK 為準；見 [FGA-apk-3030.zip](https://github.com/Fate-Grand-Automata/FGA/releases/download/v3030/FGA-apk-3030.zip)） |
| Assets in fga-python | **未提取**；模板應從上述 APK 解包至 `assets/`（見下方步驟） |
| Last verified | 2026-05-26 |

## 克隆與更新 submodule

```bash
git clone --recurse-submodules https://github.com/ace5718/fga-python.git
# 或已克隆後：
git submodule update --init --recursive
cd upstream/FGA && git checkout v3030 && cd ../..
```

升級 FGA 版本時：在 `upstream/FGA` 切到新 tag → 父 repo `git add upstream/FGA` → 更新本檔與 `docs/sync/parity-matrix.md`。

## 備註

- 發行說明：[v3028…v3030](https://github.com/Fate-Grand-Automata/FGA/compare/v3028...v3030)
- 原始碼 tarball：[zipball/v3030](https://github.com/Fate-Grand-Automata/FGA/archive/refs/tags/v3030.zip)
- 開始影像比對前：依 [docs/sync/step-02-assets-and-coordinates.md](docs/sync/step-02-assets-and-coordinates.md) 從 APK 提取模板至 `assets/`，並寫入 `assets/VERSION`。

同步流程見 [docs/sync/step-07-upstream-tracking.md](docs/sync/step-07-upstream-tracking.md).
