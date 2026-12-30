# Player GLB Inspection

## Source checked
- File: `player.glb`
- Format: binary glTF 2.0 (GLB)
- File size: 6,756,504 bytes
- GLB version: 2
- Nodes: 57
- Meshes: 3
- Materials: 7
- Images/textures: 15
- Skins: 1
- Skeleton joints: 53
- Animation clips: 26

## Mesh names recorded in the GLB
- `drawn_grip`
- `tripo_mesh_7a8b381c-1f51-4c7a-97e8-f41c2f3acd77`
- `hilt_cap`

These are the mesh names stored in the GLB JSON. They do not by themselves establish which part is the body or whether the sword is attached correctly; inspect the imported asset visually in Unreal.

## Animation clips and measured durations

Durations below are the maximum input-key timestamps found in the GLB animation samplers.

| Clip | Seconds |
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

## Suggested gameplay mapping
- Locomotion: `idle`, `walk`, `run`
- Jump/traversal: `jump`, `runjump`, `climb`, `slide`
- Dodge: `dash`
- Combat: `atk1`, `atk2`, `atk3`, `atk4`, `slash`, `sw2`, `sw3`, `flykick`, `spin`
- Defense/reactions: `guard`, `hurt`, `down`
- Ninja techniques: `cross`, `fire`, `signs_clone`, `signs_fire`, `seal`, `throw`

## Import checklist for Unreal Engine 5.7
1. Import the GLB as a Skeletal Mesh, not as a static mesh.
2. Confirm that Unreal detects a skeleton with 53 joints.
3. Inspect the three mesh parts and their material assignments in the preview.
4. Check the character's scale, forward direction, and feet position before changing capsule dimensions.
5. Inspect several animation sequences (idle, walk, run, jump, atk1) before creating the Animation Blueprint.
6. Do not rename bones or retarget animations until compatibility is confirmed.

## Limits of this inspection
This is a structural inspection of the GLB file. It does not prove that the model looks correct, that its materials render correctly, or that Unreal Engine 5.7 imports it successfully. Those checks require the Unreal Editor.
