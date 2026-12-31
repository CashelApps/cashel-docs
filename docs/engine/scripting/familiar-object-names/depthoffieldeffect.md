---
title: "DepthOfFieldEffect"
description: "The world's lens blur, as Roblox's, for everyone: Instance.new(\"DepthOfFieldEffect\", game.Lighting) or game.Lighting.DepthOfField, kept as a BloomEffect is (depth_of_field_enabled, far_intensity, focus_distance, in_focus_radius, near_intensity)."
part: "scripting"
slug: "scripting/familiar-object-names/depthoffieldeffect"
order: 68
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DepthOfFieldEffect

The world's lens blur, as Roblox's, for everyone: `Instance.new("DepthOfFieldEffect", game.Lighting)` or `game.Lighting.DepthOfField`, kept as a `BloomEffect` is (`depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius`, `near_intensity`). What is within `InFocusRadius` of `FocusDistance` stays sharp; the blur grows beyond it, to `FarIntensity` of the widest at twice the band's far edge and to `NearIntensity` at the camera. While on it replaces the world's own `aperture` lens, and while off nothing blurs, a camera's `aperture` included. A world with an `aperture` has one on from the start, focused at its `focus`; one that focuses itself (no `focus`) reads 0.05, as a new one does, so set `FocusDistance` when changing its blur.

- `.Enabled` (boolean, settable): Whether it blurs; it can't be tweened.
- `.FarIntensity` (number, settable): How much things far behind the focus blur, from 0 to 1: 0.75 on a new one.
- `.FocusDistance` (number, settable): Metres from the camera to the middle of what is sharp, from 0 to 200: 0.05 on a new one.
- `.InFocusRadius` (number, settable): Metres either side of the focus that stay sharp, from 0 to 50: 10 on a new one.
- `.NearIntensity` (number, settable): How much things nearer than the focus blur, from 0 to 1: 0.75 on a new one.
- `.Parent` (any, settable): `game.Lighting`, for everyone, a camera, for its player alone, or nil to turn it off.
- `.Name` (string, settable): `DepthOfField` until set.
- `.ClassName` (string): `DepthOfFieldEffect`.
- `:Destroy()`: Turns it off, or gives a camera the world's again.
- `:IsA(class: string)`: True for `"DepthOfFieldEffect"`, `"PostEffect"` and `"Instance"`.
