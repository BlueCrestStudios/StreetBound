# StreetBound — Game Mechanics Dashboard

**BlueCrest Studios | Updated December 10, 2026**

[🟢 Implemented](#-implemented) · [🟡 Needs work](#-needs-work) · [🔴 Not started](#-not-started) · [⚪ Deferred](#-deferred)

| Status | Meaning |
|---|---|
| 🟢 IMPLEMENTED | The specific listed milestone is complete within its stated scope. Host-tested does not mean multiplayer-certified. |
| 🟡 NEEDS WORK | Prototype, backend, partial implementation or active development; remaining work is listed. |
| 🔴 NOT STARTED | Planned feature with no confirmed implementation in the available record. |
| ⚪ DEFERRED | Intentionally postponed. |

> **Current focus:** Phase 3.5.6 — reusable loot tables and automatic loot sources (proposed next phase). Phase 3.5.5 Steps 1–8 passed reported single-Host validation. Gameplay first; preserve server authority; multiplayer and visual polish deferred.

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
| Hotbar assignment (8.6) | Weapon slots mirror equipment; eligible item assignments follow instance across storage and clear on removal by merge; selection local. Actual item use pending. |
| Personal G-hover transfer (8.7) | First compatible available cell in other personal container; no click, no repeat/return loop within hold, full destination unchanged, stale requests rejected. External destination priority undecided. |
| Personal inventory regression (8.8) | Host selection, rendering, synchronization, cancellation, Space rotation, jumping and movement with inventory open, initialization and shutdown passed. Zero compilation errors; two known JumpLand/OnLand runtime errors remain. Remote-client testing deferred. |
| Universal interaction and prompts (3.5.5 Steps 1–2) | Integrated SB_NetworkInteractable with existing Blocks interaction and left-mouse binding; distance, availability and permission rejection; prompt hides on access loss. |
| Controlled world pickups (Step 3) | Pickup remains when storage unavailable, collected exactly once when space available; SB_BandagePickup prefab. |
| Fixed-content loot containers (Step 4) | SB_LootContainer server-owned grid with Inspector-configured stacks; SB_SupplyCrate prefab; weighted loot and persistence not implemented. |
| External inventory UI and transfers (Steps 5–6) | Existing grid renderer reused; rotated footprints, names, quantities; bidirectional dragging, rotation and merging; invalid placements and stale sessions rejected; session revoked on close/range loss. |
| External G-hover transfers (Step 7) | External to backpack first then compatible vest; personal to open crate; full destination unchanged; no bounce within hold; personal routing restored on close. |
| World interaction regression (Step 8) | Reported Host regression passed for previous inventory features, movement, jump, initialization and shutdown. Zero compilation errors; known OnLand runtime error remains; remote-client behavior untested. |

## 🟡 Needs work

| Feature | What exists | Remaining work |
|---|---|---|
| Player movement | Basic spawning and movement prototype | Complete movement gameplay and testing. |
| Sprint and stamina | Initial Host sprint test passed; stamina HUD hidden | Verify full stamina and movement behavior. |
| Crouch and directional locomotion | Movement foundation | Verify existing support and complete missing behaviors. |
| Inventory backend | Unique instances, placement, movement, transfer, rotation, stacking, equipment, removal and validation methods | Core personal/external interactions Host-tested; persistence, global ownership/security and remote-client validation remain. |
| Item sprites and world models | Asset fields exist | Controlled pickup prefab tested; inventory icons and held/equipped models remain. |
| Hotbar gameplay use | Assignment and local selection Host-tested | Weapon and consumable use integration remains. |
| Inventory network architecture | Server authority and owner-only capacity fields | Owner-only stored item view and validated transfer requests implemented in tested scope; broader duplication prevention, rate limits and remote-client validation remain. |
| Road Network Tool | Existing editor tool | Verify current capabilities and any outstanding persistence/regeneration improvements. |

## 🔴 Not started

Features below are planned or proposed, with no confirmed implementation in the available record. Exact balance and unapproved design details remain open.

### Player and combat
- [ ] Simple sliding and limited omnidirectional movement
- [ ] Parkour (vaulting/mantling proposed)
- [ ] Health, damage, healing, consumables, death and respawning
- [ ] Weapons, ammunition, aiming, firing, reloading and damage
- [ ] Primary/secondary weapon and protective equipment gameplay integration
- [ ] Future controlled world spawning and lifecycle integration; manual player inventory-to-ground dropping prohibited. Discard and death loot behavior undecided.
- [ ] Inventory persistence and transaction validation

### Item creation and economy
- [ ] Item rarity: proposed Common, Uncommon, Rare, Epic, Legendary
- [ ] Editable base monetary value per item, separate from rarity and spawn chance
- [ ] Item effects, durability/condition, trade permissions and legal/contraband classification (proposed)
- [ ] Earn, spend and persist in-game money
- [ ] Shops, buying/selling, merchant pricing multipliers and player trading
- [ ] Pawnshops and black markets (proposed)
- [ ] Jobs, rewards, progression and economic balancing
- [ ] Property/housing and personal storage
- [ ] Hotel or owned-home respawn choice (detailed rules pending)

### Interactions, loot and security
- [ ] Configurable loot interaction modes: open container UI, instant collection, smash-and-grab (e.g. jewelry display cases), search-and-collect and locked access. Automatic sources reference reusable loot pools, not populated inventories; generate items on interaction only when valid placement/stack capacity permits, with no overflow items or stored leftovers. Server-authoritative collection, depletion/respawn state and duplicate prevention. Define roll limits and no-space/retry policy during implementation.
- [ ] Randomized loot; weighted reusable loot tables, quantities and location-specific pools (fixed Inspector contents implemented).
- [ ] Configurable loot respawning and persistent personal containers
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
- [ ] Loot Table Editor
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
