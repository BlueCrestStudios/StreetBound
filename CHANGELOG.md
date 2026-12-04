# Changelog
Historical development milestones; no public release or game version asserted.

## 2026-12-02–03
- Unity project foundation and separate playtest scene established.
- Player movement, spawn and animation reported working; stamina disabled.
- Dedicated server build and startup reported successful.
- SB_NetworkInteractable compiled; runtime validation pending.
- Road Network Tool V1.1 and V2.0 documented; V2.0 tested in multiple scenarios.
- Created GitHub idea log, documentation instructions and historical development records.

See Development/Development-Log.md for chronological detail and Development/Known-Issues.md for pending checks.

## December 3 — Inventory foundation
- Added item definitions, instances, grid, equipment and integrated inventory controller; five test assets.
- 200 local checks reported passed across three testers.
- Added server-side network inventory initialization component; compilation passed, prefab integration pending.
- See [development checkpoint](Development/Inventory-Checkpoint-2026-12-03.md) for exact resume instructions and remaining limitations.

## December 4 — Multiplayer inventory and UI foundation
- Completed server-side inventory prefab integration and two-client isolation validation.
- Added standalone client build configuration and initial equipment/hotbar UI.
- Added selective local input restrictions, cursor and Escape integration while retaining movement.
- See [current checkpoint](Development/Inventory-Checkpoint-2026-12-04.md) for test results and [known issues](Development/Known-Issues.md) for unverified behavior.
