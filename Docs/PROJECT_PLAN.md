# Ninja Open World UE5 — Project Plan

## Goal
Build an original open-world ninja action game prototype in Unreal Engine 5, with a village hub, third-person exploration, character movement, combat, and hand-sign abilities.

## Current repository assets
- `player.glb`: 3D model file supplied in the repository. Its skeleton, materials, scale, and animation compatibility have not yet been inspected in Unreal Engine.
- `Universal Animation Library 2[Standard].zip`: animation archive supplied in the repository. Its contents, license, skeleton compatibility, and retargeting requirements have not yet been inspected.
- `README.md`: repository introduction.

## Development phases

### Phase 1 — Project foundation
- Establish repository conventions and Git LFS rules.
- Confirm the target Unreal Engine 5 version.
- Inspect the supplied model and animation archive before importing or modifying them.
- Create the Unreal project descriptor and starter project only after the target engine version and import workflow are confirmed.

### Phase 2 — Player prototype
- Third-person camera and movement.
- Walk, run, jump, and basic locomotion.
- Character collision and ground alignment.
- Animation retargeting after skeleton inspection.

### Phase 3 — Village prototype
- Block out a small village with roads, houses, terrain, and landmarks.
- Add lighting, sky, collision, and navigation.
- Optimize for the intended target platform.

### Phase 4 — Gameplay
- Basic melee combat and target locking.
- Health and damage.
- Hand-sign ability system and cooldowns.
- Simple enemy AI.

### Phase 5 — Polish and testing
- UI and touch controls if Android is a target.
- Performance profiling.
- Packaging and device testing.

## Important constraints
- Do not delete or overwrite the supplied source assets.
- Do not assume that a GLB model or an animation pack is immediately compatible with Unreal Engine.
- Check asset licenses before distributing the game.
- Git LFS rules apply to new commits; adding these rules does not automatically migrate files already committed.
- GitHub stores the project files but does not replace the Unreal Editor or provide a free interactive GPU workstation.

## Current status
Repository organization and source-asset inspection documentation are in place. The player and animation library have been structurally inspected outside Unreal, but no Unreal Editor import, IK retargeting, build, visual preview, or gameplay test has been performed. Android touch controls are documented as a design specification only; no UMG or Enhanced Input assets have been created.
