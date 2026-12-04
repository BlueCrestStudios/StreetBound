# Known issues and outstanding validation
As of December 3, 2026, based on recovered development discussions.

| ID | Area | Issue / validation | Status |
|---|---|---|---|
| BUG-001 | Dedicated server | SoundMixer IndexOutOfRangeException / missing server resources | Open; root cause not verified |
| TEST-001 | Networking | Confirm multiplayer client connection and server behavior | Pending |
| TEST-002 | Interaction | Runtime test SB_NetworkInteractable and door behavior | Pending |
| TEST-003 | Road tool | Save, close and reopen scene; verify baked meshes persist | Pending |
| TEST-004 | Road tool | Edit spline and verify regeneration | Pending |

V1.1 automatic T-junction repair was limited to valid branch/through-road configurations; four-way and end connections were scan-only in that version. Do not assume these limitations apply unchanged to V2.0.
