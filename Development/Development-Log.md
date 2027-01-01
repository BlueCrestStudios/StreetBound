# Development history
Retrospective compiled December 3, 2026; chronological records include sessions through December 24 and were reviewed December 31. Dates refer to development sessions; testing is creator-reported unless noted. Local Unity files have not been independently inspected.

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

## December 4 — Multiplayer inventory validation and UI foundation
- Phase 3.5.2 completed: player prefab integration, dedicated server and standalone client builds, concurrent clients and 18/18 server isolation checks.
- Phase 3.5.3 started: floating equipment/hotbar layout and local-player inventory controls, with movement retained while inventory is open.
- Current test totals, technical details and exact next step are maintained in the [December 4 checkpoint](Inventory-Checkpoint-2026-12-04.md). Remaining issues are tracked in Known-Issues.md.

## December 4–5 — Vehicle experiment and art direction
- MVC Community 1.5.3 installed, Entities compatibility issue resolved, demo partially functional. Creator disliked stiff driving feel; MVC and demo assets removed; vehicles deferred.
- Creator selected simplified semi-realism, natural colors, selective detail and clean natural lighting. See [idea log](../Documentation/Idea-Log.md); visual benchmark proposed but not implemented.

## December 5 — Player movement and camera
- Close third-person camera framing and Q shoulder swapping established; camera collision enabled, awaiting obstacle test.
- Tuned existing locomotion baseline; implemented Left Alt free-look and smooth yaw recentering without changing running heading. Final compilation and Editor gameplay reported working after restoring and correcting scripts.
- Current implementation and exact resume point: [player checkpoint](Player-Checkpoint-2026-12-05.md). Inventory remains paused at its existing checkpoint.

## December 6–7 — Character rigs and animation testing
- Created stylized male and female base characters, rigged with AccuRIG and prepared in Blender. Heights approximately 1.85 m and 1.71 m respectively. Both imported as Unity Humanoid avatars.
- Repaired male shorts/thigh mesh separation by joining disconnected geometry; minor deformation remains accepted for development. Clothing may conceal imperfections; body masking is a future option.
- Imported Mixamo X Bot@Walking into Assets/_StreetBound/Animations/Locomotion; configured Humanoid, Loop Time and Loop Pose. Created SB_Locomotion_Test and tested both characters in SB_PlayTest without replacing the existing player controller. Both play the shared clip with Apply Root Motion disabled.
- Open issue: uneven foot placement, floor penetration and toe bending during walking on both characters. Foot IK did not resolve it; female resting feet appear flat. Root Y reference changed to Feet during testing. Exact final vertical bake setting not confirmed. Shared animation/retargeting or common rig workflow may be responsible; cause unconfirmed.
- Historical resume plan: import a Standing Idle clip and test both characters using the existing test controller; compare planted feet before changing rigs. Preserve one Blender master and one Unity FBX per character, avoid redundant copies. Future movement goals include directional locomotion, simple sliding and parkour.
- Testing is creator-reported; local Unity assets not independently inspected or committed.

## December 9 — Locomotion and female character integration
- UAL1 reimport/recovery reported working; standalone four-motion Blend Tree (idle/walk/jog/sprint) preview and manual Play Mode tests passed per creator.
- Duplicated CoreAnimator controller as SB_PlayerAnimator; retained existing Speed parameter, movement-driven CoreAnimator script, jump/landing and turn states. Four new locomotion clips and provisional thresholds accepted on original rig in Host gameplay.
- Nested female rig under Armature_Core, configured its own avatar/controller, redirected network Animator and VisualsAddon references, disabled original geometry and Animator while preserving fallback. Cleared material sets to retain outfit materials.
- First integrated host test reported missing OnLand receivers on Walk_N_Land and Run_N_Land. Proposed child Animation Event Relay; creation and test pending. See [current checkpoint](Character-Checkpoint-2026-12-09.md) for exact Step 9.12 and validation requirements. Earlier December 6–7 walking/foot-placement observations remain historical; definitive fix not established.

### December 9 — Evening custom animation work
- Recovered standalone UAL1 setup and creator confirmation that both feet bend naturally in the corrected walking test; jog and sprint also passed. Production retargeting remains separately unverified.
- Creator confirmed custom female idle working in-game. Began custom in-place looping walk in Cascadeur (`SB_Female_Walk_01.casc`, 30 FPS, frames 0–32). Walk completion/export/import not confirmed. See the evening update in [character checkpoint](Character-Checkpoint-2026-12-09.md). Relay completion and integrated landing regression remain unverified.

