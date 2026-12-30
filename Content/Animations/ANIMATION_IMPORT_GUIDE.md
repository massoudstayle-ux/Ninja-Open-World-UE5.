# Animation import guide

Original archive tracked at repository root:
`Universal Animation Library 2[Standard].zip`

## Safe workflow
1. Keep the original ZIP unchanged.
2. Extract a working copy outside the original archive.
3. Inspect the extracted files and identify their formats (for example FBX, glTF, or source project files).
4. Identify the skeleton/rig each animation was authored for.
5. Import only a small test set first.
6. If the animations use a different skeleton, use Unreal's IK Rig and IK Retargeter workflow after confirming both skeletons.
7. Compare the retargeted animation in a preview before using it in gameplay.

## Initial animation set to prioritize
- Idle
- Walk
- Run
- Jump
- Fall / Land
- Basic attack
- Dodge / evade

Do not assume the archive's animations are compatible with `player.glb`. Compatibility must be checked in Unreal Editor 5.7.
