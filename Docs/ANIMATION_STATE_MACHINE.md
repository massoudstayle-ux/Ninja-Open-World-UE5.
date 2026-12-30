# Ninja Character Animation State Machine

This is the proposed gameplay animation layout for the player. It is a design specification; it has not yet been built or tested in Unreal Editor.

## 1. Locomotion states

| State | Initial animation source | Transition |
|---|---|---|
| Idle | Player `idle` or retargeted `Idle_No_Loop` after validation | Movement input begins |
| Walk | Player `walk` | Low movement speed |
| Run | Player `run` | Run input / higher movement speed |
| Jump Start | Retargeted `NinjaJump_Start` | Jump pressed |
| In Air | Retargeted `NinjaJump_Idle_Loop` | Character is airborne |
| Land | Retargeted `NinjaJump_Land` | Character touches ground |
| Climb | Retargeted `ClimbUp_1m` | Climb interaction succeeds |
| Slide Start | Retargeted `Slide_Start` | Slide input |
| Slide Loop | Retargeted `Slide_Loop` | Slide remains active |
| Slide Exit | Retargeted `Slide_Exit` | Slide ends |

Use the player's existing walk/run clips first. The UAL2 list has no obvious regular walk/run pair.

## 2. Combat states

- Sword light attack chain: `Sword_Regular_A` -> `Sword_Regular_B` -> `Sword_Regular_C`
- Sword combo: `Sword_Regular_Combo`
- Heavy attack: `Sword_Heavy_Combo`
- Block: `Sword_Block`
- Sword dash: `Sword_Dash`
- Unarmed close attack: `Melee_Hook`
- Hit reaction: `Hit_Knockback`

Do not allow locomotion and attack animations to fight over the same full-body pose. After retarget validation, decide whether attacks use full-body montages or an upper-body slot/layered blend.

## 3. Ninja seal / ability actions

The UAL2 Standard library does not contain clips explicitly named for hand seals, fire jutsu, clone jutsu, or other ninja techniques. Keep the player's existing clips `signs_clone`, `signs_fire`, `fire`, and `seal` as candidates from `player.glb`. Their visual quality and event timing must be previewed before use.

Suggested gameplay flow:
1. Enter a hand-seal animation.
2. Lock or reduce movement while the seal sequence plays.
3. Trigger the ability at a deliberate animation event/frame.
4. Play the effect and return to locomotion.

## 4. Implementation variables

Suggested Animation Blueprint variables:
- `Speed` (float): horizontal movement speed.
- `IsInAir` (bool): airborne state.
- `IsSliding` (bool): slide state.
- `IsClimbing` (bool): climb state.
- `IsAttacking` (bool): attack action active.
- `IsBlocking` (bool): block held.
- `AttackIndex` (integer): current light-combo step.

These are suggested names only; they have not been created in an Unreal project.

## 5. Build order

1. Validate retargeted idle and jump clips.
2. Build a basic locomotion state machine using idle/walk/run/jump.
3. Add climb and slide after their transitions are tested.
4. Add sword attacks and hit reactions.
5. Add existing player hand-seal clips and ability events.
6. Test keyboard/gamepad input first, then configure mobile touch controls.

## 6. Test requirements

- No severe pose distortion in any retargeted clip.
- Jump start, in-air, and land transitions do not snap.
- Character movement and animation root motion do not double-translate.
- Attacks do not interrupt the character into an invalid pose.
- Hand-seal ability events trigger once at the intended point.
- Mobile controls do not cause the whole camera/world to rotate unintentionally.
