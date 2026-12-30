# Player GLB Inspection

## Source checked
- File: `player.glb`
- Format: glTF 2.0 binary (GLB)
- File size: 6,756,504 bytes
- Exporter recorded in the asset: Khronos glTF Blender I/O v5.3.43

## Verified structure
- Nodes: 57
- Meshes: 3
- Materials: 7
- Textures/images: 15
- Skins: 1
- Skeleton joints: 53
- Animation clips: 26

## Mesh nodes
- `drawn_sword` (mesh 0)
- `player_mesh` (mesh 1)
- `sheathed_hilt` (mesh 2)

## Animation clips

| Clip | Duration (seconds) |
|---|---:|
| jump | 1.967 |
| runjump | 1.767 |
| slide | 1.433 |
| climb | 2.767 |
| flykick | 1.033 |
| spin | 1.433 |
| idle | 8.333 |
| walk | 0.967 |
| run | 0.633 |
| atk1 | 0.733 |
| atk2 | 0.467 |
| atk3 | 1.000 |
| atk4 | 1.533 |
| slash | 2.200 |
| sw2 | 1.567 |
| sw3 | 4.000 |
| guard | 0.667 |
| dash | 0.400 |
| hurt | 0.467 |
| down | 0.867 |
| cross | 0.800 |
| fire | 1.000 |
| signs_clone | 0.967 |
| signs_fire | 1.500 |
| seal | 1.600 |
| throw | 0.733 |

Durations are the maximum input-key times found in each animation sampler.

## Initial gameplay mapping proposal
- Idle: `idle`
- Walk: `walk`
- Run: `run`
- Jump: `jump`
- Dash: `dash`
- Guard: `guard`
- Hit reaction: `hurt`
- Knockdown: `down`
- Melee attacks: `atk1`, `atk2`, `atk3`, `atk4`, `slash`, `sw2`, `sw3`
- Ninja techniques: `cross`, `fire`, `signs_clone`, `signs_fire`, `seal`, `throw`
- Traversal/combat extras: `slide`, `climb`, `flykick`, `spin`, `runjump`

## Import and compatibility notes
1. Import the GLB into Unreal Engine 5.7 as a skeletal mesh.
2. Confirm that the imported asset contains one skeletal mesh and the expected 53-bone skeleton.
3. Confirm the three mesh parts (character, drawn sword, sheathed hilt) are attached and visible as intended.
4. Inspect the 26 imported animation sequences. Unreal may create separate assets depending on import settings.
5. Do not retarget or rename bones until the skeleton and animation previews have been checked.
6. The file inspection confirms the GLB structure only. It does **not** prove that Unreal Engine 5.7 import has succeeded; that requires opening the project in Unreal Editor.

## Next implementation step
Create an Animation Blueprint (Anim Blueprint) using this skeleton, then build a locomotion state machine for idle/walk/run/jump. Add combat and ninja-technique montages after locomotion is verified.