## December 10 — Inventory interaction
- Phase 3.5.4 Step 6: owner-only server-written stored item list and UI rendering; Host verified 6×3 backpack, two vest pouches, bandage stack ×1 to ×2, and rotated 1×2 pistol at (3,1).
- Step 7: local selection by instance ID, whole-footprint highlight, multi-cell hit testing and selection clearing/preservation verified on Host.
- Step 8.1: backpack-only drag and drop, snapped preview, valid/invalid feedback and authoritative movement validation. Host verified rotated item movement, occupied/out-of-bounds rejection, cancellation, unchanged stack quantity and rejection of stale source positions, unknown IDs and vest IDs. Modified SB_inventoryUIController.cs, SB_NetworkInventory.cs and SB_InventoryGrid.cs. Final Console clean; Play Mode exited. Earlier repeating null reference was not present in final check; exact fix not documented. Remote-client validation deferred.
- Next proposed step: 8.2, item rotation during backpack drag. No manual inventory-to-ground dropping.

- Step 8.2: Spacebar rotation during backpack drag implemented; Host tests passed for double rotation, canRotate restrictions, overlap/bounds, cancellation, identity/quantity/selection, and jump isolation. Modified SB_inventoryUIController.cs, SB_NetworkInventory.cs and CoreInputHandler.cs. Zero compilation errors; previous NullReferenceException not observed on initialization or shutdown. Three known OnLand receiver runtime errors from SB_Female_Outfit_01 during JumpLand remain open. Play Mode exited. Next proposed step: 8.3 cross-storage transfers.

- Steps 8.3–8.8: sequential single-Host validation passed for bidirectional backpack/vest transfers, pouch moves, stack splitting/merging, equipment restrictions and dynamic capacity, hotbar assignment and personal G-hover transfers. Quick transfer chooses first compatible available cell in other personal storage; external priority undecided. Full destinations and stale requests rejected without loss. Full regression passed including movement/jump with inventory open, Space rotation, selection and shutdown. Modified SB_Inventory.cs, SB_InventoryGrid.cs, SB_NetworkInventory.cs and SB_inventoryUIController.cs. Zero compilation errors; two known JumpLand/OnLand errors remain. Previous null reference did not recur. Play Mode off. Remote-client validation deferred. Proposed next phase: external loot containers and interaction.

## December 10 — World interaction and looting
- Phase 3.5.5 Steps 1–8 passed reported sequential single-Host checks: interaction prompts and permissions, controlled pickups, fixed-content server-owned crate, external grid UI, bidirectional transfers, rotation/merging, external G-hover routing (backpack then compatible vest; personal items to open crate), session revocation on close/range loss, stale request rejection and personal inventory regression.
- Added SB_NetworkInteractable.cs (integrated with existing Blocks interaction; earlier compiled component documented historically), SB_WorldItemPickup.cs, SB_LootContainer.cs, SB_BandagePickup.prefab and SB_SupplyCrate.prefab. Prefabs tested as runtime spawns; available for scene placement. Updated InteractionAddon.cs, CoreInputHandler.cs, SB_Inventory.cs, SB_InventoryGrid.cs, SB_NetworkInventory.cs and SB_inventoryUIController.cs.
- Zero compilation errors; known JumpLand/OnLand runtime error remains. Prior null reference not observed. Play Mode off; remote-client validation deferred. Proposed next phase: weighted loot tables and capacity-aware automatic loot sources. Maintain UI presentation separate from gameplay logic for future polish.

## December 10 — Loot generation
- Phase 3.5.6 Steps 1–8 passed reported sequential single-Host checks. Item rarity and non-negative base value added, existing assets preserved. Weighted loot tables and fixed/random/mixed containers tested: weight-3 entry won 1,520 of 2,000 seeded rolls, valid quantity bounds and invalid-row exclusion verified; reopening does not reroll.
- Automatic sources route backpack then compatible vest; partial capacity accepted 18 of 24 rolled units without loot UI or physical overflow. One-time and timed sources reject duplicate claims; timed crates replenish with fresh item IDs. Current valid zero-fit search spends cycle, partial remainder discarded, empty crates accessible, one-time depletion lasts spawned lifetime. Retry, empty-close and restart persistence policies undecided.
- Tools → StreetBound → Loot Tables editor tested with saved 25%/75% probabilities and invalid row exclusion. Added SB_LootTable.cs, SB_AutomaticLootSource.cs, SB_LootCycleInteractable.cs, SB_LootTableEditor.cs. Updated SB_ItemDefinition.cs, SB_Inventory.cs, SB_InventoryGrid.cs, SB_LootContainer.cs and SB_NetworkInventory.cs.
- Regression passed; zero compilation errors; final Console clear, known JumpLand/OnLand error reproduced during jump tests. Temporary test assets removed; Play Mode off. Remote-client validation deferred. Next proposed phase: health and consumables after loot lifecycle decisions.

