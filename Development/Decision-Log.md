# Decision log
- November 30: One city across three islands; north residential, right denser; two banks; three map exits; mixed curved and squared roads.
- December 2: Bluecrest chosen as studio name; studio mark provisional.
- December 2: Unity 6.3 LTS with URP/Netcode; preserve prototype scene and use separate playtest scene; Client Server topology; stamina disabled for current testing.
- December 2–3: Prefer stylized geometry with greater detail rather than excessively simplified low-poly assets.
- December 3: Maintain creator idea history in private GitHub; distinguish original concepts, approved decisions and verified implementation. Only original StreetBound and Bluecrest development belongs in repository documentation.

## December 10 — gameplay and production standards
- Inventory capacity is grid/slot-based only; no physical weight, encumbrance or weight-based movement penalties. Relative Spawn Chance is loot probability, independent of rarity and value.
- No manual inventory-to-ground dropping. Spacebar rotates while dragging; G-hover transfers without clicking. External loot routes to backpack then compatible vest; personal items route to open external container. Host-tested routing; final balance and loot lifecycle rules remain open.
- Gameplay first, visual polish and multiplayer regression deferred until appropriate checkpoints. Development death/respawn preserves inventory temporarily; not a production death policy.
- Creator requires appropriate gameplay values and content to be configurable, easy to locate and use, with automatic configuration discovery and provider registration for new systems. Preserve authoritative source assets, server security and independently customizable UI.
- Separate asset and gameplay Trello boards; GitHub production index is central navigation. Review existing assets before recreation. Naming/folder standards proposed; no local project move authorized.
