# Animation Library Inspection Report

## Source archive

- Archive: `Universal Animation Library 2[Standard].zip`
- ZIP integrity: passed (Python ZipFile test)
- Archive size: 18,735,003 bytes
- Original archive was not modified.

## Unreal/Godot GLB files

The archive contains:
- `Unreal-Godot/UAL2_Standard.glb`
- `Unreal-Godot/UAL2_Standard_RM.glb`
- `Female Mannequin/Unreal-Godot/Mannequin_F.glb`

Both UAL2 animation GLBs contain one skin, 67 nodes, one mesh, and 43 animation clips. The female mannequin GLB contains one skin and no animation clips.

The archive also includes Unity FBX files and a Blender source file. They were inventoried but not imported into Unreal.

## Skeleton comparison with player.glb

Compared the joint names in the UAL2 Standard GLB against the previously inspected `player.glb`:

- UAL2 skeleton: 65 joints.
- Player skeleton: 53 joints.
- All 53 player joint names have a case-insensitive match in UAL2.
- UAL2 has 12 additional leaf joints: finger leaf joints and toe/ball leaf joints.
- Case differences include `root` vs `Root`, and `Head` vs `head`.

This is a promising name-level match, not proof of animation compatibility. Bone hierarchy, rest pose, bone orientation, scale, and animation playback still need to be checked in an editor. The 12 extra leaf joints may be safely unused only if the retargeting setup supports that mapping.

## Animation clips found

1. A_TPose
2. Chest_Open
3. ClimbUp_1m
4. Consume
5. Farm_Harvest
6. Farm_PlantSeed
7. Farm_Watering
8. Hit_Knockback
9. Idle_FoldArms_Loop
10. Idle_Lantern_Loop
11. Idle_No_Loop
12. Idle_Rail_Call
13. Idle_Rail_Loop
14. Idle_Shield_Break
15. Idle_Shield_Loop
16. Idle_TalkingPhone_Loop
17. LayToIdle
18. Melee_Hook
19. Melee_Hook_Rec
20. NinjaJump_Idle_Loop
21. NinjaJump_Land
22. NinjaJump_Start
23. OverhandThrow
24. Shield_Dash
25. Shield_OneShot
26. Slide_Exit
27. Slide_Loop
28. Slide_Start
29. Sword_Block
30. Sword_Dash
31. Sword_Heavy_Combo
32. Sword_Regular_A
33. Sword_Regular_A_Rec
34. Sword_Regular_B
35. Sword_Regular_B_Rec
36. Sword_Regular_C
37. Sword_Regular_Combo
38. TreeChopping_Loop
39. Walk_Carry_Loop
40. Yes
41. Zombie_Idle_Loop
42. Zombie_Scratch
43. Zombie_Walk_Fwd_Loop

## Recommended integration order

1. Import the Standard GLB first as the animation source, then inspect its skeleton and reference pose.
2. Configure an IK Retargeter (or the applicable retargeting workflow for the engine version) from the library skeleton to the player skeleton.
3. Test `Idle_No_Loop`, `NinjaJump_Start`, `NinjaJump_Land`, and `ClimbUp_1m` on a duplicate of the player asset.
4. Test sword clips only after confirming hand, wrist, and weapon alignment.
5. Compare the RM file separately for root-motion behavior. Do not mix root-motion and in-place clips in the same movement setup without configuring the character movement logic accordingly.

## Important limitations

- No Unreal Editor import or in-engine animation playback test has been performed.
- Matching joint names do not guarantee matching hierarchy, orientation, proportions, or retarget quality.
- The library does not contain an obvious standard forward walk/run pair; the player's existing `walk` and `run` clips may remain the locomotion source pending testing.
- Keep the original source assets unchanged and perform experiments on copies.
