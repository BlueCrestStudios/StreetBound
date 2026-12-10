# StreetBound — Game Mechanics & Feature Backlog

BlueCrest Studios | Updated 2026-12-10

Living design checklist, separate from development logs. This is not a claim that every feature is implemented. [x] means the stated narrow milestone is verified or implemented as described; [ ] means planned, incomplete or deferred. Proposed details remain subject to approval. Gameplay first: use Host testing, retain server authority, defer multiplayer integration/regression and visual polish.

## Core movement and player
- [x] Basic player spawning and movement prototype
- [x] Sprint/stamina initial Host test; stamina HUD hidden
- [ ] Fluid directional locomotion, crouch and crouch walking
- [ ] Simple sliding and limited omnidirectional movement
- [ ] Parkour: vaulting and mantling (proposed specifics)
- [ ] Health, damage, healing, consumables, death and respawning
- [ ] Animation/visual refinement (deferred)

## Inventory and items
- [x] Item definitions with unique IDs, names, descriptions, categories, dimensions, rotation, stack settings, sprite and world prefab fields
- [x] Inventory backend: unique instances, grid placement, move, transfer, stack, equip/unequip, removal and validation
- [x] Dynamic backpack 6×3 and two vest pouches; equipment removal tested on Host
- [x] Manual tester adds bandage to backpack
- [ ] Display actual items, names, stack counts and footprints (current)
- [ ] Selection, drag/drop, rotation, stacking, equipment interaction
- [ ] Hotbar assignment and usage
- [ ] Ground pickups and drops; world item spawning
- [ ] Inventory sprites, held/equipped models and world prefab integration
- [ ] Item rarity per definition; proposed Common/Uncommon/Rare/Epic/Legendary
- [ ] Editable base value per item; separate rarity, price and loot probability
- [ ] Item effects, condition/durability, trade permissions and legal/contraband classification (proposed)
- [ ] Inventory persistence and transaction validation

## Interactions, loot and security
- [ ] Universal interaction component
- [ ] Universal lootable GameObject component (SB_LootContainer concept), configurable name, grid dimensions, loot table, ownership and interaction range
- [ ] Fixed/random loot, reusable weighted loot tables, quantities and location-specific pools
- [ ] Configurable loot respawning; persistent personal storage
- [ ] Transfer items between container and player inventory
- [ ] Universal lockable component independent of loot containers
- [ ] Interactive skill-based lockpicking minigame, configurable difficulty, tool durability and breakage
- [ ] Fictional rotary dial safe cracking minigame, e.g. gas station backroom safe
- [ ] Key-based locks, keypad codes, electronic hacking (proposed)
- [ ] Search time, alarms, automatic relocking and crime triggers (proposed)

## Combat and equipment
- [ ] Weapons, ammunition, aiming, firing, reloading and damage
- [ ] Primary/secondary weapons, helmets, vests and backpacks integrated with gameplay
- [ ] Civilian self-defense limited to handguns during a robbery encounter
- [ ] Looting defeated opponents subject to role rules and balancing

## Roles, crime and police
- [ ] Civilian jobs, businesses and lawful income
- [ ] Criminal robberies, illegal markets and criminal progression
- [ ] Police response, investigation, arrests and consequences (design details pending)
- [ ] Roleplay robbery interactions with civilians; avoid unrestricted griefing
- [ ] Civilians may defend themselves during a robbery; successful defenders can loot defeated attackers (high risk/high reward)
- [ ] Group size limits; exact limits pending
- [ ] Gas station/store robbery: backroom safe, interactive puzzle, loot and escape; optional alarms
- [ ] Bank robbery objectives and vault security (proposed)
- [ ] Territory and reputation systems (proposed)
- [ ] Death/loot consequences and edge cases need full rules verification

## Economy, property and progression
- [ ] Earn, spend and persist in-game money
- [ ] Shops, buying/selling, merchant-specific multipliers and player trading
- [ ] Pawnshops and black markets (proposed)
- [ ] Jobs, rewards, progression and economic balancing
- [ ] Property/housing and personal storage
- [ ] Hotel or owned-home respawn choice (previously discussed; detailed rules pending)

## Vehicles and world
- [ ] Vehicle controller integration and playable driving
- [ ] Vehicle interaction and trunk inventories
- [ ] Original city integration, roads, shops, residences, banks and public services
- [ ] Road network tool persistence/regeneration improvements (verify current status)

## Developer toolkit
- [x] Existing Road Network Tool and ScriptableObject item definitions
- [ ] Central Item Creator / Item & Economy Editor: asset assignment, rarity, price, bulk balancing and validation
- [ ] Loot Table Editor
- [ ] Reusable loot, interaction, lock and crime-trigger components with Inspector configuration
- [ ] Reusable content prefabs and validation tooling

## Multiplayer and release (deferred)
- [x] Existing server-authoritative inventory architecture and owner-only storage dimensions
- [ ] Owner-only item state and validated interactions; prevent duplication
- [ ] Dynamic storage multiplayer isolation and regression of original 18 isolation checks
- [ ] Multiplayer integration of completed gameplay loop, dedicated server testing, persistence and security
- [ ] City playtests, pre-alpha, alpha, beta and release milestones

## Maintenance
Add newly agreed features here; mark implemented and tested separately in development records. Do not treat example prices, loot weights, lock difficulty or alarm timings as finalized balance. This initial backlog consolidates available discussions; older roadmap choices whose exact wording was not recoverable remain to be reconciled.