## December 10 — Health and damage foundation
- Phase 3.5.7 Steps 1–4 passed reported single-Host checks. Grid/slot capacity confirmed; no physical item weight. Visible loot fields renamed Relative Spawn Chance with probabilities preserved.
- Reused Blocks Health with server-written current/max values. Host verified max 125, zero/max clamping, invalid damage rejection, owner-list Health spoof rejection, and Tools → StreetBound → Testing → Apply 25 Damage to Host. Zero health leaves player active pending death implementation.
- Modified SB_LootTable.cs, SB_LootTableEditor.cs, SB_LootTableEntryDrawer.cs, CoreStatsHandler.cs, [BB] CorePlayer.prefab and SB_HealthDamageTester.cs. Backpack/vest capacity, crate transfers, merging, initialization and shutdown passed. Zero final Console errors; Play Mode off. OnLand issue deferred. Remote-client validation outstanding.


## December 10 — Developer Console V1 completed
Developer Console V1: reported single-Host validation passed for configurable F10 UI Toolkit panel, authorized local Editor Host commands, authorization revocation, player health/damage/heal/set/god mode, searchable five-item registry, capacity-aware grants, compatible test equipment, confirmed inventory clearing, marked test loot source inspection/reset/regeneration and shutdown with panel open. Settings: Assets/_StreetBound/Developer/Editor/SB_DeveloperConsoleSettings.asset; layout/style: SB_DeveloperConsole.uxml and .uss. Extensions use RegisterSection and RunCommand. Player-build exclusion implemented but standalone build validation pending. Zero final Console errors; Play Mode off.

## Combat and survival — Phase 3.5.7 and 3.6 Steps 1–13
- All checkpoints compiled and passed reported single-Host tests; Play Mode off. SB_PlayTest loop: equip test backpack via F10, loot crate, equip pistol, 2 selects pistol, R reloads, right mouse aims, left mouse fires/interacts outside aim, 1–6 hotbar, X cancels bandaging/reloading.
- Final run preserved transferred item instances, loaded six rounds, damaged target, consumed exactly one bandage on successful heal. Death blocked combat, movement, interaction and use; development respawn preserved equipment, inventory and five remaining magazine rounds. Invalid requests, duplicate use, cancellation, vest protection, god mode, developer authorization and shutdown passed.
- Configuration: SB_BandageHealing.asset (healing/duration), SB_PistolWeapon.asset and item definitions (damage, fire rate/mode, magazine, ammo, reload, range, spread, recoil, held model, eligible armor reduction); [BB] CorePlayer.prefab (inputs, aim limits, held placement, development respawn delay/location); SB_PlayTest.unity and CoreHUD.uxml/.uss (fixtures, target health/placement, HUD presentation).
- Modified CoreStatsHandler.cs, CorePlayerState.cs, CoreInputHandler.cs, CoreHUD.cs, InteractionAddon.cs, SB_ItemDefinition.cs, SB_Inventory.cs, SB_InventoryItem.cs, SB_NetworkInventory.cs, SB_inventoryUIController.cs, SB_DeveloperConsole.cs, [BB] CorePlayer.prefab, SB_PlayTest.unity, and bandage/pistol/vest item assets.
- Added SB_ConsumableEffect.cs, SB_ConsumableUse.cs, SB_WeaponConfiguration.cs, SB_PlayerCombat.cs, SB_ServerCombatDamage.cs, SB_SurvivalLifecycle.cs, SB_CombatTestTarget.cs, SB_DeveloperCombatTools.cs and two configuration assets.
- Zero compilation errors; one known JumpLand/OnLand runtime error in final Console. Weapon/armor values are playtest baselines. Production death and respawn rules and remote-client validation remain open. Next recommended checkpoint: creator playtest before economy and merchants.


## Configuration Manager V1 completed
Configuration Manager V1: Tools → StreetBound → Configuration Manager; 36 discovered sources across Content, Gameplay, World, Economy (reserved), Systems. Automatic provider registration, asset import/rename/move/delete discovery, search/filter/sort, unique targets, original-asset editing, Undo/Redo and disk persistence verified. Creation supports items, loot tables, consumable effects and weapons; duplicated items receive fresh IDs. Active Input System Tab/G bindings and walk/jump stamina costs (3/10 defaults) exposed; legacy fallback unchanged. Component discovery covers supported prefabs and loaded scenes. No permanent loot table found; temporary fixtures removed. Single-Host combat/inventory regression passed; zero final errors, one editor WebSocket warning. Full process restart, large-catalog performance and remote-client validation not exercised. Editor extension: ISBConfigurationProvider, example SB_ItemConfigurationProvider, Providers.md under Assets/_StreetBound/Editor/ConfigurationManager/.
Added SB_ConfigurationManager.cs, Manager.uss, SB_ConfigCatalog.cs, SB_GameConfigurationProvider.cs, SB_ConfigImportListener.cs, SB_ConfigBrowser.cs and Providers.md. Modified SB_inventoryUIController.cs, WalkAbility.cs and JumpAbility.cs. Play Mode off. Creator combat playtest also reported successful; network object destruction warning needs investigation before multiplayer validation.

