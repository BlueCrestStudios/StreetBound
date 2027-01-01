# Known issues and outstanding validation
Current review date: December 31, 2026. Statuses below reconcile creator-reported results and dated checkpoints through December 24; no later verified Unity/runtime results were available. Local Unity files have not been independently inspected.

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
| INV-005 | Inventory UI | Dynamic backpack cells/vest pouches, item icons, drag/drop, rotation, placement feedback, hotbar bindings and key labels | Paused at Phase 3.5.3 Step 8; static UI shell implemented |
| INV-006 | Cursor | Escape closes inventory but cursor remains visible in Editor | Tab locking confirmed; suspected Editor behavior, standalone client verification pending |
| INV-007 | Input | PrimaryAction restriction and separate aiming/weapon input verification | Deferred until gameplay actions exist |
| INV-008 | HUD | Hotbar slightly overlaps status bars | Open; smaller hotbar proposed, not applied/confirmed |
| BUG-002 | Dedicated server | Missing stat hash -915003867 on [BB] CorePlayer(Clone), returns 0 | Open; impact unverified |
| BUG-003 | Physics | Two build warnings: meshes exceed 2,097,152 triangles with Fast Midphase | Open; collision impact unverified |

| CAM-001 | Camera collision | Verify walls/obstacles, camera return damping and collision layers | Enabled; runtime test pending |
| CAM-002 | Camera/input | Regression-test Q and Left Alt, recentering during movement, repeated Alt, Tab/Escape, respawn and disconnect | Basic host free-look/return confirmed; edge cases and dedicated multiplayer pending |
| MOV-001 | Movement | Distinct walking/jogging/sprinting modes and control bindings | Four-motion animation blend works; separate walking control not implemented, toggle vs hold undecided |
| VEH-001 | Vehicles | MVC demo partial functionality, stiff handling and residual dependency/settings audit | MVC and demo removed; deferred, not integrated |

| ANIM-001 | Animation events | Missing OnLand receiver on female Animator for Walk_N_Land and Run_N_Land | Open; Step 9.12 relay proposed, not created/tested |
| ANIM-002 | Character integration | Female rig host locomotion/landing, remote-client sync, footstep/turn events, root motion, collider fit, elimination/respawn and camera/inventory regression | Integration configured; runtime validation pending |
| ANIM-003 | Retargeting | Prior uneven foot placement/toe bending; clip/rig root settings and physical speed matching | Four-motion preview and original-model gameplay accepted for now; final female gameplay checks pending |

V1.1 automatic T-junction repair was limited to valid branch/through-road configurations; four-way and end connections were scan-only in that version. Do not assume these limitations apply unchanged to V2.0.

Build toolchain issue: initial Windows IL2CPP client build failed; installing Windows 11 SDK and restarting Unity resolved it in the reported build.

For inventory test counts and paused work, see the [December 4 checkpoint](Inventory-Checkpoint-2026-12-04.md). For previous camera work see the [December 5 checkpoint](Player-Checkpoint-2026-12-05.md). Current resume point: [December 9 character checkpoint](Character-Checkpoint-2026-12-09.md).

### December 9 evening validation delta
- ANIM-003: creator confirmed natural bending of both feet in corrected standalone UAL1 walk test; jog/sprint playback passed. Production female foot alignment and physical speed matching remain pending.
- ANIM-004: custom female idle reported working in-game; custom Cascadeur walk (`SB_Female_Walk_01.casc`, 30 FPS, frames 0–32) in progress. Loop, export/import, gameplay blend and jog/sprint regression pending.
- ANIM-001 remains unverified; later idle success does not establish relay implementation or landing-event resolution. Latest active authoring task is custom walk, rather than the earlier relay proposal.

### December 10 — Inventory rotation test
- ANIM-001 remains open: three JumpLand OnLand receiver errors on SB_Female_Outfit_01 during Host jump testing. Rotation and jump isolation passed; animation repair deferred.
- Prior inventory Update null reference did not recur during initialization or Host shutdown in Step 8.2; root cause not documented.

### December 10 — Current validation superseding earlier inventory entries
- INV-002–005: owner-only stored-item snapshots, authoritative movement and stale-request rejection, dynamic grids, drag/rotation, transfers, stack operations, hotbar and crate/pickup interaction passed reported single-Host tests. Cross-client security, persistence, reconnect and manual ground dropping remain unverified or unimplemented; do not close these broad issues.
- TEST-002: pickup and crate interaction passed Host tests; door-specific and remote-client validation remain pending.
- INV-007: aim/fire/interact separation, reload and cancellation passed reported Host tests; remote validation pending.
- Combat/survival: Phase 3.5.7 and 3.6 Steps 1–13 passed single-Host checks; production death/respawn policy, remote-client validation and visual weapon feedback remain unverified. Developer Console standalone-build exclusion requires validation.
- ANIM-001: one known JumpLand/OnLand error remained in final combat test. See [development log](Development-Log.md).

### December 10 evening — new review findings
- NET-004 (open): creator playtest screenshot showed in-scene NetworkObject destruction warning; identify object and call site before applying lifecycle fix. No functional failure reported. Do not blanket-replace destruction calls.
- CFG-001 (partial): initial missing component fields now visible in reviewed screenshots (Jump Ability and other entries); full refined catalog/save/regression report not received. Dedicated Player Controls page absent in creator review. Final refinement proposed, completion unverified.
- CFG-002 (open validation): full Unity process restart persistence, large-catalog performance, legacy input fallback and future provider coverage remain unverified. One editor WebSocket warning after compilation in V1 report; subsequent queries succeeded.
- Production death/respawn, remote-client validation, standalone developer-console exclusion, loot lifecycle persistence/retry policy, and ANIM-001 remain open.

### December 11 review — animation status
- ANIM-004 and visual polish remain deferred for gameplay focus. Subsequent experimental breathing clip export/import encountered floor and leg alignment problems; creator reported deleting that session's Unity animation work. Current asset retention and earlier idle integration require inspection before resuming. See [character checkpoint](Character-Checkpoint-2026-12-09.md).

### December 24 — reconciliation notes
- Character/animation: the December 9 checkpoint already records both-feet bending in the standalone UAL1 test and walk/jog/sprint playback. This does not close production female foot alignment, integrated landing-event receiver, footstep relay, remote-client animation or final rig regression. The later breathing-animation import experiment was reported rolled back; do not treat that experiment as complete.
- Quaternius Downtown City MegaKit: import and in-project validation are not confirmed. This is a pending verification item, not a confirmed defect.
- Economy: banking/ATMs playable and merchant cash/bank backend tested are conversation-reported only. End-to-end persistence, merchant UI, sale/pawn/fence/laundering flows, offline processing and multiplayer regression are not established by that report.
