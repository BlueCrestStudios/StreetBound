# Development history
Retrospective compiled December 3, 2026. Dates refer to development sessions; testing is creator-reported unless noted. Local Unity files have not been independently inspected.

## November 30 — World planning
- Established three-island city layout, residential north island, denser right island, two banks and three exits.
- Established mixed curved and squared road layouts and a roads-only scale reference concept. See Documentation/Idea-Log.md.

## December 2 — Studio and Unity foundation
- Selected Bluecrest as studio name; mark remains provisional.
- StreetBound1 project uses Unity 6.3 LTS (6000.3.18f1), URP and Netcode.
- Preserved SB_City_Prototype and created separate 300 × 300 m SB_PlayTest scene.
- Client Server topology selected.
- Player movement, spawning and animations reported working. Stamina disabled.
- Dedicated server build succeeded in 79 seconds with zero errors or warnings; bootstrap logged successful startup.
- Server audio issue remained: SoundMixer IndexOutOfRangeException/missing server resources.
- SB_NetworkInteractable compiled; interaction and door runtime tests not completed.

## December 2–3 — Custom road tools
- V1.1 spline-road generation, connection scanning and automatic T-junction repair developed.
- V2.0 network baking, junctions, rounded sidewalks and markings developed and tested.
- Compilation, generation, junctions, rounded sidewalks, center lines/crosswalks, mesh baking and movement/collision checks reported passed.
- V2.2 left unchanged in later session; exact version delta not established in recovered records.
- Test-road restore/delete/regenerate workflow discussed; save/reopen and spline edit regeneration tests remain pending.
- See Road-Network-Tool.md for technical details.

## December 3 — Project documentation
- Private GitHub repository connected and documentation instructions and idea log committed.
- Original-project-only documentation scope established.
- Road tool history and this historical backlog committed.

## December 3 — Inventory core and network foundation
- Created five item definition assets and item instance, grid, equipment and integrated inventory controller scripts.
- Local tests reported 57/57 grid, 63/63 equipment and 80/80 integrated checks passed (200 total).
- SB_NetworkInventory compiled; prefab attachment, owner-only synchronization and multiplayer validation pending.
- See [full development checkpoint](Inventory-Checkpoint-2026-12-03.md) for architecture, design decisions, road/server updates and exact resume step (Phase 3.5.2).
