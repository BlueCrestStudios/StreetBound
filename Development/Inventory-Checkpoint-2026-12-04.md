# StreetBound development checkpoint — December 4, 2026

**Paused inventory resume point: Phase 3.5.3, Step 8 — Dynamic Backpack Grid.** Current development focus has moved to the [December 5 player checkpoint](Player-Checkpoint-2026-12-05.md). The inventory status below reflects December 4. This is a delta to the [December 3 checkpoint](Inventory-Checkpoint-2026-12-03.md), not a replacement for its historical record. Results are creator-reported; local Unity project files and builds are not backed up or independently tested by this documentation.

## Phase 3.5.2 — Multiplayer inventory isolation (completed)
- Verified the configured player prefab is Assets/Core/Prefabs/[BB] CorePlayer; attached SB_NetworkInventory to its root NetworkObject. Host initialization reported owner 0 and empty storage.
- StreetBound_Server profile: SB_PlayTest only; dedicated build completed in 36 seconds and started. Connected a client and verified local readiness and server initialization. Subsequent concurrent standalone clients were confirmed; server logged release of disconnected owners and initialization of new owners.
- Created StreetBound_Client Windows x64 client profile, separate build output, SB_PlayTest at index 0. Initial IL2CPP build failed for missing x64 toolchain; installed Windows 11 SDK 10.0.26100.9457 in Visual Studio Community 2026, restarted Unity, and built successfully.
- Added Testing/SB_NetworkInventoryTester.cs on SB_InventoryTest, using the existing ITEM_Backpack_Tier1 and ITEM_Bandage definitions. Server-only test waits for two initialized clients; checks distinct inventory references, initial emptiness, equip/add to A (18 backpack cells, two item instances including equipped gear, one occupied cell), isolation from B, removal and empty final state. Rebuilt server and reported 18/18 passing. Test limit of two clients is not a player-count limit; scalability is unbenchmarked.
- Disabled startup inventory testers for normal UI development. No owner-only replication, validated inventory RPCs or persistence yet; see [current issues](Known-Issues.md).

## Phase 3.5.3 — UI foundation and input (in progress)
Creator chose to establish UI before further inventory networking so future tests are easier to perform. Existing movement and camera components remain unchanged.
- Scene object SB_InventoryUI: UIDocument, existing BlocksPanelSettings (unchanged), sort order 50; session UI remains at 100. Assets/_StreetBound/UI/SB_InventoryLayout.uxml and SB_InventoryStyles.uss.
- inventory-root and layout containers ignore picking; inventory-content anchored top 20%, right 32 px, horizontal backpack-container then equipment-container. No enclosing background/border or blur. Individual cells rgba(20,20,20,0.55), 3 px corner radius, 2 px margin; base 64×64 px.
- Equipment: stacked primary/secondary weapon slots 268×100 px, gear-row with helmet/vest/backpack slots 86×86 px, pouch-container below. Backpack and pouch cells not generated yet.
- Hotbar: bottom center, bottom 32 px, two wide weapon slots (160×64 px) and four 64×64 px cells, no enclosing panel. Smaller dimensions discussed but not applied/confirmed; key labels, icons and functional item references pending. Slight overlap with existing status bars observed.
- Scripts/InventorySystem/SB_InventoryUIController.cs added to scene UI root; accidental extra SB_EquipmentTester component removed. UI stays hidden until locally owned spawned player exists; inventory starts closed, hotbar visible during gameplay. Initial manual checks passed.
- CoreInputHandler updated with owner/client/spawn-guarded SetInventoryInputBlocked(bool), retaining menu-state restrictions and disabling only Look and PrimaryAction when inventory opens. Movement, sprint and jump stay enabled. CoreCameraController and CoreMovement were not modified.
- GameManager now owns local inventory state, SetInventoryOpen(bool), InventoryStateChanged, cursor behavior and Escape priority. Inventory remains in Playing state; Escape closes inventory first, then a subsequent Escape can open pause menu. Initial replacement caused CS1022 errors; corrected full replacement compiled per creator. Controller uses Tab, resolves the local player's CoreInputHandler, mirrors GameManager state and restores input on close/disable/player change. Runtime tests used Editor Host.
- Cursor locks/hides normally via Tab; Escape closes inventory without pause menu but cursor stays visible in Editor. Suspected Editor-specific Escape behavior; standalone verification outstanding. Primary action restriction cannot be tested yet because no left-click gameplay action exists.

## Confirmed test counts
| Suite | Confirmed passing |
|---|---:|
| Prior automated local inventory (December 3) | 200 |
| Server two-client isolation | 18 |
| Initial manual UI tests (visibility, Tab/Escape, console) | 6 |
| Selective input manual checks | 12 |
| Total confirmed checks | 236 |
218 automated + 18 manual checks; some manual checks overlap in behavior and are separate test runs, not unique coverage. The selective input run was 12/14 confirmed: open, cursor unlock/show, movement, sprint, jump, camera follow, mouse-look blocked, Tab close, Escape close without pause, look restored, pause when closed, no new errors. One cursor check partially verified via Tab, one primary action check deferred; neither included in the 236 count. No security, performance or production-readiness claim.

## Next session — Step 8
1. Exit Play Mode; save scene/project. Continue in existing SB_InventoryUIController.cs, not a new inventory system.
2. Generate temporary preview backpack cells and vest pouches only for equipped capacity; no backpack/vest means corresponding storage hidden. Tier 1 backpack 6×3, Tier 1 vest 2 pouches; higher tier dimensions/capacities remain provisional. Preserve current layout, input and hotbar. Do not claim preview data is server synchronized.
3. Test grid generation and changing capacities; then integrate authoritative owner-only snapshots and validated actions, as tracked in Known-Issues.md. Item visuals, drag/drop, rotation, stacking and hotbar bindings are not implemented.
4. At next standalone client build, verify Escape cursor behavior. Do not rebuild solely for this unless needed; do not modify currently working cursor code based only on the Editor symptom.

Follow the existing workflow: one step at a time, complete replacement scripts, test before continuing, no unrelated changes or duplicate folders. See the historical checkpoint for existing item architecture and world/road decisions.
