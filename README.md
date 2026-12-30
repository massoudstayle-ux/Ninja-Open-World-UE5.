# Ninja Open World UE5

An open-world ninja action game project planned for Unreal Engine 5.

## Project direction
- Third-person ninja exploration and movement.
- A village hub with roads, buildings, and surrounding terrain.
- Combat, enemy AI, and hand-sign abilities.
- A future touch-control layout if Android becomes the target platform.

## Existing source assets
- `player.glb` — supplied player model.
- `Universal Animation Library 2[Standard].zip` — supplied animation archive.

These source files are preserved in the repository root. They have not yet been imported or tested in Unreal Engine.

## Repository structure
- `Content/Characters/Player/` — player character import location.
- `Content/Animations/` — imported and retargeted animations.
- `Content/Environments/Village/` — village environment assets.
- `Docs/PROJECT_PLAN.md` — development phases and project goals.
- `Docs/ASSET_INVENTORY.md` — existing asset inventory and inspection tasks.
- `Config/` and `Source/` — reserved for Unreal project configuration and code.

## Git LFS
Git LFS attributes are configured for common Unreal and 3D binary assets. This affects new commits only; it does not automatically migrate files already stored in Git history.

## Current status
The repository organization and initial documentation are in place. A runnable Unreal project has not yet been generated, imported, built, or tested in Unreal Editor. The exact Unreal Engine version must be confirmed before creating the project descriptor.

See [the project plan](Docs/PROJECT_PLAN.md) for the next development steps.

For the current phone-only workflow and its limitations, see [Android-only development workflow](Docs/ANDROID_ONLY_WORKFLOW.md).

For the planned combat states, combo rules, damage handling, and mobile combat controls, see [Combat System Design](Docs/COMBAT_SYSTEM_DESIGN.md). This is a design specification and has not yet been implemented or tested in Unreal Editor.
