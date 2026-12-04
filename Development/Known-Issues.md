# Known issues and outstanding validation
Current as of December 4, 2026; results are creator-reported. Earlier status is preserved in Git history and the dated checkpoints.

| ID | Area | Issue / validation | Status |
|---|---|---|---|
| BUG-001 | Dedicated server | Audio mixer/resources, shader errors and repeated SoundSystem not initialized messages | Open; CoreDirector early-return mitigation allows startup, underlying warnings/errors remain |
| TEST-001 | Networking | Concurrent clients and independent server inventory initialization | Resolved for tested two-client scenario; 18/18 isolation checks passed. Load and security testing not done |
| TEST-002 | Interaction | Runtime test SB_NetworkInteractable and door behavior | Pending |
| TEST-003 | Road tool | Save, close and reopen scene; verify baked meshes persist | Pending |
| TEST-004 | Road tool | Edit spline and verify regeneration | Pending |
| INV-001 | Inventory | Network inventory attachment to configured player prefab | Resolved |
| INV-002 | Inventory security | Server item registry, cross-inventory ownership/duplicate prevention, owner-only snapshots, RPC validation, rate limits and stable item catalog | Not implemented; local grid checks alone cannot prevent cross-player duplication |
| INV-003 | Inventory functionality | Persistence/reconnect, world pickup/drop, automatic/cross-container stacking, splitting and swapping | Pending; disconnect currently discards inventory |
| INV-004 | Equipment | Positive primary weapon and helmet equip tests | Pending |
| INV-005 | Inventory UI | Dynamic backpack cells/vest pouches, item icons, drag/drop, rotation, placement feedback, hotbar bindings and key labels | Next phase; static UI shell implemented |
| INV-006 | Cursor | Escape closes inventory but cursor remains visible in Editor | Tab locking confirmed; suspected Editor behavior, standalone client verification pending |
| INV-007 | Input | PrimaryAction restriction and separate aiming/weapon input verification | Deferred until gameplay actions exist |
| INV-008 | HUD | Hotbar slightly overlaps status bars | Open; smaller hotbar proposed, not applied/confirmed |
| BUG-002 | Dedicated server | Missing stat hash -915003867 on [BB] CorePlayer(Clone), returns 0 | Open; impact unverified |
| BUG-003 | Physics | Two build warnings: meshes exceed 2,097,152 triangles with Fast Midphase | Open; collision impact unverified |

V1.1 automatic T-junction repair was limited to valid branch/through-road configurations; four-way and end connections were scan-only in that version. Do not assume these limitations apply unchanged to V2.0.

Build toolchain issue: initial Windows IL2CPP client build failed; installing Windows 11 SDK and restarting Unity resolved it in the reported build.

For test counts, exact implementation state and next-session instructions, see the [December 4 checkpoint](Inventory-Checkpoint-2026-12-04.md).
