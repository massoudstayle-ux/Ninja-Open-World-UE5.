# Android Touch Controls — Design Specification

This document specifies the intended touch layout and input behavior. It is not a UMG Widget, Enhanced Input asset, or tested in-game interface. Those assets must be created and previewed in Unreal Editor.

## Screen layout

Use a landscape layout for the initial third-person prototype.

- Lower-left: one floating/anchored virtual joystick for movement.
- Right half: a camera-look drag region. Dragging here rotates the controller/camera only; it must not rotate the character's world or the level.
- Lower-right action cluster:
  - Jump
  - Attack
  - Dodge / Dash
  - Block (hold)
- Optional ability row above the action cluster:
  - Jutsu 1
  - Jutsu 2
  - Jutsu 3

Keep buttons large enough for thumbs and leave a safe margin from Android system gesture areas. Avoid covering the center of the screen, where the character and enemies need to remain visible.

## Input actions

| Action | Enhanced Input type | Touch behavior |
|---|---|---|
| IA_Move | Axis2D | Virtual joystick; continuous while held |
| IA_Look | Axis2D | Right-side drag; continuous while dragging |
| IA_Jump | Boolean | Press to jump |
| IA_Attack | Boolean | Tap to start an attack |
| IA_Dodge | Boolean | Tap to dash/dodge |
| IA_Block | Boolean | Active while finger is held; stop on release |
| IA_Jutsu1 | Boolean | Tap to request ability 1 |
| IA_Jutsu2 | Boolean | Tap to request ability 2 |
| IA_Jutsu3 | Boolean | Tap to request ability 3 |

These are proposed action names. Create matching Input Action assets and bind them in the character/controller Blueprint when Unreal Editor is available.

## Camera and movement rules

1. Read movement input relative to controller yaw, not the actor's current yaw.
2. Apply look drag to controller yaw and pitch only.
3. Clamp pitch to a comfortable range and prevent camera roll.
4. Do not apply look input to the level/world root.
5. Keep camera rotation separate from movement direction.
6. Start with conservative look sensitivity and tune on a real phone.
7. Ensure the virtual joystick does not also trigger the look region.

## Gameplay priority rules

- Jump is ignored or buffered according to the grounded/coyote-time policy; do not trigger repeated jumps from one long press.
- Attack requests are ignored during incompatible locked actions, or queued only if a deliberate combo window is open.
- Block is a held action and must end when the touch is released or cancelled.
- Dodge has a short cooldown and should not retrigger repeatedly from one touch.
- Jutsu requests require enough resource/cooldown readiness and should play the character's existing hand-seal candidates only after their timing has been visually verified.
- UI touch must not leak through to world taps or unintended camera movement.

## Suggested UMG widget structure

- `WBP_MobileHUD`
  - `WBP_VirtualJoystick` (or a suitable touch interface component)
  - `LookTouchRegion`
  - `Btn_Jump`
  - `Btn_Attack`
  - `Btn_Dodge`
  - `Btn_Block`
  - `Btn_Jutsu1`, `Btn_Jutsu2`, `Btn_Jutsu3`

The exact widget implementation depends on the chosen Unreal touch interface approach. Do not create placeholder text files with `.uasset` extensions; Unreal assets must be saved by Unreal Editor.

## Test checklist (not yet performed)

- [ ] Movement joystick works in all four directions.
- [ ] Camera drag changes controller yaw/pitch only.
- [ ] Camera pitch is clamped and camera roll stays zero.
- [ ] Releasing the joystick stops movement.
- [ ] Releasing Block ends blocking.
- [ ] Each tap triggers one action, not repeated actions.
- [ ] Buttons remain usable near screen edges on the target Android device.
- [ ] UI does not block interaction with enemies unintentionally.
- [ ] Character movement does not rotate the entire level.
- [ ] Performance and touch responsiveness checked on device.

## Current limitation

No Unreal Editor or Android packaged build has been run in this workflow. This is a design specification only; it is not a functioning touch-control system yet.
