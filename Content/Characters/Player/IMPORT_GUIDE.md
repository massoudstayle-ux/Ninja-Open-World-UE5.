# Player character import guide

Source asset currently tracked at the repository root: `player.glb`.

## Before importing
- Keep the original `player.glb` unchanged.
- Import a copy into `Content/Characters/Player/Source/`.
- Check whether the asset contains a mesh, skeleton, materials, and animations.
- Check the character's height and orientation before placing it in a level.

## Import workflow in Unreal Engine 5.7
1. Open the project in Unreal Editor 5.7.
2. In the Content Browser, create `Characters/Player/Source`.
3. Use the editor's supported Interchange/glTF import path if the glTF importer is available. If it is not available, enable/install a compatible glTF importer for this exact engine version before proceeding.
4. Import the copied GLB and inspect the import options.
5. Confirm the resulting Skeletal Mesh and Skeleton assets, if present.
6. Open the Skeletal Mesh and inspect its scale, facing direction, materials, and skeleton.
7. Do not create an Animation Blueprint until the skeleton and animation compatibility have been confirmed.

## Validation checklist
- [ ] Character is visible and not missing materials.
- [ ] Character stands upright and faces the expected forward direction.
- [ ] Character scale is reasonable relative to the default Unreal mannequin.
- [ ] Feet align with the floor when placed in a test level.
- [ ] Skeleton hierarchy is present if the asset is intended to be animated.

This guide is a planned workflow, not a claim that the GLB has already been imported or tested.
