# Technical foundation
## Project configuration
- Project: StreetBound1
- Unity: 6.3 LTS, 6000.3.18f1
- Rendering: Universal Render Pipeline (URP)
- Networking: Netcode, Client Server topology
- SB_City_Prototype: preserved prototype scene
- SB_PlayTest: separate 300 × 300 m test scene

## Player foundation
Creator-reported working: movement, spawning, animations. Stamina disabled intentionally for current testing.

## Dedicated server
Reported successful build in 79 seconds, zero errors/warnings, and successful bootstrap startup. This establishes build/startup success only, not verified multiplayer readiness. SoundMixer IndexOutOfRangeException/missing resources remains unresolved.

## Interactions
SB_NetworkInteractable compiled. Runtime interaction and door behavior remain unverified.

## Custom editor tooling
See Road-Network-Tool.md for road generation, junction repair, network baking and test status.

Source: recovered December 2–3 development discussions. No local project files or builds uploaded or inspected during retrospective.
