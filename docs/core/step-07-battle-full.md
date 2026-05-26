# Core Step 07 — Battle 完整

## 目標

`AutoBattle` 與相關 modules **完整移植**，達 FGA Battle 路徑功能對等。

## 模組清單（依賴順序）

1. **支援** `Support`, `SupportSelectionLoop`, `supportSelection/*`
   - First / Manual / Preferred + fallback
   - 使用者圖：`servant_`, `ce_`, `friend_`
   - Class picker、refresh、MLB、Bond CE、Grand、skill level 篩選
2. **戰鬥** `Battle`, `AutoSkill`, `Card`, `CardParser`, `Caster`
   - `AutoSkillCommand.parse(skill_command)`
   - `FaceCardPriority`, `ApplyBraveChains`, `ShuffleChecker`
   - `SkillSpam`, `StageTracker`, `ServantTracker`, `AutoChooseTarget`
3. **資源** `Refill`, `PartySelection`, `Withdraw`
4. **追蹤** `MaterialsTracker`, `CEDropsTracker`, `ScreenshotDrops`
5. **其它** Boost item、story skip、各種 result 子畫面、friend request、ordeal 等

## `AutoBattle` 畫面表（需全部覆蓋）

參考 `AutoBattle.kt` `loop()` 內 `screens` map：

- connection retry, battle idle, menu, NP cut-in skip
- bond / result / drops / quest reward
- support, repeat, ordeal, interlude
- withdraw, story skip, friend request, bond10 CE, CE details
- death animation, rank up, between waves

## ExitReason（需一致）

`CEGet`, `LimitMaterials`, `LimitCEs`, `APRanOut`, `InventoryFull`, `LimitRuns`, `SupportSelectionManual`, `SkillCommandParseError`, `Paused`, `StopAfterThisRun`, …

## 任務

- [ ] 逐檔 port `scripts/modules/*.kt` → Python
- [ ] Port `scripts/locations/*.kt`
- [ ] Port `Images.kt` 全部 ~94 模板
- [ ] Port `models/`（battle state, skill, cards, spam）
- [ ] 訊息/統計：`ExitState`（場次、蘋果、素材、回合統計）

## 完成定義（DoD）

- Parity 矩陣 Battle 區塊 P0/P1 全綠
- 與 FGA 相同設定下，同一節點刷 **50 場** 無卡死（允許調 fine-tune）

## 依賴

- Core Step 06

## 同步檢查

- [sync Step 04](../sync/step-04-script-modes-parity.md)
- [sync Step 05](../sync/step-05-behavior-edge-cases.md)
