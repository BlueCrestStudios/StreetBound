# StreetBound development checkpoint — December 5, 2026

**Current focus: Player Movement & Camera.** Step 2.4.8 (Left Alt free-look and smooth recentering) is reported working. Next: briefly regression-test the player controls, then establish walking/jogging/sprinting controls one step at a time. Walking toggle versus hold is not decided.

This checkpoint records progress after the [December 4 inventory checkpoint](Inventory-Checkpoint-2026-12-04.md). Inventory Phase 3.5.3, Step 8 (dynamic backpack and vest grid) is paused, not completed or abandoned. Results are creator-reported; these records do not constitute a backup of Unity assets or a complete runtime test suite.

## Vehicle controller experiment — December 4–5 (paused/removed)
- Evaluated Multiversal Vehicle Controller (MVC) Community 1.5.3, BxB Studio. Initial import requested AI Navigation 1.1.6, Entities 1.4.5, Input System 1.14.0, Post Processing 3.4.0 and TextMeshPro 3.0.9; automatic dependency installation was skipped.
- Entities 1.4.6 produced a CS0234 Hashing error and assembly resolution/update errors. Updated Entities to 1.4.8; zero compilation errors reported afterward.
- Imported Getting Started demo, completed MVC setup wizard with URP, Wheel Collider physics, MVC Inputs Manager, metric units, Vehicles and Vehicle Wheels layers. Audio destination was changed to avoid overwriting files (final selected path not independently verified).
- Demo PlainTestTrack: some cars drove, others did not; some magenta rendering observed in Scene view. Two PoliceAISiren errors reported missing Vehicle and/or VehicleAIBehaviour on the same GameObject. Full driving, shader, compatibility and dedicated-server tests were not completed.
- Creator disliked the stiff handling and chose to defer vehicles. MVC Community was removed through Package Manager, returned to SB_PlayTest without saving the demo, and removed the BxB Studio assets. Creator reported good to go/clean Console. No MVC vehicles were integrated into StreetBound gameplay. Other dependencies and project settings were intentionally left alone; remaining transitive packages/layers/settings have not been audited after removal. Entities version after removal not independently verified.

## Art direction
See the updated [creator idea log](../Documentation/Idea-Log.md) for accepted visual choices and provisional texture preference. A standalone visual benchmark (SB_VisualBenchmark) was proposed, but scene creation and asset production were not confirmed. Creator elected to prioritize player feel instead; no custom vehicle/building models were created in this session.

## Camera baseline
- Active camera mode: [BB] FreeLook prefab used by CoreCameraController on [BB] CorePlayer; Cinemachine Third Person Follow, original distance 6 m reduced to creator-approved 3 m. FOV 60, camera side 1 initially, shoulder Y 0.15, vertical arm 0.1; preserve the creator's actual finalized shoulder X and Z values rather than guessing from clipped Inspector fields. Damping X/Y 0.1, Z 0 as shown. No FOV change requested.
- Assets/_StreetBound/Scripts/SB_CameraShoulderSwap.cs added to [BB] FreeLook root. Q toggles CinemachineThirdPersonFollow.CameraSide 0/1, SmoothDamp with default 0.25 s; guarded by locally owned spawned player, Follow target, GameManager gameplay state and inventory state. Creator reported it works great.
- Avoid Obstacles enabled; Default collision filter, radius 0.2, damping into collision 0; return damping 0.3 recommended (final value not independently confirmed). No walls available for testing; collision behavior and relevant layers remain unverified.

## Movement baseline
- Existing CoreMovement + WalkAbility and JumpAbility retained, direction mode Camera Relative. Proposed changes from move 3/sprint 9/rotation smooth 0.1/speed change 15 to move 3.5/sprint 7/rotation smooth 0.15/speed change 8. Creator reported the result acceptable; working values are provisional and should be verified in the prefab before further changes. Gravity/jump settings unchanged.
- Distinct walk/jog/sprint proposed (walk 1.6, jog 3.5, sprint 7 m/s; Caps Lock suggestion), but walk toggle/hold and speeds are not finalized or implemented. Crouching, vaulting, directional animation improvements, natural jumping/landing and dynamic sprint camera are future ideas, not implemented.

## Left Alt free-look and return (implemented, Editor gameplay confirmed)
- Existing architecture: CorePlayerManager.UpdateCameraTargetRotation passes CoreCameraController.CurrentHorizontalLookAngle to CoreMovement.SetTargetRotation; WalkAbility uses TargetRotationY for camera-relative movement. Preserved CoreMovement and WalkAbility.
- CorePlayerManager.cs (Assets/Core/Scripts/Runtime/Components): uses UnityEngine.InputSystem and m_FreeLookActive. Holding Left Alt retains the existing movement heading while look continues. Local client/owner/spawn, enabled movement/camera, menu and inventory checks. State reset on spawn/despawn and disabling movement input.
- CoreCameraController.cs: added SetHorizontalLookAngle(float), guarded by spawn/client/owner/enabled look and finite angle; writes yaw without changing pitch. No other camera source changes intended.
- On Alt release, CorePlayerManager's UpdateCameraTargetRotation holds the movement heading while Mathf.LerpAngle returns camera yaw to CoreMovement.TargetRotationY, exponential smoothing factor 1-exp(-12*deltaTime), snap within 0.1 degrees then clear free-look state. Menu/inventory suspends update. Once recentered, normal camera-relative movement resumes. The camera pitch is intentionally preserved. No external packages or new input assets required.
- A separate Work-mode attempt caused a regression; creator restored working scripts. Verified pasted restored camera setter and free-look manager. A subsequent manual method paste left duplicate/partial declarations (CS1002), corrected by a complete replacement preserving the new return logic. Creator reported zero errors and smooth recentering works well. Prefer direct chat/manual steps, backups outside Assets, verified complete replacements and no unrelated changes.
- Confirmed: shoulder swap; holding Alt while sprinting allows looking behind without changing running direction; Alt-release return feels good; final compilation zero errors. No independent multiplayer, respawn, camera collision, Q during recenter, inventory/pause regression or edge-case tests completed after final change. Mouse input during return and repeated Alt, diagonal input, disconnect/reconnect should be checked. Do not treat local ownership checks as evidence of server-side movement authority or security.

## Resume
1. Save current scene/prefabs and back up working CorePlayerManager.cs, CoreCameraController.cs and SB_CameraShoulderSwap.cs outside Assets. No new project packages, models or art tasks while tuning player feel.
2. Verify normal movement, Q, Alt hold/release, repeated Alt, Tab/Escape interaction and no Console errors in SB_PlayTest. Test near a temporary wall when practical; verify collision filter. Later verify two separate clients and standalone/dedicated server behavior.
3. Ask creator to choose walking toggle versus hold; then implement distinct walk/jog/sprint using existing movement architecture. Do not reset the creator-approved camera or existing movement values.
4. Inventory work resumes separately at the linked December 4 checkpoint; its 236 confirmed checks remain the historical recorded total. No new formal counted test suite was run for camera changes.

See [Known-Issues.md](Known-Issues.md) for outstanding validation. No gameplay code, Unity scenes, commercial package assets or screenshots are included in this documentation commit.
