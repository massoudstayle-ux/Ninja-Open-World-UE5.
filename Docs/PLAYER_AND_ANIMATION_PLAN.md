# Player and animation implementation plan

## Goal
Prepare a third-person ninja character using the supplied player model and animation archive, without altering either original source asset.

## Phase 1 — Verify source assets
- Inspect `player.glb` for mesh, skeleton, materials, scale, and orientation.
- Inspect the contents of `Universal Animation Library 2[Standard].zip`.
- Record file formats and skeleton/rig names.
- Decide whether retargeting is required.

## Phase 2 — Import
- Import a working copy of the character into `Content/Characters/Player/Source/`.
- Import a small representative set of animations into `Content/Animations/Source/`.
- Preserve original files at repository root.

## Phase 3 — Character setup
- Create a Blueprint based on Character.
- Assign the verified Skeletal Mesh.
- Set capsule dimensions and mesh offset based on the actual model.
- Add a Spring Arm and Camera.
- Configure Enhanced Input for movement, camera look, jump, and sprint.

## Phase 4 — Animation
- Create an Animation Blueprint only after skeleton compatibility is known.
- Set up Idle/Walk/Run locomotion.
- Add jump and landing states.
- Add attack and dodge states after basic movement is stable.

## Phase 5 — Test
- Test in a small flat blockout map.
- Check feet-to-ground alignment, scale, camera rotation, movement direction, and animation transitions.
- Record actual results before marking any task complete.

## Current status
Repository scaffolding and guides exist. No Unreal Editor import, Blueprint creation, packaging, or runtime test has been performed in this environment.
