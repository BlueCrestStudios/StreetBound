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
- See [inventory checkpoint](Development/Inventory-Checkpoint-2026-12-04.md) for test results and [known issues](Development/Known-Issues.md) for unverified behavior.

## December 5 — Player feel and visual direction
- Added close third-person camera framing, Q shoulder swap and Left Alt independent look with smooth return; local runtime reported working.
- Tuned existing movement baseline; enabled camera collision (verification pending).
- Evaluated and removed MVC; deferred vehicle development. Established preferred graphical direction, with materials provisional.
- See [player checkpoint](Development/Player-Checkpoint-2026-12-05.md) for implementation and outstanding tests.

## December 9 — Locomotion and character integration
- Configured and tested four-motion locomotion blend; duplicated existing production controller, replaced locomotion clips and preserved jump/landing/turn states.
- Configured female character within existing networked player prefab while retaining original rig as fallback and preserving clothing materials.
- Identified missing landing-event receiver errors during initial integrated test. Relay proposed; implementation and validation pending. See [current checkpoint](Development/Character-Checkpoint-2026-12-09.md).

### December 9 — Evening animation progress
- Custom female idle reported working in-game; began authoring custom in-place walk in Cascadeur. Walk completion and gameplay integration pending.
- Recovered corrected standalone UAL1 walking setup and both-feet validation; production foot alignment remains unverified.

## December 10 — Host-tested gameplay foundation
- Implemented inventory selection, drag/rotation, cross-storage transfers, stack operations, equipment and hotbar; external pickup, crate and automatic loot interactions.
- Added weighted loot generation, loot table editor, health/damage and authorized Developer Console V1.
- Phase 3.5.7 and 3.6 Steps 1–13: reported single-Host combat, reload, bandage, armor, death and development respawn tests passed. Remote-client and standalone console exclusion validation remain pending; OnLand error persists.
- See [development log](Development/Development-Log.md) for detailed results.

### December 10 — Production tools and creator review
- Configuration Manager V1: 36 sources, automatic provider and asset discovery, search/filter/sort, original-source editing, Undo/Redo and disk persistence; reported Host regression passed.
- Creator combat playtest passed; in-scene network object destruction warning recorded for investigation.
- Manager screenshots confirm visible properties after refinement; dedicated Player Controls page absent. Final usability refinement pending verification.
- Created separate asset production board, dedicated UI backlog, and central production index. Backlog expansion remains pending.

## December 24 — recovered development records
- Reconciled the December 8–9 character preparation and locomotion tests against the existing character checkpoint; see [Character-Checkpoint-2026-12-09.md](Development/Character-Checkpoint-2026-12-09.md). Existing records already include clothing deformation/weight corrections, foot/shoe troubleshooting, rig setup and standalone walk/jog/sprint playback. Integrated landing events, production foot alignment and network animation remain unverified.
- Quaternius Downtown City MegaKit was evaluated, but Unity import and integration are not confirmed.
- Banking/ATMs playable and merchant cash/bank backend tested are retained as December 11 conversation-reported progress, not independently validated. Remaining economy work is tracked in the development log.
- Private multiplayer first, NPC-operated businesses and player share ownership are recorded as design direction only; no implementation is implied.
