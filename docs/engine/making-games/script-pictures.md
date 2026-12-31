---
title: "Script pictures"
description: "This guide shows how a script draws pictures while the game plays: maps that fill in, fog that clears and paint that players spray."
part: "making-games"
slug: "making-games/script-pictures"
order: 21
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Script pictures

This guide shows how a script draws pictures while the game plays: maps that fill in, fog that clears and paint that players spray. Read it when a picture in the game should change as people play.

Script pictures: a Luau script makes pictures while the game plays, the way Roblox's `EditableImage` does: a map that fills in as rooms are cleared, fog of war, a wall players paint, pixel art grown from a seed. This is skill, not a template: choose every size and colour for the game asked for.

1. Make it once with a `Name`: `AssetService:CreateEditableImage({ Size = Vector2.new(256, 256), Name = "fog" })`. Ask by that `Name` in each call: it gives the same picture back, pixels and all. An unnamed picture lives only while a part wears it.

2. Draw with Roblox's calls: `DrawRectangle`, `DrawCircle`, `DrawLine`, `DrawImage`, and `WritePixelsBuffer` and `ReadPixelsBuffer` with 4 bytes a pixel. Positions are pixels from the top left. `Enum.ImageCombineType`: `Overwrite` (the start) replaces, and with transparency 1 erases; `AlphaBlend` lays colour over (`DrawImage`'s start); `BlendSourceOver` also over clear pixels; `Add` brightens; `Subtract` darkens; `Multiply` tints. Circles and lines have soft edges unless `Enum.AntiAliasing.Disabled`. `DrawImageTransformed(position, scale, rotation, image, options)` stamps another picture round its middle, turned in degrees, stretched or mirrored (a negative scale): a dial's needle, a spinning coin; `SamplingMode = Enum.ResamplerMode.Pixelated` keeps pixel art crisp. `DrawText(position, text, color, transparency, { Scale = 2 })` writes in the engine's pixel font and gives back its size. Cashel adds `DrawCircleOutline(center, radius, thickness, color, transparency)`, a ring whose stroke is centred on `radius` (combined and soft-edged as `DrawCircle` is), far cheaper than a circle of lines, and `Clear(color, transparency)`, or `Clear()` for clear, which fills the whole picture for less than a rectangle.

3. Show it: `part.TextureContent = Content.fromObject(image)` on a plain part, a MeshPart or a part with a `Material`, from the end of the tick; its clear pixels show through only on a see-through part (`Transparency` above 0). A screen's `<img src="image:fog">` shows a named one. `Content.fromCamera(camera)`: a live view (`camera views`).

4. Limits: 1,024 pixels a side, 64 pictures and 4 MiB of pixels in play. Work (a call may use 10.4 million alone at 60 ticks a second, 1.155 million online): 2,000 a call, 20,000 to make one, 8 a pixel copied (`Overwrite`, writes, reads), 100 a pixel blended, 1,500 a pixel along a line, and 60,000 for each 64 by 64 tile a call first changes (the `script speed` guide has the rest): a `Clear` of 256 by 256 pixels costs about 70,000, a blended rectangle over it 7.5 million. Draw only what changed each tick, and big pictures in `game.Loaded`.

5. The pixels are saved with the game, come back with a rollback and are the same on every machine.

Fog worked example: A worked example, scripts/fog.luau, a rule's script clearing fog of war where the players walk: the calls in use, not a fog to copy.

```luau
-- scripts/fog.luau, a rule: fog of war over the map, cleared where the players walk.
-- A worked example of the calls, not a fog to copy: choose every size, colour and reach for the game asked for.
local AssetService = game:GetService("AssetService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local SIDE = 128 -- pixels each way, over the whole sheet

-- The same Name gives the same picture back in every call, pixels and all.
local function fog()
  return AssetService:CreateEditableImage({ Size = Vector2.new(SIDE, SIDE), Name = "fog" })
end

game.Loaded:Connect(function()
  local image = fog()
  -- Solid black to start: nothing seen yet.
  image:DrawRectangle(Vector2.zero, image.Size, Color3.new(0, 0, 0), 0)
  -- A thin sheet lying over the map wears it. It is a little see-through, so the fog's clear pixels
  -- show the ground; a screen shows it too, with <img src="image:fog">.
  local sheet = workspace:FindFirstChild("Fog sheet")
  sheet.Transparency = 0.05
  sheet.TextureContent = Content.fromObject(image)
end)

RunService.Heartbeat:Connect(function()
  local image = fog()
  local sheet = workspace:FindFirstChild("Fog sheet")
  for _, player in Players:GetPlayers() do
    local body = player.Character
    if body then
      -- Where the player stands, in the sheet's pixels from its top left corner.
      local d = body.Position - sheet.Position
      local at = Vector2.new(d.X / sheet.Size.X + 0.5, d.Z / sheet.Size.Z + 0.5) * SIDE
      -- A clear circle with a soft edge erases the fog where the player can see: only the pixels
      -- that changed cost work.
      image:DrawCircle(at, 6, Color3.new(0, 0, 0), 1, Enum.ImageCombineType.Overwrite)
    end
  end
end)
```
