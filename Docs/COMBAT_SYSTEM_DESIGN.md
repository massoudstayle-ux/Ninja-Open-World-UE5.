# Combat System Design

## 1. Goal

Define a third-person ninja combat system for Unreal Engine 5.7 with keyboard/controller-ready gameplay logic and Android touch controls. This document is an implementation specification, not a claim that Unreal assets or Blueprints have already been created.

## 2. Player combat states

Suggested states:
- Ready: free movement and able to start an action.
- LightAttack1, LightAttack2, LightAttack3: chained light attacks.
- HeavyAttack: slower, stronger attack.
- Blocking: block held; movement may be reduced.
- Dodging: short evasive movement with a limited invulnerability window.
- HitReact: play a reaction after receiving damage.
- Stunned: temporarily unable to attack or block.
- Downed: knocked down; waits for recovery.
- Recovering: returns to Ready after an action.

Only one exclusive combat action should control the character at a time. State transitions must be explicit so that attack, dodge, and hit reactions do not overlap accidentally.

## 3. Inputs

Suggested Enhanced Input actions:
- IA_LightAttack: tap to start a light attack.
- IA_HeavyAttack: tap to start a heavy attack.
- IA_Block: hold to block; release to stop blocking.
- IA_Dodge: tap to dodge in the movement direction, or backward if no direction is supplied.
- IA_LockOn: toggle target lock.
- IA_Jutsu1 / IA_Jutsu2 / IA_Jutsu3: activate selected ninja abilities.

Android UMG touch layout:
- Left side: movement joystick.
- Right side: camera-look drag area.
- Right-side buttons: Light Attack, Heavy Attack, Block, Dodge, and three Jutsu buttons.
- Keep camera-look input separate from movement input. Dragging the camera area must not rotate the whole world or steer the character unintentionally.

## 4. Combo rules

- A light-attack tap starts the first attack when the player is Ready.
- During a defined combo input window, buffer one next light-attack press.
- Advance to the next combo step only if the current attack reaches its allowed transition window.
- Clear the buffered input when the combo ends, the player is hit, or the player dodges.
- Do not treat a long press as repeated attacks; use press events and a deliberate input buffer.
- Heavy attack is a separate action and should not silently become a light combo step.
- Add cancel windows only after the animation timing has been reviewed in Unreal.

Initial combo mapping candidates:
- Player GLB clips: atk1, atk2, atk3, atk4, slash, sw2, sw3.
- UAL2 candidates: Sword_Regular_A, Sword_Regular_B, Sword_Regular_C, Sword_Regular_Combo, Sword_Heavy_Combo.
These are candidate animations only. Their weapon pose, skeleton compatibility, and visual quality still need checking in Unreal.

## 5. Damage and hit detection

Suggested gameplay variables:
- MaxHealth and CurrentHealth.
- AttackDamage per attack definition.
- bIsBlocking.
- bIsInvulnerable during a dodge window.
- StunDuration and HitReaction type.
- Optional Stamina/Energy, if the design later needs a resource cost.

Use a collision-based hitbox attached to the attacking hand or weapon and a hurtbox on the target. Enable the hitbox only during the reviewed active frames of an attack. Track actors already hit during that attack so one swing does not apply damage repeatedly every frame.

Damage flow:
1. Attack begins.
2. Animation reaches its active hit window.
3. Enable the attack hitbox.
4. On overlap, verify the target is valid and has not already been hit by this swing.
5. Apply damage once and send the target into HitReact or Downed as appropriate.
6. Disable the hitbox at the end of the active window.

Blocking should reduce or negate damage according to the chosen design. A successful block may play a block reaction. A dodge should ignore damage only during its explicitly defined invulnerability window, not throughout the entire dodge unless intentionally designed that way.

## 6. Animation candidates

From the inspected player.glb:
- Idle: idle
- Movement: walk, run
- Light attacks: atk1, atk2, atk3, atk4
- Additional attacks: slash, sw2, sw3
- Block: guard
- Dodge: dash
- Hit reaction: hurt
- Knockdown: down
- Ninja actions: fire, signs_clone, signs_fire, seal, throw

From the inspected UAL2 library:
- Sword_Regular_A / B / C and Sword_Regular_Combo
- Sword_Heavy_Combo
- Sword_Block
- Sword_Dash
- Hit_Knockback
- Melee_Hook and Melee_Hook_Rec
- Slide_Start / Slide_Loop / Slide_Exit

Do not assume that similarly named clips are interchangeable. Confirm skeleton hierarchy, rest pose, scale, root motion, and weapon alignment before retargeting. Keep the player's existing walk and run clips as initial locomotion candidates until a suitable compatible pair is verified.

## 7. Animation events and gameplay separation

Animation should present the action; gameplay code should decide whether it can deal damage.
- Use Anim Notifies or notify states to mark reviewed hit windows.
- Do not apply damage merely because an attack animation started.
- Keep damage values and combo rules in data or gameplay logic, not embedded only in animation assets.
- Avoid relying on exact notify frame numbers until the animation is imported and reviewed in Unreal.

## 8. Suggested Unreal project organization

Suggested future folders:
- Content/Characters/Player/Blueprints/
- Content/Characters/Enemies/Blueprints/
- Content/Combat/Blueprints/
- Content/Combat/Data/
- Content/Combat/Animations/
- Content/UI/Mobile/

Suggested future assets (not yet created):
- BP_CombatComponent
- BP_HealthComponent
- BP_NinjaEnemy
- DA_Attack_Light_1, DA_Attack_Light_2, DA_Attack_Light_3, DA_Attack_Heavy
- WBP_MobileCombatHUD
- AnimNotifyState_AttackWindow

These names are recommendations for assets to create inside Unreal Editor. They are not existing project files.

## 9. Implementation order

1. Import the player and verify its skeleton and animation playback.
2. Create the player character Blueprint and confirm movement/camera behavior.
3. Add health and damage handling with a simple test enemy.
4. Add one light attack and a timed hitbox.
5. Add the light combo input buffer.
6. Add block and dodge, then test their interruption rules.
7. Add heavy attack and enemy reactions.
8. Add the Android touch HUD and test each control independently.
9. Add jutsu abilities after the basic combat loop is stable.
10. Profile performance on the intended Android device.

## 10. Validation checklist

Not yet performed in Unreal Editor:
- Confirm all selected animations import and play correctly.
- Confirm player and enemy skeleton compatibility.
- Confirm hitboxes align with the weapon and only activate during intended frames.
- Confirm one swing damages each target at most once.
- Confirm block, dodge, hit reaction, and downed states interrupt correctly.
- Confirm camera drag does not rotate the world.
- Confirm touch controls are responsive and do not overlap.
- Confirm performance on Android.

## 11. Current limitation

The repository currently contains source assets and implementation documentation. This specification does not create Unreal .uasset or .umap files, compile a game, or prove that the combat system works. Those steps require Unreal Editor and must be tested there.
