# StreetBound documentation instructions

The creator is the creative director. During StreetBound discussions, capture new creator ideas and revisions in Documentation/Idea-Log.md when repository access is available. Preserve the creator's intent; do not treat proposed features as approved unless explicitly accepted. Record date, category, idea, design status, implementation status, and open questions. Preserve history when ideas change. Distinguish concepts, planned, in development, testing, completed (verified), shelved and scrapped. Do not invent implementation progress. Confirm successful commits before claiming ideas are saved. Do not upload third-party game assets or modify the Unity project without approval. This workflow does not monitor local activity automatically.

Repository scope: document only StreetBound's original development and Bluecrest's own work. Exclude external game names, comparisons, screenshots, assets, and source-specific references from all documentation and historical backlogs. Record only creator-approved StreetBound design intent; do not recast external references as approved specifications.

Use neutral, feature-focused development documentation and commit messages; omit unnecessary descriptions of development assistance tools. Preserve accurate validation scope and any required disclosures.

## Mandatory configurability standard

- All developer-tunable gameplay values and content should be data-driven and editable without source changes, using validated Inspector fields, reusable ScriptableObjects, or appropriate custom editors. Avoid hardcoded balance values and duplicated configuration. Preserve existing serialized assets and sensible defaults.
- Keep UI layout, styling, icons and presentation separate from gameplay and networking logic. Use configurable input actions for rebindable controls where practical.
- Validate configuration ranges, references and compatibility; maintain server authority over gameplay settings. Security checks, transaction integrity, ownership validation and anti-duplication safeguards must not be bypassable through content settings.
- New systems must follow this standard. Audit previously implemented systems incrementally and report hardcoded values or configuration gaps before targeted refactoring. Do not rebuild working systems or expand a current milestone without approval.
- Inventory capacity remains grid/slot based; no physical weight or encumbrance system.
- Report configurable fields, asset locations, defaults and any exceptions in development handoffs.

## Configuration discoverability and usability
- Maintain the central Unity Tools → StreetBound → Configuration Manager entry point for developer-facing configuration. Organize by system, with searchable categories and direct access to existing assets/editors.
- New configurable systems should register or link their settings through this central entry point. Reuse authoritative serialized settings rather than duplicate configuration data.
- Use clear field labels, units, helpful tooltips, sensible defaults and validation messages. Support safe creation/duplication of assets where appropriate, with Undo and normal Unity asset persistence.
- Preserve existing Inspector workflows and tools. Do not expose security bypasses or silently alter runtime balance. Configuration Manager V1 is implemented; preserve its discovery and provider architecture.

### Automatic configuration discovery
- The planned Configuration Manager must automatically discover supported configuration assets and reflect asset creation, deletion, moves and changes using Unity editor asset lifecycle notifications and refresh on domain reload/window open. Avoid continuous project-wide scanning; provide a manual refresh fallback.
- New gameplay systems must register a configuration provider/category as part of their implementation, with stable identifiers, labels and links to authoritative serialized data. New assets of registered types must appear without manual manager edits. Do not expose arbitrary internal fields or security bypasses.
- Include configuration discovery and registration in each new system's acceptance tests; verify additions, deletion, reload and no duplicate entries. Report any unsupported configuration types. Configuration Manager V1 is implemented; register new systems using ISBConfigurationProvider.

Configuration Manager V1 extension contract: implement ISBConfigurationProvider in an Editor folder, follow SB_ItemConfigurationProvider and Providers.md. Discover supported assets automatically and test new provider registration. Existing configuration data remains authoritative.
