---
title: "Files"
description: "A Cashel game is a small folder of plain files that any AI or text editor can read and write."
part: "making-games"
slug: "making-games/files"
order: 1
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Files

A Cashel game is a small folder of plain files that any AI or text editor can read and write. This guide shows a whole small game as files: game.json, one scene and one script. Read it first to see how the parts fit together.

A game is a folder of files: game.json, a scene file in scenes/\<id>.json and a script in scripts/\<id>.luau. Make it with create_game, then read game.json and keep its id and every key; the example's id is yard.

## game.json

```json game.json
{
  "id": "yard", "title": "Yard", "space": "3d", "scenes": [], "art": {},
  "state": {
  "plate": {"label": "Plate", "fields": {
    "pressed": {"label": "Pressed", "type": "bool", "default": false},
    "glow": {"label": "Glow", "type": "number", "min": 0, "max": 10, "step": 0.1, "default": 8}
  }}
},
  "inputs": {"forward":{"label":"Forward","bindings":["key:w"]},"back":{"label":"Back","bindings":["key:s"]},"left":{"label":"Left","bindings":["key:a"]},"right":{"label":"Right","bindings":["key:d"]}},
  "rules": {}, "assets": {}, "materials": {}
}
```

id identifies the game; title is its name; space is 2d or 3d; scenes lists its scene ids (the Studio updates it when a scene is saved) and start_scene the one it starts on, the first if absent. The art object accepts palette, style_words, references, pixel_size, polygon_budget, sound_mood, shape, detail, colours and mood. Use style_words for a list of style names, sound_mood for text about sound, and mood for a light and weather object. State declares shared components and their fields. A number, vector or vector3 field needs min, max and a positive step as well as a default. Inputs declares labelled actions and their bindings; rules runs scripts for the game; assets lists its files; materials holds its materials. Keep every key when editing. Write this first, then the script and scene below.

Use a Scene for an independent stage, menu, level or track that resets on entry. Use a Region for connected zones in one continuous world that preserve state. Use a Linked Copy for a reusable prefab placed across objects or scenes. The `scenes` guide says how a game changes scene. Pass the scene id in scene to playtest_game, take_game_screenshot or check_game_picture to inspect that stage. Leave it out to check the normal start.

## scenes/yard.json

```json scenes/yard.json
{
  "id": "yard", "name": "Yard",
  "children": [
    {"id":"ground","name":"Ground","shape":"box","position":[0,-0.25,0],"scale":[24,0.5,24],"body":"static","colour":"#4a5a3a"},
    {"id":"sun","name":"Sun","light":"directional","rotation":[-12,40,0],"intensity":20000,"colour":"#ffb070"},
    {"id":"player","name":"Player","shape":"capsule","position":[-8,1,0],"scale":[0.8,0.9,0.8],"body":"kinematic","player":1,
      "behaviours":{"move":{"type":"character.move","settings":{"walk_speed":5.0}}},
      "children":[{"id":"camera","name":"Camera","camera":true,"position":[0,3,6],"rotation":[-20,0,0]}]},
    {"id": "plate", "name": "Plate", "script": "plate", "shape": "box", "position": [0.0, 0.05, -3.0], "scale": [1.5, 0.1, 1.5], "body": "static", "sensor": true, "state": {"plate": {"pressed": false}}},
  {"id": "lamp", "name": "Lamp", "position": [0.0, 3.0, -6.0], "light": "point", "intensity": 50.0}
  ]
}
```

The built-in 3D shapes are none, box, sphere, capsule, plane, cylinder and cone, each 1 metre across before scale. A cylinder and a cone stand upright with flat ends, 1 metre tall, so a pillar, pipe, barrel, wheel, traffic cone or tent roof needs no model: scale [0.6,3,0.6] is a pillar 3 metres tall. To show a model from the game's assets, put `{"bind":{"model":"my-model"}}` on the node. The light kinds are directional, point, spot, rect_area and hemisphere. Body is static, dynamic or kinematic. Player is the seat number. Behaviours is an object keyed by each behaviour's own name. Type names the behaviour and settings holds its values. Camera true makes a camera. Children nests objects under their parent. Script names a script without its folder or extension. State gives this object's component field values. Each component needs at least one declared field.

## scripts/plate.luau

```luau scripts/plate.luau
-- scripts/plate.luau: the first player to step on the plate makes the lamp glow brighter.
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

Write these with write_game_file and change them with edit_game_file; the answer shows each file as the Studio kept it. The `file kinds` guide says what every other kind of file holds.
