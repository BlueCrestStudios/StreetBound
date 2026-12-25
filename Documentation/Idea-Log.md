# StreetBound — Creator idea log

Initial retrospective recorded 2026-12-03 from available prior discussions. Design intent only; implementation is unverified unless explicitly noted.

## SB-001 — Three-island city
- Origin: creator discussions, November 30, 2026.
- Design status: established direction; implementation unverified.
- One cohesive city across three islands. North island primarily residential. Right island denser, with alleys, buildings and shops. Two main banks, one on the left island and one in the northeast corner of the right island, with future civilian jobs in mind.
- Road network should be drivable and feel realistic, combining curved streets and squared blocks.
- Three main map exits: west, north (blocked by construction), southeast.
- Flat reference map should show roads and island shapes only, without buildings.

## SB-002 — Visual direction
- Origin: December 2–3 discussions.
- Design status: preferred direction; implementation unverified.
- Avoid excessively simplified low-poly city assets. Favor stylized geometry with greater environmental detail.
- December 5 refinement: simplified semi-realism with realistic proportions, natural balanced colors, selectively detailed geometry, clean natural daylight/soft shadows, believable materials and multiplayer-friendly performance. Subtle realistic textures are a provisional preference, not final. URP remains the chosen existing pipeline. Creator wants simple models to look realistic without excessive modeling labor; visual benchmark proposed, not confirmed created. Asset production deferred.

## SB-003 — Inventory interface
- Initial design status (December 3): not finalized.
- December 4 update: creator confirmed floating individual cells at 55% opacity, no enclosing panel/border or blur, backpack left of equipment on right side of screen, unavailable storage hidden; two wide weapon hotbar slots and four square item slots, numbered 1–6. Character movement, sprint and jump remain available while inventory is open; mouse-look and primary actions restricted. Smaller hotbar sizing remains flexible.
- Implementation status: static layout and selective input foundation reported working; dynamic storage, item interactions and bindings pending. See [current checkpoint](../Development/Inventory-Checkpoint-2026-12-04.md).

## SB-004 — In-game menu
- Design status: not finalized. StreetBound-specific specifications remain to be established.

## SB-005 — Studio branding
- Origin: December 2 discussion.
- Design status: Bluecrest selected; studio mark provisional.
- Studio name should support multiple games and connect to the creator's Sgt_BlueBird identity.

## SB-006 — Player movement and camera
- Origin: December 5 creator feedback. Design status: closer camera between centered third-person and over-the-shoulder, refined toward over-the-shoulder; shoulder swapping and Left Alt independent look specifically requested.
- Creator wants more dynamic movement than the initial basic controller. Q shoulder swap, hold Left Alt to look while running in original direction, release to return smoothly, reported working. Walk/jog/sprint control proposal pending; further crouch, vaulting and animation improvements remain proposals, not commitments. See [player checkpoint](../Development/Player-Checkpoint-2026-12-05.md).

- December 6–9 update: creator wants fluid directional movement, simple sliding and parkour; four-motion in-place locomotion blend accepted for now. Existing movement controller drives Speed; independent walk control, directional blending, crouch, slide and parkour remain future work. Female character integration is in progress, pending animation event and network checks. See [character checkpoint](../Development/Character-Checkpoint-2026-12-09.md).

## SB-007 — Vehicle handling and assets
- Origin: December 4–5 vehicle experiment. Creator wants less stiff handling and vehicles consistent with semi-realistic style; interest in original models due to difficulty finding suitable free cars. Custom assets and controller choice not finalized. MVC experiment ended and vehicle development deferred in favor of player feel. See player checkpoint for technical experiment details.

## SB-008 — Character visuals and modular outfits
- Origin: December 6–9 character development. Male and female Humanoid bases and separately rendered clothing; creator prefers distinct character movement and preserving original outfit materials. Female outfit test rig integrated into existing player prefab, original model retained as fallback. Final materials, customization, selection, clothing compatibility and male integration remain unverified or future work. See character checkpoint.

## New entries
Use a stable SB identifier, date, creator's idea, design status, implementation status, and unresolved questions. Append dated changes rather than erasing prior decisions. Proposed features remain separate until accepted.

## In-game developer tools — proposed December 10, 2026
- Creator requested in-game developer tools alongside Unity editor tooling. Proposed configurable developer panel with player health/damage, item grants, loot source inspection/reset, and diagnostics for existing systems; additional world, economy and vehicle controls as corresponding systems become available.
- Proposed F10 binding, not finalized. Developer-only actions must use authorized server-side commands and existing validated gameplay APIs; exclude or disable development actions in public production builds. UI presentation remains configurable. No manual inventory-to-ground dropping or physical weight system.
- Implementation not started; schedule a focused first version after the current consumables batch, subject to approval and available development capacity.


## December 10 — Developer Console V1 completed
Developer Console V1: reported single-Host validation passed for configurable F10 UI Toolkit panel, authorized local Editor Host commands, authorization revocation, player health/damage/heal/set/god mode, searchable five-item registry, capacity-aware grants, compatible test equipment, confirmed inventory clearing, marked test loot source inspection/reset/regeneration and shutdown with panel open. Settings: Assets/_StreetBound/Developer/Editor/SB_DeveloperConsoleSettings.asset; layout/style: SB_DeveloperConsole.uxml and .uss. Extensions use RegisterSection and RunCommand. Player-build exclusion implemented but standalone build validation pending. Zero final Console errors; Play Mode off.

## Central StreetBound Configuration Manager — proposed
Creator requires configurable tools to be easy to find and use. Proposed Tools → StreetBound → Configuration Manager with searchable system categories, existing asset/editor links, clear labels/units/tooltips, validation, safe asset creation and duplication, and extensible registration for future systems. Reuse existing data; no parallel settings store. Initial scope: inventory, items, loot, health, weapons, equipment, controls, UI and developer settings where available. Economy and future systems register as implemented. Implementation pending.

### Configuration Manager implementation update (December 10 milestone; reconciled December 15)
V1 is implemented and reported Host-tested: 36 discovered sources, automatic providers, original-source editing, Undo/Redo and disk persistence. The preceding proposal is historical. Dedicated Player Controls, context-sensitive item fields, stable ID protection and final usability regression remain unverified; full restart and large-catalog validation are outstanding. See [development log](../Development/Development-Log.md) and [known issues](../Development/Known-Issues.md).

## December 20 — private multiplayer and business operation direction
- Creator is considering a private multiplayer phase for family and friends before a later full live-multiplayer release. This is a rollout direction, not an implementation commitment; hosting model, player cap, costs and schedule remain undecided.
- Businesses must not be operated by players. NPC-operated businesses are the required direction; player ownership through shares remains desired. Keep business operations and economy authoritative on the server. Do not create player-managed merchant operations.
- Status: design direction recorded; implementation not started/verified. Preserve the complete approved economy rather than reducing it to a smaller prototype.

## December 24 — asset and character status clarification
- December 8–9 clothing, rigging, foot troubleshooting and locomotion playback are already documented in [Character-Checkpoint-2026-12-09.md](../Development/Character-Checkpoint-2026-12-09.md). Standalone clip playback is not equivalent to completed production character integration.
- Quaternius Downtown City MegaKit was evaluated for suitability; actual Unity import and scene integration remain unconfirmed.
