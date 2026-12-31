---
title: "Camera views"
description: "This guide shows live pictures of the world on things in it: security monitors, rear-view mirrors, looking glasses and portals."
part: "making-games"
slug: "making-games/camera-views"
order: 158
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Camera views

This guide shows live pictures of the world on things in it: security monitors, rear-view mirrors, looking glasses and portals. Read it when a part should show what another place looks like now.

Camera views: a part shows the world live, as seen from somewhere else: a security monitor, a car's rear-view mirror, a looking glass, a portal you see through. This is skill, not a template: choose every size, place and pace for the game asked for.

1. Give the part a game material with a `view`. `{"camera": "hall-cam"}` is what that object sees along its front (its own -Z), with its own `fov`, `near`, `far` and exposure (automatic, so a dim room's monitor shows a sunny yard clearly, or its `exposure`): any object serves, an empty on a wall, a drone or a car, and it needs no `camera` on. `{"camera": "behind-me", "mirror": true}` turns the picture left to right, a rear-view mirror: an empty the car holds at the mirror, facing back. `{"mirror": true}` alone is a looking glass, reflected for where the player stands. `{"portal": "exit-door"}` shows what lies in front of another part, at the right depth for where the player stands. The object a view names is placed first: one the game doesn't have is refused.

2. The part. A camera's view goes on any part with UVs, a model's own screen material too; a mirror and a portal need a `plane` or a `box`. `size` ([across, down], 16 to 1024 each way, 512 by 512 unless set) is the most pixels it is drawn at: match its shape to the face's, or a camera's picture stretches; small suits a chunky pixel-art monitor. Make the material `basic` to show the picture alone, as a monitor or a portal does, or `standard` for glass the room's light also falls on. Its `colour` tints the picture (white shows it as it is, green suits a night camera), and `map` is the still shown where views can't be drawn: WebGL2 browsers and the simple look.

3. Pace. Each view on screen is the world drawn once more, so keep few in sight at once. `redraw` says how often: `every_frame` for a mirror or a portal the player walks up to, `every_other`, or `on_change` for a camera over a room where little moves. The world's `camera_view_redraw` sets every view that says none, and `/tune` times it. A view out of sight costs nothing, and on a wall of monitors each may update less often. One scene shows 32 views; past that, some may not show.

4. Scripts. `part.TextureContent = Content.fromCamera(camera)` has any part show what any object in play sees, copies made in play too: a monitor's channel button, a drone's screen. `Content.none` gives the part its own look back. A script never reads the picture: to know who a camera sees, cast a ray from it. For a camera on a HUD, a phone or a display with words beside it, use a screen's `<img src="view:camera-id">` (the `world screens` guide).

5. Walking through. A portal shows the way but moves nobody: a script carries the player, as the example does. Make both sides thin boxes with no `body`, so they stop nobody, fronts to their rooms. The player keeps looking the way they looked, so turn the far side for walking in and walking out to go the same way.

6. Left out of views: grass, water, decals, particles, ink lines, the flat stand-ins of far things and screen effects, so aim cameras at rooms, streets and people rather than a meadow or a lake. A view seen in a view shows its last picture, so two mirrors facing each other work.

Portal worked example: A worked example, scripts/portal.luau, a rule's script that carries players through a portal and gives a monitor a drone's sight: the calls in use, not a portal to copy.

```luau
-- scripts/portal.luau, a rule: walking into either side of a portal comes out of the other, and a monitor shows what a drone sees.
-- A worked example of the calls, not a portal to copy: choose every size, place and reach for the game asked for.
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local REACH = 0.4 -- metres in front of a side where a walker goes through
local CLEAR = 0.7 -- metres in front of the other side where they come out, past its own REACH

game.Loaded:Connect(function()
  local monitor = workspace:FindFirstChild("Monitor")
  monitor.TextureContent = Content.fromCamera(workspace:FindFirstChild("Drone"))
end)

-- Each side is a thin box that stops nobody, its front (its own -Z) to its room.
local function carry(from, to, body)
  local at = from.CFrame:PointToObjectSpace(body.Position)
  local half = from.Size / 2
  local inside = math.abs(at.X) < half.X and math.abs(at.Y) < half.Y + 0.2
  if not inside or at.Z > 0 or at.Z < -REACH then
    return false
  end
  -- What is on the left of one side, seen from in front, is on the right of the other.
  body.Position = to.CFrame:PointToWorldSpace(Vector3.new(-at.X, at.Y, -CLEAR))
  return true
end

RunService.Heartbeat:Connect(function()
  local here = workspace:FindFirstChild("Portal here")
  local there = workspace:FindFirstChild("Portal there")
  for _, player in Players:GetPlayers() do
    local body = player.Character
    if body and not carry(here, there, body) then
      carry(there, here, body)
    end
  end
end)
```
