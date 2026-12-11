# StreetBound Production Index

**BlueCrest Studios | Studio command center**

Start here. This index links the authoritative records rather than duplicating entire backlogs.

## 1. Workspaces

| Resource | Purpose |
|---|---|
| [Development board](https://trello.com/b/W3gme0Il/streetbound-development) | Programming, gameplay systems, bugs and testing |
| [Asset production board](https://trello.com/b/Cm4N3NW3/streetbound-asset-production) | Models, textures, animations, UI, audio and environments |
| [Game mechanics dashboard](GAME-MECHANICS.md) | Verified implementation status and remaining mechanics |
| [Roadmap](ROADMAP.md) | Long-term development direction |
| Unity project: StreetBound1 | Actual game implementation; this documentation repository is not a Unity project backup |

## 2. Current production focus

- Last reported completed checkpoint: Configuration Manager V1, 36 sources and single-Host regression passed.
- Next resume checkpoint: verify final Configuration Manager refinement (dedicated Player Controls, context-sensitive fields, stable IDs, visual cleanup and empty Loot Tables category); then economy and merchants. Creator combat playtest passed; Netcode destruction warning requires investigation.
- First playable objective: a basic gas station robbery, loot collection, escape and sale of loot.
- Asset priority: reusable gas station exterior/interior, storage props, starter equipment, item icons and collectible items.
- Pending organizational work: expand individual asset backlog, finish UI asset categories, complete remaining configuration verification, and review existing assets before creating replacements.
- Multiplayer and dedicated-server regression, standalone build exclusion verification for developer tools, and visual polish remain outstanding.

For current implementation evidence, consult the [mechanics dashboard](GAME-MECHANICS.md) and [development log](Development/Development-Log.md). Do not infer completion from an assigned task.

## 3. Development and design records

| Document | Purpose |
|---|---|
| [Development log](Development/Development-Log.md) | Chronological implementation and validation |
| [Decision log](Development/Decision-Log.md) | Approved design decisions |
| [Idea log](Documentation/Idea-Log.md) | Proposed features and unresolved ideas |
| [Known issues](Development/Known-Issues.md) | Bugs and outstanding verification |
| [Changelog](CHANGELOG.md) | Recorded changes |
| [Technical foundation](Development/Technical-Foundation.md) | Architecture and project setup |
| [Road Network Tool](Development/Road-Network-Tool.md) | Road generation and baking |
| [Production and development standards](AGENTS.md) | Configurability, scope and implementation rules |

### Historical checkpoints

- [Inventory: December 3](Development/Inventory-Checkpoint-2026-12-03.md)
- [Inventory: December 4](Development/Inventory-Checkpoint-2026-12-04.md)
- [Player and camera: December 5](Development/Player-Checkpoint-2026-12-05.md)
- [Character integration: December 9](Development/Character-Checkpoint-2026-12-09.md)

These are historical references, not replacements for newer development records.

## 4. Asset production

Use the [asset board](https://trello.com/b/Cm4N3NW3/streetbound-asset-production) for the model backlog and dedicated UI Asset Backlog. Each asset should have a source file, reference, intended usage, license/source record and integration status. Distinguish decorative props, interactable props and collectible items. Review existing assets before creating duplicates.

Workflow: Backlog → Ready to Make → In Production → Ready for Unity → Integration & Testing → Finished.

The backlog is still being expanded; it is not an exhaustive inventory of finished or required assets. Keep active work to a small manageable queue.

## 5. Developer tools and configuration

| Tool or setting | Location / access | Verified scope |
|---|---|---|
| Configuration Manager V1 | Tools → StreetBound → Configuration Manager | Automatic discovery, original-asset editing, search and provider registration; 36 sources verified |
| Loot Table Editor | Unity: Tools → StreetBound → Loot Tables | Reusable loot tables, relative spawn chance, quantities and probability preview |
| Developer Console V1 | F10 in authorized local Editor Host | Player health, inventory grants/equipment, marked test loot sources |
| Developer Console settings | Assets/_StreetBound/Developer/Editor/SB_DeveloperConsoleSettings.asset | Toggle key, default amounts, item registry |
| Developer Console UI | SB_DeveloperConsole.uxml and .uss in developer editor folder | Layout and styling |
| Health damage tester | Tools → StreetBound → Testing → Apply 25 Damage to Host | Host damage validation |
| Road Network Tool | [Tool documentation](Development/Road-Network-Tool.md) | Existing road-generation workflow |

Use Inspector fields, ScriptableObjects, custom editors and input actions for appropriate tunable gameplay properties. Separate UI presentation from gameplay logic. Inventory is grid/slot based with no physical weight or encumbrance. Security and server-authority safeguards must not be bypassable. V1 configuration audit completed within reported discovery scope; final refinement, full process restart and large-catalog verification remain pending.

## 6. Production standards

- Gameplay first; visual polish later.
- Keep systems modular, reusable and configurable.
- Maintain server-authoritative gameplay and prevent item duplication.
- No manual inventory-to-ground dropping.
- Keep approved decisions separate from proposals.
- Preserve existing working assets and serialized data.
- Do not move the live Unity project while development work is active.
- Save editable asset sources and maintain backups separate from documentation.
- Record completed milestones with actual validation scope and known issues.

Proposed naming conventions for new assets: SM_ static mesh, SK_ skinned mesh, AN_ animation, MAT_ material, T_ texture, PF_ prefab, ID_ item definition, ICO_ icon, SFX_ sound, LT_ loot table, UI_ interface. Existing working naming conventions take precedence; no bulk rename is authorized.

## 7. Maintenance

Use Trello for task state, GitHub for durable design decisions and development history, and Unity for implementation. Update the current focus when a milestone is reported. Keep this index concise; link to detailed records rather than copying them. Never mark an unverified asset or feature complete.
