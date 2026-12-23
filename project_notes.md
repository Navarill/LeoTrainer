# LeoTrainer — Project Notes (v2.3.5)

## 1. Final Decisions & Working Changes

* **Current release:** `v2.3.5` live on ESOUI; `main` and `custom` branches are identical, synced, and tagged (`clean-station-flow` merged and deleted).
* **Zero event hijacking (`v2.3.4`):** Removed all `EVENT_MANAGER:UnregisterForEvent` calls targeting `WritCreater` and `LibLazyCrafting`, and deleted `Craft.TryWritCreator`. LWC, LLC, and PAWorker now run natively in their own order.
* **Idle passthrough (`v2.3.4`):** Added `HasAutoWork` checks on `stationEnter`. When LeoTrainer has no queued research, deconstruction, or crafting at a station, it exits immediately with no timers or hooks armed.
* **Compliant station-close coordination (`v2.3.4`):** Replaced PAWorker function overrides with a `ZO_PreHook` on `SCENE_MANAGER.ShowBaseScene` using a `50` ms `blockCloseUntilMs` window tied to `PersonalAssistant_AutomaticCraftingStationClose` and `EVENT_CRAFT_COMPLETED`. Programmatic closes are deferred until LeoTrainer finishes; manual `Esc` always exits immediately.
* **Opt-in auto-exit (`v2.3.4`):** Added **Auto-exit station when finished** in Settings (default `false`).
* **Extraction animation breather (`v2.3.5`):** Added `EXTRACT_IDLE_DELAY_MS` (`850` ms vs. standard `IDLE_DELAY_MS` `350` ms) when Smithing Deconstruction/Refinement or Enchanting Extraction is active, and on LeoTrainer's own Deconstruct → Craft handoff in `nextStage`.
* **Console port:** Declined. Requires a full Gamepad UI rewrite (`SMITHING_GAMEPAD`, `ENCHANTING_GAMEPAD`, no mouse cursor) plus porting or replacing `LeoAltholic`.
* **Release workflow:** Bump version in `LeoTrainer.txt` and `LeoTrainerConst.lua`; update `CHANGELOG.md` and `esoui-changelog.bbcode`; package `LeoTrainer/` root into `D:\Development\Elder Scrolls Online\Releases\LeoTrainer\LeoTrainer-<ver>.zip` (excluding `.git`/dev/`*.bbcode`); leave **Disable version warning** unchecked on ESOUI.

## 2. Root Causes of Bugs Fixed

* **LWC failing to auto-exit:** Unregistering `WritCreater`/`LibLazyCrafting` from `EVENT_CRAFTING_STATION_INTERACT` caused `PAWorker` to run first, lock `WritCreater.IsOkayToExitCraftStation()` to `false`, see no work, and exit early without re-enabling it—leaving LWC unable to close the station. Fixed by removing all event hijacking.
* **Mid-craft `Esc` + re-entry instant boot:** Pressing `Esc` mid-craft left `LeoTrainer.stage` stuck at `STAGE.CRAFT`. On re-entry, LLC fired `LLC_NO_FURTHER_CRAFT_POSSIBLE` for the empty queue, advancing straight to `STAGE.DONE` and calling `ShowBaseScene()`. Fixed by resetting `LeoTrainer.stage = STAGE.START` in `stationExit`, guarding `LLC_NO_FURTHER_CRAFT_POSSIBLE` with `runningAutoWork`, and guarding `continueAtStation` with `inStation and runningAutoWork`.
* **`CraftingSmithingExtractSlotAnimation.lua:34` nil error:** `IsPerformingCraftProcess()` drops to `false` before ESO's extraction slot animation finishes (~600–800 ms). Switching `SMITHING.modeBar` to Creation at `350` ms cleared the slot mid-animation. Fixed with the `850` ms `EXTRACT_IDLE_DELAY_MS` breather.

## 3. Compatibility Gotchas & Edge Cases

* **ESOUI / Baertram compliance:** Never mutate or override functions/fields on `PersonalAssistant`, `WritCreater`, or `LibLazyCrafting`. Baertram's earlier scanner warning on `EVENT_ADD_ON_LOADED` callbacks was confirmed a false positive (`finishStartup()` already runs from `OnAddOnLoaded`).
* **Enchanting auto-deconstruct:** Legacy feature in `Deconstruct.lua` extracts FCOIS-marked glyphs when Enchanting < 50. Stays dormant otherwise and is covered by the `850` ms extraction guard.
* **Minion 4 checksum mismatch:** Transient ESOUI CDN mirror lag right after upload. Verify the uploaded zip locally with `Get-FileHash -Algorithm MD5`; retrying in Minion clears it.

## 4. Unfinished TODOs

* None — `v2.3.5` is complete and in maintenance mode.