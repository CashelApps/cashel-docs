---
title: "A small game as files"
description: "A whole small Cashel game in three files: game.json, one scene and one Luau script, with what each part means."
order: 2
---

A Cashel game is a folder of plain text files. This page shows a whole small game in three files: the player walks onto a plate, and a lamp glows brighter.

An agent makes a new game with the `create_game` tool, then writes these files with `write_game_file` and changes them with `edit_game_file`. A builder can read and change the same files.

## game.json

```json
{
  "id": "yard", "title": "Yard", "space": "3d", "scenes": [], "art": {},
  "state": {
    "plate": {"label": "Plate", "fields": {"pressed": {"label": "Pressed", "type": "bool", "default": false}}}
  },
  "inputs": {
    "forward": {"label": "Forward", "bindings": ["key:w"]},
    "back": {"label": "Back", "bindings": ["key:s"]},
    "left": {"label": "Left", "bindings": ["key:a"]},
    "right": {"label": "Right", "bindings": ["key:d"]}
  },
  "rules": {}, "assets": {}, "materials": {}
}
```

- `id` names the game, and `title` is the name players see.
- `space` is `2d` or `3d`.
- `scenes` lists the game's scenes. The Studio keeps it up to date.
- `state` declares the game's shared state: here a `plate` component with one true-or-false field, `pressed`.
- `inputs` declares the game's controls and the keys bound to them.
- Keep every key when changing the file.

## scenes/yard.json

```json
{
  "id": "yard", "name": "Yard",
  "children": [
    {"id": "ground", "name": "Ground", "shape": "box", "position": [0, -0.25, 0], "scale": [24, 0.5, 24], "body": "static", "color": "#4a5a3a"},
    {"id": "sun", "name": "Sun", "light": "directional", "rotation": [-12, 40, 0], "intensity": 20000, "color": "#ffb070"},
    {"id": "player", "name": "Player", "shape": "capsule", "position": [-8, 1, 0], "scale": [0.8, 0.9, 0.8], "body": "kinematic", "player": 1,
      "behaviours": {"move": {"type": "character.move", "settings": {"walk_speed": 5.0}}},
      "children": [{"id": "camera", "name": "Camera", "camera": true, "position": [0, 3, 6], "rotation": [-20, 0, 0]}]},
    {"id": "plate", "name": "Plate", "script": "plate", "shape": "box", "position": [0, 0.05, -3], "scale": [1.5, 0.1, 1.5], "body": "static", "sensor": true, "state": {"plate": {"pressed": false}}},
    {"id": "lamp", "name": "Lamp", "position": [0, 3, -6], "light": "point", "intensity": 50}
  ]
}
```

- Sizes are in metres and angles in degrees, with Y up.
- `shape` is a built-in shape such as `box` or `capsule`.
- `light` is `directional`, `point`, `spot`, `rect_area` or `hemisphere`.
- `body` is `static`, `dynamic` or `kinematic`.
- `player` is the player's seat number.
- `behaviours` is an object keyed by each behaviour's own name, never a list. `type` names the behaviour and `settings` holds its values.
- `camera: true` makes a camera, and `children` puts objects under their parent.
- `script` names a script by its id, without its folder or extension.
- `sensor: true` lets the player walk over the plate instead of being stopped by it.

## scripts/plate.luau

```luau
-- The first player to step on the plate makes the lamp glow brighter.
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local plate = script.Parent

plate.Touched:Connect(function(other)
    if Players:GetPlayerFromCharacter(other) and not plate:GetAttribute("pressed") then
        plate:SetAttribute("pressed", true)
        local glow = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        TweenService:Create(workspace.Lamp, glow, { Brightness = 8 }):Play()
    end
end)
```

The script is written the way Roblox scripts are. It keeps `pressed` in the plate's shared state, so the value is saved with the game and other scripts can read it. A script can also keep a value in a variable or wait a few seconds, as [Variables and waits](https://docs.cashel.io/engine/making-games/luau/#variables-and-waits) explains.

## Next

- [Full examples](https://docs.cashel.io/engine/scripting/examples/) has a timer, a saved best score, a health bar, a shader and controls, with all the code.
- [Game files](https://docs.cashel.io/engine/game-files/) lists every field each file takes.
- [Scripting](https://docs.cashel.io/engine/scripting/) lists every call a script can make.
- [Studio tools](https://docs.cashel.io/studio/tools/) lists every tool an agent calls.
