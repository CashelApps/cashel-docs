---
title: "ColorCorrectionEffect"
description: "The world's colour correction, as Roblox's, for everyone: Instance.new(\"ColorCorrectionEffect\", game.Lighting) or game.Lighting.ColorCorrection, kept as a BloomEffect is (colour_correction_enabled, colour_brightness, colour_contrast, colour_saturation, colour_tint)."
part: "scripting"
slug: "scripting/familiar-object-names/colorcorrectioneffect"
order: 67
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ColorCorrectionEffect

The world's colour correction, as Roblox's, for everyone: `Instance.new("ColorCorrectionEffect", game.Lighting)` or `game.Lighting.ColorCorrection`, kept as a `BloomEffect` is (`colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`). It starts as the world's own `contrast`, `saturation` and `tint_colour` draw it; turned off, the picture has none of them.

- `.Enabled` (boolean, settable): Whether it shows; it can't be tweened.
- `.Brightness` (number, settable): Added to every colour, most in the shadows, from -1 to 1: 0 on a new one.
- `.Contrast` (number, settable): From -1 (flat) to 1: 0 on a new one.
- `.Saturation` (number, settable): From -1 (black and white) to 1: 0 on a new one.
- `.TintColor` (Color3, settable): Every colour is multiplied by it: white on a new one.
- `.Parent` (any, settable): `game.Lighting`, for everyone, a camera, for its player alone, or nil to turn it off.
- `.Name` (string, settable): `ColorCorrection` until set.
- `.ClassName` (string): `ColorCorrectionEffect`.
- `:Destroy()`: Turns it off, or gives a camera the world's again.
- `:IsA(class: string)`: True for `"ColorCorrectionEffect"`, `"PostEffect"` and `"Instance"`.
