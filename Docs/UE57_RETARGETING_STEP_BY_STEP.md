# UE 5.7 — Step-by-step animation retargeting checklist

## Purpose and safety

This guide is for the first editor pass using the uploaded UAL2 animation library and the existing player GLB. It is a procedure, not proof that the assets have already been imported or retargeted. Keep the original files unchanged.

## Source files

Use these two files extracted from the original archive:

- `UAL2_Standard.glb` — in-place animation source; start here.
- `UAL2_Standard_RM.glb` — root-motion variant; test separately only after the in-place path works.

The archive also contains a separate female mannequin GLB. Do not assume it is the player's target mesh. The library README describes it as a mannequin sharing the library rig.

## Suggested project folders

Create these folders in the Unreal Content Browser:

- `Content/Characters/Player/Source/`
- `Content/Characters/Player/Retargeted/`
- `Content/Characters/Player/IK/`
- `Content/Animations/UAL2_Source/`

Keep imported source assets in `UAL2_Source`; put generated retargeted animations in `Player/Retargeted`.

## Phase A — Import and inspect the source

1. Open the UE 5.7 project and open the Content Drawer.
2. Import `UAL2_Standard.glb` into `Content/Animations/UAL2_Source/`.
3. If the import dialog offers Skeletal Mesh, Skeleton, and Animation options, inspect the selections before confirming. The exact options can vary with the enabled Interchange/glTF import pipeline.
4. After import, locate the generated Skeleton and animation assets. Do not assume that all 43 clips imported; count and compare the imported assets against the source clip list.
5. Open the imported skeletal mesh and Skeleton. Inspect the reference pose, hierarchy, root, pelvis/hips, spine, arms, hands, legs, and feet.
6. Import the player GLB separately into `Content/Characters/Player/Source/` and inspect its mesh and Skeleton in the same way.

If the importer creates a static mesh instead of a skeletal mesh, or no animation assets appear, stop and record the import settings/error. Do not proceed by guessing.

## Phase B — Create IK Rigs

1. In the Content Browser, create an IK Rig for the UAL2 source Skeleton in `Content/Characters/Player/IK/`; name it `IKR_UAL2_Source`.
2. Create a second IK Rig for the player's Skeleton; name it `IKR_Ninja_Target`.
3. Open each IK Rig and inspect its hierarchy.
4. Set the retarget root only after identifying the actual root/pelvis hierarchy. Do not blindly choose a bone based only on its name.
5. Add matching chains for the body parts that actually exist in both rigs: spine, neck/head, left and right arms, and left and right legs. Hand/finger/toe chains can be deferred for the first test.
6. Check chain direction and start/end bones. Save both IK Rig assets.

The earlier automated comparison found 51 exact joint-name matches between the 65-joint UAL2 rig and the 53-joint player rig, but name matching does not prove matching hierarchy, orientation, proportions, or rest pose.

## Phase C — Create the Retargeter

1. Create an IK Retargeter using `IKR_UAL2_Source` as the source IK Rig.
2. Set `IKR_Ninja_Target` as the target IK Rig.
3. Open the Retargeter and confirm the source and target preview meshes are correct.
4. Compare their reference poses. Adjust the retarget pose only when the preview shows a clear pose mismatch; save a named retarget pose rather than changing the original source assets.
5. Start with `Idle_No_Loop`, `NinjaJump_Start`, `NinjaJump_Idle_Loop`, `NinjaJump_Land`, and `Hit_Knockback`.
6. Export those clips to `Content/Characters/Player/Retargeted/Validation/`.
7. Preview each exported animation on the player's Skeleton.

## Phase D — Visual acceptance tests

For each test animation, check:

- No severe twisting at shoulders, elbows, wrists, hips, knees, or ankles.
- Feet point in the expected direction and do not sink far below the floor.
- The character's scale and root height remain sensible.
- Idle does not drift if it is intended to be in-place.
- Jump start, airborne loop, and landing connect without a large pose pop.
- Hit reaction does not bend the spine or limbs into an invalid pose.

If any of these fail, stop and adjust chain mapping/retarget pose before exporting the remaining clips.

## Phase E — Combat batch

Only after the validation batch passes, export:

- `Sword_Regular_A`
- `Sword_Regular_B`
- `Sword_Regular_C`
- `Sword_Regular_Combo`
- `Sword_Heavy_Combo`
- `Sword_Block`
- `Sword_Dash`

Check the right-hand grip and weapon alignment with the actual weapon mesh. A successful body retarget does not guarantee correct finger placement or weapon grip.

## Root motion policy

Do not mix in-place clips from `UAL2_Standard.glb` and root-motion clips from `UAL2_Standard_RM.glb` casually. First build and test the character using the non-RM clips. Later, import the RM file into a separate source folder and test root-motion extraction and Character Movement settings as a separate experiment. Avoid double movement where both the animation root and Character Movement translate the character.

## Required evidence before marking this complete

- Screenshot of both imported Skeleton trees.
- Screenshot of the source and target IK Rig chains.
- Screenshot of the IK Retargeter preview.
- Screenshot or short capture of the retargeted idle and jump previews.
- Confirmed count of imported animation assets.
- A note of any warnings/errors shown by the importer.

## Not performed yet

No Unreal Editor import, IK Rig creation, retarget export, or playback test has been performed as part of this repository work. The steps above must be completed in the actual UE 5.7 editor before the retarget can be called successful.
