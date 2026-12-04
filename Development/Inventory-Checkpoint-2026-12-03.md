# StreetBound development checkpoint — December 3, 2026
BlueCrest Studios | Unity 6.3 LTS (6000.3.18f1), URP, Netcode for GameObjects
Status is based on developer-reported results and conversation history; local Unity source was not independently inspected.

**Historical snapshot:** Superseded for resume instructions by the [December 4 checkpoint](Inventory-Checkpoint-2026-12-04.md). The status below reflects December 3, not current progress.

## Original resume point: Phase 3.5.2
SB_NetworkInventory.cs exists in the existing Networking folder and compiled without errors. It has NOT been attached to the player prefab. Open SB_PlayTest outside Play Mode, select NetworkManager and identify the configured player prefab (verify Inspector before editing). Attach only after verifying the correct prefab; test server-side initialization and then two independent clients. Disable tester Run On Start settings and save the scene. Do not modify unrelated working scripts.

## Technical foundation
- StreetBound1 project; SB_PlayTest is a 300 × 300 m sandbox, NOT final city. SB_City_Prototype preserved. 1 Unity unit = 1 m.
- Windows IL2CPP and dedicated server modules; StreetBound_Server build profile uses SB_PlayTest. SB_DedicatedServerBootstrap starts server in UNITY_SERVER outside Editor, targets 30 fps and yields before starting NGO server.
- CoreDirector.Awake early return after singleton setup in dedicated build was introduced to avoid audio mixer exception. Dedicated startup and one client connection/movement reported working; remaining shader/resource warnings, concurrent clients and security pending. Port 7777 conflict if standalone server and host run simultaneously.
- SB_NetworkInteractable compiled; caller ownership, distance and cooldown validation designed; runtime interaction/door verification pending.

## World and roads
- Three islands form one city: residential north, denser eastern island with shops and northeast bank, western bank; west, north (construction-blocked), southeast exits. Final city dimensions TBD.
- SB_RoadGenerator V1.3: spline-based road/sidewalk/curb meshes, junction openings and trims, live edits.
- SB_RoadNetworkTool V2.0: unified planar distance-field mesh, markings, baked assets under World/Roads/Generated, bake-state component disables original sources. Restore using tool, not by deleting baked root manually. Generation, intersections, rounded sidewalks, markings, collisions reported working.
- V2.1 SB_RoadPresetsTool: main 10 m road/2.5 m sidewalks, secondary 8/2, residential 6/1.5, alley 4/no sidewalks. Residential preset verified.
- V2.2 network tool: preserve per-generator widths, multi-spline support (shared dimensions), improved crosswalk spacing, width-based road markings, T-junction opposite-side protection, selective smoothing and spatial indexing. Accepted as-is; exact final compile/runtime regression not independently confirmed. Road work paused.

## UI and design decisions
- BlueCrest splash, initialization, live 3D main menu, server browser, loading progress/tips, translucent right-side pause menu planned, not confirmed implemented.
- Inventory uses floating, individually translucent cells on right, no enclosing panel or gameplay blur; grounded style, not neon/cyberpunk. Better gear expands visible inventory footprint.
- Size-based grid, rotation with R, stacking, drag/drop, hover and placement feedback planned. Tab toggles, Esc closes. Exactly six always-visible bottom-center hotbar slots (keys 1–6); references to existing items, not extra storage.
- Five equipment slots: primary, secondary, helmet, vest, backpack. No weight system. Cosmetic clothing outside item inventory. No backpack = no main grid; no vest = no pouches. Unavailable cells hidden. Higher-tier capacities provisional (backpacks 18/24/36/48 cells, vest 2/4/6/8 pouches).
- Future arrest/death mechanics deferred: legally purchased equipment retained on arrest, illegal/stolen goods confiscated, legal weapons temporarily unavailable in prison; criminal-caused death loses gear; police-caused death unresolved.

## Inventory implementation
Under Assets/_StreetBound/Scripts/InventorySystem:
- SB_ItemDefinition.cs: ScriptableObject item blueprint; ID, name, category, icon Sprite, world prefab, dimensions, rotation, stack limit, equipment slot, backpack dimensions, vest pouches, hotbar eligibility.
- SB_InventoryItem.cs: individual instance with GUID, quantity, position, rotation, stack operations; regular serializable C# class.
- SB_InventoryGrid.cs: placement, movement, rotation, overlap and boundary checks, auto placement, find/remove, merge stacks, capacity and safe resize.
- SB_Equipment.cs: five slots, category and slot checks, no overwrite, capacity derived from equipped definitions.
- SB_Inventory.cs: coordinates backpack grid, independent 1×1 vest pouches and equipment; add/move/transfer/remove, equip/unequip, same-container stacking, rollback, change event. Empty gear required before removal; no storage inside itself; backpack-first auto placement. These are provisional safety rules.
- Testing/ contains SB_InventoryTester.cs, SB_EquipmentTester.cs, SB_PlayerInventoryTester.cs. Components on SB_InventoryTest in SB_PlayTest; use context menu or Run On Start as needed.
- ItemDefinitions assets: ITEM_Bandage (1×1, stack 5, hotbar), ITEM_Pistol (2×1, rotate, secondary, hotbar), ITEM_Ammo_9mm (1×1, stack 60), ITEM_Backpack_Tier1 (3×3 item, 6×3 storage), ITEM_Vest_Tier1 (2×3 item, 2 pouches). Test balancing only. Icons/world prefabs not required yet.
- Folder organization: Scripts/InventorySystem, ScriptableObjects/ItemDefinitions, Prefabs/WorldItems, Prefabs/UI/InventoryPrefabs, Sprites/ItemIcons, Sprites/InventoryGraphics. Reuse existing Networking folder; do not create duplicates.

## Test results
- Grid and item definitions: 57/57 reported passed after correcting vest pouch count from initial failure.
- Equipment: 63/63 reported passed.
- Integrated player inventory: 80/80 reported passed.
- Total 200/200 local checks reported passed; no compilation errors reported for networking foundation.
- Not evidence of multiplayer security, complete coverage or persistence. Primary weapon and helmet positive equip tests pending.

## Networking foundation
SB_NetworkInventory.cs (existing Networking folder) derives from NetworkBehaviour. OnNetworkSpawn initializes independent SB_Inventory on server, subscribes to inventory changes, logs owner/capacity; trusted internal accessor checks server and spawn state. OnNetworkDespawn unsubscribes and discards inventory. Owner-only sync and RPCs not yet implemented. No starter equipment, persistence, or prefab attachment yet.

## Remaining work
1. Verify player prefab, integrate component, test host/dedicated and two-client isolation.
2. Implement server-owned item registry/ownership validation (current equipped items have no grid position, so cross-inventory reuse is a known risk); validate every RPC, rate limit, owner-only snapshots, stable item ID catalog. Test malicious or invalid requests and disconnect/reconnect.
3. Safe world pickup/drop, automatic stacking, stack splitting, cross-container stacking, gear swap, persistence; do not trust client quantities or item definitions.
4. Inventory UI, drag/drop, six-slot hotbar and equipment visual integration; test with networked players.
5. Resume playtest environment, gameplay systems, external playtest/security/optimization and community preparation before final city build.

## Development workflow
Developer controls design and implementation; AI provides technical guidance. One step at a time, complete replacement scripts, explain purpose and new concepts, test before adding dependencies. Preserve working systems; do not rename/move assets or create redundant folders without approval. Documentation is not a backup of local Unity project files.
