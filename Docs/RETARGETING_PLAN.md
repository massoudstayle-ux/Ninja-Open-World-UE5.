# Player Animation Retargeting Plan

## Goal

Prepare a safe, testable route for using the Universal Animation Library 2 clips with the existing `player.glb` character. This document is a plan, not a claim that Unreal import or retargeting has already succeeded.

## Verified source files

The uploaded archive passed ZIP integrity testing. It contains:

- `Unreal-Godot/UAL2_Standard.glb`
- `Unreal-Godot/UAL2_Standard_RM.glb`
- `Female Mannequin/Unreal-Godot/Mannequin_F.glb`

The library README states that the non-`_RM` file has root motion disabled, while the `_RM` file has root motion baked into every animation. The female mannequin GLB has no animation clips; its README says it shares the library rig and can be retargeted.

Both UAL2 animation GLBs contain 43 clips and one 65-joint skin. The player GLB previously inspected contains a 53-joint skin. Joint-name comparison found 51 exact case-sensitive matches; the remaining names differ by capitalization (`root`/`Root`, `Head`/`head`) and the library includes additional finger/toe leaf joints. This is only a name comparison, not proof of compatible hierarchy or bone orientations.

## Clip shortlist

### First validation set
- `Idle_No_Loop` — idle
- `NinjaJump_Start` — jump takeoff
- `NinjaJump_Idle_Loop` — airborne loop
- `NinjaJump_Land` — landing
- `ClimbUp_1m` — climb
- `Hit_Knockback` — hit reaction
- `LayToIdle` — get-up transition

### Sword combat
- `Sword_Regular_A`
- `Sword_Regular_B`
- `Sword_Regular_C`
- `Sword_Regular_Combo`
- `Sword_Heavy_Combo`
- `Sword_Block`
- `Sword_Dash`

### Other useful actions
- `Melee_Hook`, `Melee_Hook_Rec`
- `OverhandThrow`
- `Slide_Start`, `Slide_Loop`, `Slide_Exit`
- `Shield_Dash`, `Shield_OneShot`

The library does not expose an obvious regular walk/run pair in these 43 clips. Keep the player's existing `walk` and `run` clips as the initial locomotion candidates until separately tested.

## Recommended Unreal workflow

1. Make a backup/duplicate of the player asset and keep the original GLB unchanged.
2. Import `UAL2_Standard.glb` as the first animation source. Do not start with the RM variant.
3. Inspect the imported skeleton hierarchy and reference pose. Confirm the root, pelvis/hips, spine, arms, hands, legs, and feet map correctly.
4. Create an IK Rig for the library skeleton and an IK Rig for the player skeleton, then create an IK Retargeter with the library as source and player as target (if this workflow is available in the installed Unreal version).
5. Set and verify the retarget root (normally the pelvis/hips or the rig's appropriate root, based on the actual hierarchy); do not guess if the hierarchy differs.
6. Retarget only the first validation set to a separate output folder. Do not overwrite source assets.
7. Preview idle, jump, land, climb, and hit reaction. Check foot sliding, knee direction, shoulder twist, hand position, root height, and scale.
8. Only after those pass, retarget sword clips and check weapon-hand alignment.
9. Evaluate `UAL2_Standard_RM.glb` separately if true root-motion movement is wanted. Do not mix RM and in-place clips without deliberately configuring the character movement system.

## Acceptance checklist

- [ ] Both source GLBs import without errors.
- [ ] Skeleton hierarchy and reference pose inspected.
- [ ] Retarget root selected from the actual hierarchy.
- [ ] Idle preview has no severe pose distortion.
- [ ] Jump start, airborne loop, and landing connect acceptably.
- [ ] Feet do not visibly drift during in-place clips.
- [ ] Sword hand alignment checked with the intended weapon.
- [ ] Root-motion behavior tested separately.
- [ ] Original player and library source files remain untouched.

## Not yet verified

No Unreal Editor import, IK Rig setup, retarget operation, or in-engine playback has been performed in this workflow. The exact Unreal 5.7 importer behavior for these GLBs and the quality of the resulting retarget remain to be confirmed in the editor.
