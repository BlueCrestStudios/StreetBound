# Known issues and outstanding validation
As of December 3, 2026, based on recovered development discussions.

| ID | Area | Issue / validation | Status |
|---|---|---|---|
| BUG-001 | Dedicated server | SoundMixer IndexOutOfRangeException / missing server resources | Open; root cause not verified |
| TEST-001 | Networking | Confirm multiplayer client connection and server behavior | Pending |
| TEST-002 | Interaction | Runtime test SB_NetworkInteractable and door behavior | Pending |
| TEST-003 | Road tool | Save, close and reopen scene; verify baked meshes persist | Pending |
| TEST-004 | Road tool | Edit spline and verify regeneration | Pending |

V1.1 automatic T-junction repair was limited to valid branch/through-road configurations; four-way and end connections were scan-only in that version. Do not assume these limitations apply unchanged to V2.0.

## December 3 inventory checkpoint updates
- TEST-001: One client connection and movement subsequently reported successful; two-client isolation and concurrent client testing remain pending.
- BUG-001: Dedicated server CoreDirector early-return mitigation introduced; remaining shader/resource warnings and regression verification pending.
- INV-001: Network inventory compiled but not attached to player prefab; identify correct prefab before integration.
- INV-002: Cross-inventory ownership/duplicate prevention, owner-only synchronization and RPC validation not implemented. Equipped items are unplaced, so local grid checks alone cannot prevent cross-player duplication.
- INV-003: Persistence, pickup/drop, stack splitting, automatic/cross-container stacking, swapping, hotbar and UI pending. Disconnect currently discards inventory.
- INV-004: Primary weapon and helmet positive equip tests pending. All 200 existing local checks reported passed.