## December 10 evening — creator review and production closeout
- Creator personally tested the combat/survival loop and reported all tested mechanics worked. Screenshot showed Netcode warning: Destroying in-scene network objects can lead to unexpected behavior; recommends NetworkObject.Despawn(false). Responsible object and lifecycle not yet identified.
- Configuration Manager refinement screenshots confirm visible editable item identity fields and grouped settings, weapon general settings and combat foldouts, Jump Ability stamina cost 10 and landing cooldown 0.2 s, Bandage Healing 25 and duration 2 s, supply crate activation/range 3 m/priority/prompt and contents/replenishment foldouts. Create menu offers item definition, loot table, consumable effect and weapon configuration. Panel Settings intentionally redirects to Inspector. Dedicated Player Controls page was not visible; Gameplay Input System Actions entry exists. Screenshot review does not establish saved edits or full regression for the refinement.
- Proposed final manager refinement: dedicated grouped Player Controls page with existing authoritative bindings, conflict detection/context handling, restore defaults, relevant item fields with advanced override, stable ID protection, thumbnails, shorter paths, eliminate unnecessary horizontal scrolling, persistent Loot Tables category even when empty. Prompt prepared; no completion report received. Resume here before economy.
- Production organization: separate private asset board, individual model tasks and category master lists, dedicated UI backlog, production index linked from README. Asset backlog incomplete after rate limits/connection failure; final UI categories pending reconciliation. No local Unity folders moved. Asset naming convention proposed, not a bulk rename mandate.
- Standing requirements: all appropriate tunables configurable, easy to find/use in central manager, automatic asset discovery and provider registration for new systems, UI presentation separate, no physical item weight or manual inventory-to-ground dropping. No changes to production death/respawn or loot lifecycle policy approved.

## December 11 review — character history and experimental rollback
- Backfilled December 8–9 clothing weighting and deformation corrections in the [character checkpoint](Character-Checkpoint-2026-12-09.md). Creator deferred visual polish for gameplay; subsequent breathing-animation import experiment was unsuccessful and its Unity work was reportedly deleted. Earlier playback tests remain historical, not proof of current integration.

## December 20 — Development direction and economy evidence review
- Creator is exploring private multiplayer for family and friends first, with full live multiplayer later. Businesses must not be operated by players; NPC-operated businesses with player share ownership remain the design direction. Exact player count, hosting, NPC scope and rollout are proposals, not approved implementation details. Preserve server authority.
- Recovered December 11 conversation recap reports playable banking/ATMs and tested merchant cash/bank backend. Merchant UI, pawnshops, fences, selling, laundering, offline processing, fixtures, developer tools and regression remained pending in that recap. This is reported progress, not independently validated; exact test scope and configuration-manager refinement status require recovery. Creator requested the complete approved economy rather than a reduced prototype and fail-closed production authentication.
- Quaternius Downtown City MegaKit was evaluated for art fit; actual Unity import and locomotion integration are not established by the recovered record. December 8–9 character history remains in the existing checkpoint.

## December 24 — documentation reconciliation
- Reconciled the December 8–9 character work against the existing [character checkpoint](Character-Checkpoint-2026-12-09.md). The checkpoint already captures weighted clothing/deformation corrections, foot/shoe weight work, male/female rig preparation, standalone UAL1 foot-bend observation, walk/jog/sprint playback, the production Animator integration and its outstanding OnLand/remote-client checks. No duplicate checkpoint was created.
- Quaternius Downtown City MegaKit remains an evaluated asset option only. The recovered record does not confirm Unity import, scene placement, or locomotion integration; do not count it as imported or completed.
- December 11 recap: banking/ATMs were reported playable and merchant cash/bank backend reported tested. This remains conversation-reported evidence, not independently inspected or retested. Merchant UI, selling, pawnshops/fences, laundering, offline processing, test fixtures/tools and end-to-end regression remain outstanding.
- December 20 design direction: private multiplayer for family/friends before any later public scale-up; businesses are NPC-operated, not player-operated, while player share ownership remains desired. Hosting, player limits, NPC scope and rollout remain undecided. Preserve server authority.
- No Unity project files or runtime were inspected during this documentation reconciliation.
