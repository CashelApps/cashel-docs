---
title: "BloomEffect"
description: "The world's glow round bright things, as Roblox's, for everyone: Instance.new(\"BloomEffect\", game.Lighting) or game.Lighting.Bloom."
part: "scripting"
slug: "scripting/familiar-object-names/bloomeffect"
order: 66
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# BloomEffect

The world's glow round bright things, as Roblox's, for everyone: `Instance.new("BloomEffect", game.Lighting)` or `game.Lighting.Bloom`. The world has one, on `Lighting`: making one turns it on with what it was set up with and Roblox's starting values for the rest, and `Destroy`, a nil `Parent` or `Enabled = false` turns it off. What it holds is game state, over `game.lighting` and `game.set_lighting` (`bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`): saved, rolled back and carried to every player. It starts as the world's own `bloom_strength`, `bloom_radius` and `bloom_threshold` draw it. One made while the script loads is set up on the game's first tick. `TweenService` tweens its numbers. Given a camera as its parent instead, it is that camera's alone, for its player: `Instance.new("BloomEffect", player.CurrentCamera)`. The camera then draws with it in place of the world's; `Enabled = false` turns it off for that player, and `Destroy` or a nil `Parent` gives them the world's again.

- `.Enabled` (boolean, settable): Whether it glows; it can't be tweened.
- `.Intensity` (number, settable): How much glow is added, from 0 to 10: 1 on a new one.
- `.Size` (number, settable): How far the glow spreads, from 0 to 56: 24 on a new one.
- `.Threshold` (number, settable): How bright, after exposure, something must be to glow, from 0 (everything a little) to 4: 2 on a new one.
- `.Parent` (any, settable): `game.Lighting`, for everyone, a camera, for its player alone, or nil to turn it off.
- `.Name` (string, settable): `Bloom` until set.
- `.ClassName` (string): `BloomEffect`.
- `:Destroy()`: Turns it off, or gives a camera the world's again.
- `:IsA(class: string)`: True for `"BloomEffect"`, `"PostEffect"` and `"Instance"`.
