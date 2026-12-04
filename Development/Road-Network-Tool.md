# StreetBound Road Network Tool

Historical record compiled 2026-12-03 from prior development sessions. Unity source files are not included in this documentation commit.

## V1.1 — Stable spline road workflow
- Editor tool: `SB_RoadNetworkTool`; road component: `SB_RoadGenerator`.
- Draw spline roads, automatically attach generators, assign materials, generate road surfaces, sidewalks, curbs and colliders, and preserve existing generator settings.
- Junction scanner detects intersections and endpoint connections using configurable sample spacing, connection tolerance and elevation tolerance; Scene View indicators and junction focusing.
- Automatic T-junction patch generation with materials, optional colliders, removal and Undo/rollback support. Four-way and end connections were scan-only in this documented V1.1 implementation.
- Reported successful test adding a third road.

## V2.0 — Unified network baking
- Unified baked network with automatic T-junction, four-way and angled connections.
- Rounded sidewalk corners, center lines, crosswalks, stop lines and optional markings.
- Mesh baking, persistent mesh asset support, colliders and a workflow to restore original generators.

## V2.0 validation (reported by creator)
- PASS: compilation.
- PASS: automatic generation and junctions.
- PASS: rounded sidewalks.
- PASS: center lines and crosswalks.
- PASS: mesh baking.
- PASS: player movement and collisions.
- PENDING: save/reopen persistence test.
- PENDING: spline-edit regeneration test.

## Current status
V2.0 functional in reported tests; persistence and edit regeneration remain unverified. Do not mark those tests complete until confirmed. Local source and Unity project have not been inspected or uploaded in this session.
