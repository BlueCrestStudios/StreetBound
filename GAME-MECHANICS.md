# StreetBound — Game Mechanics Dashboard

**BlueCrest Studios | Updated December 10, 2026**

[🟢 Implemented](#-implemented) · [🟡 Needs work](#-needs-work) · [🔴 Not started](#-not-started) · [⚪ Deferred](#-deferred)

| Status | Meaning |
|---|---|
| 🟢 IMPLEMENTED | The specific listed milestone is complete within its stated scope. Host-tested does not mean multiplayer-certified. |
| 🟡 NEEDS WORK | Prototype, backend, partial implementation or active development; remaining work is listed. |
| 🔴 NOT STARTED | Planned feature with no confirmed implementation in the available record. |
| ⚪ DEFERRED | Intentionally postponed. |

> **Current focus:** Creator combat playtest passed; Configuration Manager V1 Host regression passed and refinement screenshots show editable properties. Verify final manager refinement before economy and merchants. Netcode destruction warning, production death/respawn and remote-client validation remain open.

## 🟢 Implemented

| Feature / milestone | Verified scope |
|---|---|
| Item definition asset fields | IDs, names, categories, descriptions, dimensions, rotation, stack settings, sprite and world prefab references exist. |
| Dynamic backpack grid | 6 × 3 cells appeared on Host. |
| Dynamic vest pouch grid | Two pouches appeared on Host. |
| Dynamic storage removal | Both backpack and vest cells disappeared on Host. |
| Manual storage tester | Equip backpack, equip vest, remove test equipment; add bandage action compiled and worked on Host. |
| Inventory opening and closing | Existing Tab handling, local player detection and selective input blocking in UI controller. |
| Owner-only capacity variables | Server-writable backpack columns/rows and vest pouch count implemented. |
| Stored item synchronization and display (Step 6) | Reported Host validation: owner-only server-written item list; names, quantities, placement, rotation and vest pouches render correctly; same-capacity stack update and one label per item confirmed. Zero Console errors; remote-client replication not tested. |
| Inventory item selection (Step 7) | Reported single Host test: instance-ID selection, full footprint including rotated multi-cell hit testing, vest selection, empty-cell/close/removal clearing, stack update retains selection; zero Console errors. |
| Backpack drag and drop (Step 8.1) | Reported single Host validation: translucent cell-snapped preview, preserved cursor offset and rotated footprint, valid/invalid placement feedback, server validation of ownership, identity, source state and destination, cancellation outside backpack/on close, stack quantity preserved. Stale positions, unknown IDs and vest IDs rejected. Zero final Console errors. Remote-client validation deferred. |
| Backpack item rotation (Step 8.2) | Reported Host validation: Spacebar rotates once per press, respects canRotate, updates preview and cursor anchor, validates and commits position/rotation atomically, preserves identity/quantity/selection and cancellation. Jump suppressed during drag and works otherwise. Zero compilation errors; previous null reference not observed on initialization/shutdown. Three existing landing-event runtime errors remain. |
| Cross-storage transfers (8.3) | Host-tested backpack-to-vest, vest-to-backpack and pouch-to-pouch moves; identity/quantity preserved; occupied/incompatible destinations rejected. |
| Stack splitting and merging (8.4) | Quantity selector creates split instance; merge preserves receiving ID and stack maximum; remainder retained; full storage and stale requests safe. |
| Equipment interaction (8.5) | Pistol slot restrictions, filled vest removal blocked, empty vest capacity removed/restored on unequip/re-equip. |
| Hotbar assignment (8.6) | Weapon slots mirror equipment; eligible item assignments follow instance across storage and clear on removal by merge; selection local. Weapon/consumable use subsequently Host-tested. |
| Personal G-hover transfer (8.7) | First compatible available cell in other personal container; no click, no repeat/return loop within hold, full destination unchanged, stale requests rejected. External routing subsequently Host-tested: backpack then vest. |
| Personal inventory regression (8.8) | Host selection, rendering, synchronization, cancellation, Space rotation, jumping and movement with inventory open, initialization and shutdown passed. Zero compilation errors; two known JumpLand/OnLand runtime errors remain. Remote-client testing deferred. |
| Universal interaction and prompts (3.5.5 Steps 1–2) | Integrated SB_NetworkInteractable with existing Blocks interaction and left-mouse binding; distance, availability and permission rejection; prompt hides on access loss. |
| Controlled world pickups (Step 3) | Pickup remains when storage unavailable, collected exactly once when space available; SB_BandagePickup prefab. |
| Fixed-content loot containers (Step 4) | SB_LootContainer server-owned grid with Inspector-configured stacks; SB_SupplyCrate prefab; Randomized loot subsequently Host-tested; restart persistence remains pending. |
| External inventory UI and transfers (Steps 5–6) | Existing grid renderer reused; rotated footprints, names, quantities; bidirectional dragging, rotation and merging; invalid placements and stale sessions rejected; session revoked on close/range loss. |
| External G-hover transfers (Step 7) | External to backpack first then compatible vest; personal to open crate; full destination unchanged; no bounce within hold; personal routing restored on close. |
| World interaction regression (Step 8) | Reported Host regression passed for previous inventory features, movement, jump, initialization and shutdown. Zero compilation errors; known OnLand runtime error remains; remote-client behavior untested. |
| Item rarity and base monetary value (3.5.6 Steps 1–2) | Five rarity levels, non-negative value; existing serialized assets preserved with Common/zero defaults; weights independent. |
| Weighted loot tables and randomized containers (Steps 3–4) | Reusable tables; fixed/random/mixed modes. Seeded 2,000-roll test: weight 3 won 1,520 times versus weight 1 at 480; quantities bounded, invalid entries excluded, reopening did not reroll. |
| Automatic loot and replenishment (Steps 5–6) | Backpack then compatible vest; partial capacity accepted 18 of 24 rolled units; no loot UI or physical overflow. Duplicate claims rejected; timed crates replenished with fresh IDs. Current implementation spends cycle on valid zero-fit search and discards partial remainder. Retry policy and persistence across restarts undecided. |
| Loot Table Editor (Step 7) | Tools → StreetBound → Loot Tables; asset creation/editing, rarity/value and normalized probabilities; saved 25%/75% test and invalid-row exclusion verified. |
| Loot generation regression (Step 8) | Reported Host checks passed for pickups, transfers, stacks, equipment, hotbar, rotation, quick transfer, movement, jump and shutdown. Zero compilation errors; final Console clear, known OnLand error reproduced during jump testing. Temporary test assets removed; remote-client validation deferred. |
| Inventory capacity audit (3.5.7 Step 1) | Entirely grid/slot based; no physical carrying weight. Visible loot probability fields renamed Relative Spawn Chance; 3 of 4 remains 75%. |
| Health and damage foundation (Steps 2–3) | Existing Blocks Health reused with server-written current/max values; configured max 125, bounds clamping, invalid damage and owner-list Health spoof rejection verified on Host. Developer tool applies exactly 25 damage. Zero health leaves player active pending death system. |
| Health foundation regression (Step 4) | Backpack/vest capacity, crate transfers, stack merging, initialization and shutdown passed; zero final Console errors. Client permissions checked on Host only. |

| Developer Console V1 | Developer Console V1: reported single-Host validation passed for configurable F10 UI Toolkit panel, authorized local Editor Host commands, authorization revocation, player health/damage/heal/set/god mode, searchable five-item registry, capacity-aware grants, compatible test equipment, confirmed inventory clearing, marked test loot source inspection/reset/regeneration and shutdown with panel open. Settings: Assets/_StreetBound/Developer/Editor/SB_DeveloperConsoleSettings.asset; layout/style: SB_DeveloperConsole.uxml and .uss. Extensions use RegisterSection and RunCommand. Player-build exclusion implemented but standalone build validation pending. Zero final Console errors; Play Mode off. |

| Consumables, hotbar activation and health HUD (3.6 Steps 1–3) | Configurable bandage healing and duration; successful healing consumed exactly one bandage, invalid and duplicate use/cancellation tested. Hotbar activation and health HUD integrated. |
| Weapon configuration and combat (Steps 4–8) | Configurable weapon attributes, equipment, aiming, firing, ammunition/reloading, damage and armor. Host loop loaded six rounds and damaged test target; cancellation, invalid requests, vest protection and god mode passed. |
| Death and development respawn (Steps 9–10) | Death blocked combat, movement, interaction and item use. Development respawn restored health and controls while preserving equipment, inventory and remaining five magazine rounds. Production consequences and respawn rules unresolved. |
| Combat test fixtures and developer tools (Steps 11–12) | SB_PlayTest target and supply fixtures; developer combat tools integrated; authorization verified. |
| Combat and survival regression (Step 13) | All checkpoints compiled and passed reported single-Host testing. Zero compilation errors; final Console recorded one known JumpLand/OnLand error. Play Mode off. Remote-client validation pending. |

| Configuration Manager V1 | Configuration Manager V1: Tools → StreetBound → Configuration Manager; 36 discovered sources across Content, Gameplay, World, Economy (reserved), Systems. Automatic provider registration, asset import/rename/move/delete discovery, search/filter/sort, unique targets, original-asset editing, Undo/Redo and disk persistence verified. Creation supports items, loot tables, consumable effects and weapons; duplicated items receive fresh IDs. Active Input System Tab/G bindings and walk/jump stamina costs (3/10 defaults) exposed; legacy fallback unchanged. Component discovery covers supported prefabs and loaded scenes. No permanent loot table found; temporary fixtures removed. Single-Host combat/inventory regression passed; zero final errors, one editor WebSocket warning. Full process restart, large-catalog performance and remote-client validation not exercised. Editor extension: ISBConfigurationProvider, example SB_ItemConfigurationProvider, Providers.md under Assets/_StreetBound/Editor/ConfigurationManager/. |

## 🟡 Needs work

| Feature | What exists | Remaining work |
|---|---|---|
| Player movement | Basic spawning and movement prototype | Complete movement gameplay and testing. |
| Sprint and stamina | Initial Host sprint test passed; stamina HUD hidden | Verify full stamina and movement behavior. |
| Crouch and directional locomotion | Movement foundation | Verify existing support and complete missing behaviors. |
| Inventory backend | Unique instances, placement, movement, transfer, rotation, stacking, equipment, removal and validation methods | Core personal/external interactions Host-tested; persistence, global ownership/security and remote-client validation remain. |
| Item sprites and world models | Asset fields exist | Controlled pickup prefab tested; inventory icons and held/equipped models remain. |
| Hotbar gameplay use | Weapon selection and consumable activation Host-tested | Additional item effects, input and remote-client validation. |
| Inventory network architecture | Server authority and owner-only capacity fields | Owner-only stored item view and validated transfer requests implemented in tested scope; broader duplication prevention, rate limits and remote-client validation remain. |
| Configuration Manager refinement | Editable fields visible in creator screenshots; no dedicated Player Controls page visible | Verify final refinement, context-sensitive item fields, stable IDs, empty Loot Tables category, restart persistence and scale. |
| Road Network Tool | Existing editor tool | Verify current capabilities and any outstanding persistence/regeneration improvements. |

## 🔴 Not started

Features below are planned or proposed, with no confirmed implementation in the available record. Exact balance and unapproved design details remain open.

### Player and combat
- [ ] Simple sliding and limited omnidirectional movement
- [ ] Parkour (vaulting/mantling proposed)
- [ ] Production death consequences and respawn rules; development death/respawn and healing Host-tested.
- [ ] Combat balancing, additional weapon content and remote-client validation; core weapon loop Host-tested.
- [ ] Primary/secondary weapon and protective equipment gameplay integration
- [ ] Future controlled world spawning and lifecycle integration; manual player inventory-to-ground dropping prohibited. Discard and death loot behavior undecided.
- [ ] Inventory persistence and transaction validation

### Item creation and economy
- [ ] Item effects, durability/condition, trade permissions and legal/contraband classification (proposed)
- [ ] Earn, spend and persist in-game money
- [ ] Shops, buying/selling, merchant pricing multipliers and player trading
- [ ] Pawnshops and black markets (proposed)
- [ ] Jobs, rewards, progression and economic balancing
- [ ] Property/housing and personal storage
- [ ] Hotel or owned-home respawn choice (detailed rules pending)

### Interactions, loot and security
- [ ] Integrate automatic loot with destructible displays, search animations and locked access; capacity-aware automatic collection already Host-tested. No stored leftover items or physical overflow.
- [ ] Loot lifecycle policy and persistent personal containers: decide zero-fit retries, empty crate access, and depletion persistence across server restarts. Timed and one-time spawned-lifetime cycles implemented.
- [ ] Remote-client validation and request rate-limit audit for G-hover transfers; personal and external Host routing implemented.
- [ ] Universal lockable component independent of loot containers
- [ ] Interactive skill-based lockpicking with difficulty and tool durability/breakage
- [ ] Fictional rotary dial safe cracking minigame, including gas station backroom safes
- [ ] Key-based locks, keypad codes and electronic hacking (proposed)
- [ ] Search duration, alarms, relocking and crime triggers (proposed)

### Civilian, criminal and police gameplay
- [ ] Civilian jobs, businesses and lawful income
- [ ] Criminal robberies, illegal markets and criminal progression
- [ ] Police response, investigation, arrests and consequences (details pending)
- [ ] Roleplay robbery interactions with civilians; prevent unrestricted griefing
- [ ] Civilian handgun-only self-defense during robbery encounters
- [ ] Successful civilian defenders may loot defeated attackers (high risk/high reward)
- [ ] Group size limits (exact limits pending)
- [ ] Gas station/store robbery: backroom safe, interactive puzzle, loot, escape and optional alarms
- [ ] Bank robbery objectives and vault security (proposed)
- [ ] Territory and reputation (proposed)
- [ ] Death/loot consequences and edge cases (rules pending verification)

### Vehicles and world
- [ ] Vehicle controller integration and playable driving
- [ ] Vehicle interaction and trunk storage
- [ ] Original city integration: roads, shops, residences, banks and public services

### Developer tools
- [ ] Central StreetBound Item & Economy Editor: asset assignment, rarity, pricing, bulk balancing and validation
- [ ] Reusable loot, interaction, lock and crime-trigger components with Inspector configuration
- [ ] Reusable content prefabs and validation tooling

## ⚪ Deferred

| Feature | Reason |
|---|---|
| Dynamic storage multiplayer isolation | Gameplay-first development decision. |
| Regression of original 18 isolation checks | Retest during multiplayer validation. |
| Multiplayer integration and dedicated server testing | After playable gameplay loop; retain current authoritative architecture. |
| Multiplayer persistence/security verification | After core interaction integration. |
| Animation refinement, modeling and graphics polish | Gameplay first. |
| City playtests, pre-alpha, alpha, beta and release milestones | Later development stages. |

## Maintenance rules

- Move a feature between sections as its verified status changes; do not duplicate it.
- Split broad features into narrow completed milestones when only part is done.
- Mark fully implemented only when its stated acceptance scope is satisfied; record outstanding multiplayer testing separately.
- Keep the current focus at the top, and development logs as the evidence trail.
- Do not treat example prices, loot weights, lock difficulty or alarm times as final.
- This consolidates available discussions; older decisions not fully recoverable and unverified existing implementation must be reconciled before asserting completion.
