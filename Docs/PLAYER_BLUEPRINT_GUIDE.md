# Third-person player Blueprint setup guide (UE 5.7)

This guide describes the next editor work. It is not a prebuilt or tested Blueprint asset.

## Asset folders
Keep the source GLB unchanged at the repository root. After a successful import, place working Unreal assets in:
- `Content/Characters/Player/Meshes/`
- `Content/Characters/Player/Blueprints/`
- `Content/Characters/Player/Animation/`
- `Content/Animations/Locomotion/`
- `Content/Animations/Combat/`

## Step 1 — Import and inspect
1. In Unreal Editor, open the Content Drawer.
2. Import `player.glb` using Import Into Level/Content Browser and enable Skeletal Mesh import when offered.
3. Save the resulting Skeletal Mesh and Skeleton in the Player/Meshes folder.
4. Open the Skeletal Mesh asset. Check the skeleton tree, material slots, scale, forward direction, and feet position.
5. If the importer does not create animation assets, re-import with animation import enabled. Do not assume all 26 clips imported.

## Step 2 — Create the character Blueprint
1. Right-click in Player/Blueprints.
2. Choose Blueprint Class, then Character.
3. Name it `BP_NinjaCharacter`.
4. Open it and select the inherited Mesh component.
5. Assign the imported Skeletal Mesh. Adjust relative location/rotation only after checking the preview and capsule alignment.
6. Add a Spring Arm component named `CameraBoom`; attach a Camera component named `FollowCamera` to it.
7. Start with a Spring Arm length around 300 Unreal units as a provisional value; tune it after visual testing.

## Step 3 — Add Enhanced Input
Create an Input Mapping Context named `IMC_Player` and actions:
- `IA_Move`: Axis2D (WASD / left virtual stick)
- `IA_Look`: Axis2D (mouse / right virtual stick)
- `IA_Jump`: Bool
- `IA_Sprint`: Bool

In the character Blueprint, add the mapping context on BeginPlay through the Enhanced Input Local Player Subsystem. Bind:
- IA_Move: use X/Y values with Add Movement Input, relative to controller yaw.
- IA_Look: use X/Y values with Add Controller Yaw Input and Add Controller Pitch Input.
- IA_Jump Started: Jump.
- IA_Jump Completed: Stop Jumping.
- IA_Sprint Started/Completed: set a sprint boolean and switch Character Movement Max Walk Speed between a normal and sprint value.

Suggested initial speeds are 350 and 600 Unreal units/second. These are tuning starting points, not measured values.

## Step 4 — Animation Blueprint
Only create this after confirming the imported skeleton:
1. Create an Animation Blueprint using the imported Skeleton; name it `ABP_Ninja`.
2. Add variables `Speed` (float) and `IsInAir` (bool).
3. In Event Blueprint Update Animation, get the owning Pawn, read Velocity length for Speed, and read Character Movement Is Falling for IsInAir.
4. Create a locomotion state machine: Idle/Move and Jump.
5. Use a Blend Space for idle/walk/run if the imported clips have compatible skeletons. Drive it with Speed.
6. Set the character Mesh Animation Mode to Use Animation Blueprint and assign ABP_Ninja.

## Step 5 — Mobile controls
For Android, create a touch UI after keyboard/controller movement works:
- Left virtual joystick drives IA_Move.
- Right drag area drives IA_Look.
- Jump and Sprint buttons trigger the corresponding input actions.
Do not add mobile UI before the base movement is verified.

## Acceptance checklist
- Character stands on the floor without floating or sinking.
- Capsule encloses the character reasonably.
- Camera follows and rotates without spinning the whole world.
- Forward input moves in the camera/controller direction.
- Idle, walk, run, and jump transitions work without visible skeleton distortion.
- No claims of completion until each item is tested in Unreal Editor.

## Current limitation
The source GLB has been structurally inspected, but no Unreal Editor session is available here. This guide cannot substitute for importing, previewing, or running the Blueprint.
