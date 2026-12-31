---
title: "Familiar object names"
description: "Many Luau game scripts already use names such as Workspace, Players, Instance and TweenService."
part: "scripting"
slug: "scripting/familiar-object-names"
order: 29
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Familiar object names

Many Luau game scripts already use names such as Workspace, Players, Instance and TweenService. Cashel offers its own versions of these familiar names, built from its script calls, so a script written in that style mostly works as it is. Each name has a page of its own, saying what it does and, for the few it refuses, what to write instead.

Script API 2 adds object names many Luau games already use, built from the `game` functions, so they reach nothing those functions cannot. Cashel's names are its own, written from scratch; they follow a familiar style but make no claim to match any other product.

Connect to events while the script loads, at its top level: the connection then lasts the whole game. A script keeps nothing in its own variables between calls, so keep what must last in an attribute (`part:SetAttribute("coins", 3)`). The game keeps every attribute a script sets with its name in quotes as shared state, so nothing needs declaring first, and an attribute keeps the kind of value it started with. A name marked *refuses* is there so a familiar script gets a plain explanation of what to write instead.

Since script API 146 an attribute also keeps richer values. One first set to text (`SetAttribute("owner", "")`) keeps text, such as a player's name, or any plain value in its place: a number, true or false, or a table or list of them, with `Vector3`s, `Color3`s and objects in play inside, such as a quest log or an inventory. One first set to a `Vector3` keeps a 3D position (in a 3D game; a 2D game keeps its x and y), and one first set to a `Color3` a colour. A table is kept as text, and one object keeps at most 384 bytes of text across all its text attributes: keep longer or private data with `game.keep`, and big lists as one small attribute on each of several objects. What `GetAttribute` gives for a table is a new table each time: change it, then write it back with `SetAttribute`.

Since script API 250 an attribute can point at another object: a turret's target, a rider's horse, the door a key opens. One first set to an object (`turret:SetAttribute("target", workspace.Boat)`) keeps an object, and `SetAttribute("target", nil)` clears it. `GetAttribute` gives the object itself, or nil when there is none, and nil by itself from the moment the object leaves play, so there is nothing to clean up when a target is destroyed. It is saved, undone by a rollback and sent to other players as every value is. A copy whose own part an attribute points at points at its own copy of that part. An object in play can point at a copy from `Clone` once the copy's Parent is `workspace`, and copies can point at each other before that; the copy comes into play as the tick ends, and until then only the call that made it reads it there. An object made again after it left play, by a respawn or a reset, is a new one: point at it again.

An event carries data the same way: `game.emit_with("scored", { by = part, points = 3 })` raises it, and each script that hears it reads `game.event_data()` in its `on_event`.

```luau
local chest = script.Parent

function on_event(self, name)
    if name == "opened" then
        local data = game.event_data() -- { by = <object>, at = <Vector3> }
        local log = chest:GetAttribute("log")
        if log == "" then log = {} end
        table.insert(log, data.by.Name)
        chest:SetAttribute("log", log)
        chest:SetAttribute("owner", data.by.Name)
        chest:SetAttribute("opened_at", data.at)
        chest:SetAttribute("glow", Color3.fromRGB(255, 200, 40))
    end
end
```

```luau
local RunService = game:GetService("RunService")
local coin = script.Parent

coin.Touched:Connect(function(other)
    if other.Name == "Hero" then
        other:SetAttribute("coins", other:GetAttribute("coins") + 1)
        coin:Destroy()
    end
end)

RunService.Heartbeat:Connect(function(dt)
    coin.Position += Vector3.new(0, math.sin(time() * 2) * dt, 0)
end)
```

## The names

- [Globals](https://docs.cashel.io/engine/scripting/familiar-object-names/globals/): A few familiar functions and names, such as print, warn, workspace and script, work in every script without reaching for any object first.
- [On `game`](https://docs.cashel.io/engine/scripting/familiar-object-names/on-game/): The game object holds the familiar services, such as Workspace, Players and Lighting, and a few functions of its own, such as GetService.
- [`Vector3`](https://docs.cashel.io/engine/scripting/familiar-object-names/vector3/): A position, direction or size in 3D.
- [`CFrame`](https://docs.cashel.io/engine/scripting/familiar-object-names/cframe/): A position with a rotation.
- [`Color3`](https://docs.cashel.io/engine/scripting/familiar-object-names/color3/): A colour, with red, green and blue from 0 to 1.
- [`Enum`](https://docs.cashel.io/engine/scripting/familiar-object-names/enum/): Named choices.
- [`task`](https://docs.cashel.io/engine/scripting/familiar-object-names/task/): Calling functions now or later, and pausing the running one.
- [`Instance`](https://docs.cashel.io/engine/scripting/familiar-object-names/instance/): Objects come from the scene, so there is nothing to make here.
- [`Workspace`](https://docs.cashel.io/engine/scripting/familiar-object-names/workspace/): The objects in play: the global workspace.
- [`Storage`](https://docs.cashel.io/engine/scripting/familiar-object-names/storage/): ServerStorage and ReplicatedStorage: the scene's objects as templates.
- [`RunService`](https://docs.cashel.io/engine/scripting/familiar-object-names/runservice/): The tick.
- [`Players`](https://docs.cashel.io/engine/scripting/familiar-object-names/players/): The players, numbered from 1.
- [`ContextActionService`](https://docs.cashel.io/engine/scripting/familiar-object-names/contextactionservice/): The game's controls, by the actions it declares.
- [`UserInputService`](https://docs.cashel.io/engine/scripting/familiar-object-names/userinputservice/): Scripts read keys and pads through the game's own actions, so their members stop with an error that points to ContextActionService:BindAction.
- [`InputObject`](https://docs.cashel.io/engine/scripting/familiar-object-names/inputobject/): One input, as UserInputService's events hand it over.
- [`Mouse`](https://docs.cashel.io/engine/scripting/familiar-object-names/mouse/): A player's mouse, from player:GetMouse().
- [`ClickDetector`](https://docs.cashel.io/engine/scripting/familiar-object-names/clickdetector/): Hears players click a part: Instance.new("ClickDetector", script.Parent) or workspace.Card, made and connected while the script loads.
- [`Part`](https://docs.cashel.io/engine/scripting/familiar-object-names/part/): An object in play, a template or a copy not in play yet.
- [`Script`](https://docs.cashel.io/engine/scripting/familiar-object-names/script/): The global script: the script that is running.
- [`Player`](https://docs.cashel.io/engine/scripting/familiar-object-names/player/): A player.
- [`SpawnLocation`](https://docs.cashel.io/engine/scripting/familiar-object-names/spawnlocation/): A start point, as Roblox's: a scene object with the start_point behaviour, which is a Part with these too.
- [`Tool`](https://docs.cashel.io/engine/scripting/familiar-object-names/tool/): A thing made to be held, as Roblox's: a scene object or a copy with the holdable behaviour, which is a Part with these too, and for which obj:IsA("Tool") is true once the game runs.
- [`Backpack`](https://docs.cashel.io/engine/scripting/familiar-object-names/backpack/): A player's put-away Tools, as Roblox's: player.Backpack.
- [`StarterPack`](https://docs.cashel.io/engine/scripting/familiar-object-names/starterpack/): The tools every character the game gives a player starts with, as Roblox's: game.StarterPack.
- [`StarterGear`](https://docs.cashel.io/engine/scripting/familiar-object-names/startergear/): The tools scripts gave one player beyond the StarterPack, as Roblox's: player.StarterGear.
- [`BrickColor`](https://docs.cashel.io/engine/scripting/familiar-object-names/brickcolor/): One of Roblox's named colours, which name teams.
- [`Signal`](https://docs.cashel.io/engine/scripting/familiar-object-names/signal/): An event such as Touched or Heartbeat.
- [`Connection`](https://docs.cashel.io/engine/scripting/familiar-object-names/connection/): What Connect returns.
- [`RaycastParams`](https://docs.cashel.io/engine/scripting/familiar-object-names/raycastparams/): Which objects a workspace:Raycast sees.
- [`OverlapParams`](https://docs.cashel.io/engine/scripting/familiar-object-names/overlapparams/): Filters and a limit for workspace overlap queries.
- [`RaycastResult`](https://docs.cashel.io/engine/scripting/familiar-object-names/raycastresult/): What a ray met: what workspace:Raycast returns.
- [`TweenInfo`](https://docs.cashel.io/engine/scripting/familiar-object-names/tweeninfo/): How a tween plays.
- [`TweenService`](https://docs.cashel.io/engine/scripting/familiar-object-names/tweenservice/): Smooth changes run by the engine on game ticks: game:GetService("TweenService").
- [`Lighting`](https://docs.cashel.io/engine/scripting/familiar-object-names/lighting/): The world's look while the game plays, as Roblox's: game:GetService("Lighting") or game.Lighting, with the screen effects on it.
- [`Sky`](https://docs.cashel.io/engine/scripting/familiar-object-names/sky/): A world's sun, moon and stars, made with Instance.new("Sky", game.Lighting).
- [`Atmosphere`](https://docs.cashel.io/engine/scripting/familiar-object-names/atmosphere/): Roblox's Atmosphere on Lighting, made with Instance.new("Atmosphere", game.Lighting).
- [`BloomEffect`](https://docs.cashel.io/engine/scripting/familiar-object-names/bloomeffect/): The world's glow round bright things, as Roblox's, for everyone: Instance.new("BloomEffect", game.Lighting) or game.Lighting.Bloom.
- [`ColorCorrectionEffect`](https://docs.cashel.io/engine/scripting/familiar-object-names/colorcorrectioneffect/): The world's colour correction, as Roblox's, for everyone: Instance.new("ColorCorrectionEffect", game.Lighting) or game.Lighting.ColorCorrection, kept as a BloomEffect is (colour_correction_enabled, colour_brightness, colour_contrast, colour_saturation, colour_tint).
- [`DepthOfFieldEffect`](https://docs.cashel.io/engine/scripting/familiar-object-names/depthoffieldeffect/): The world's lens blur, as Roblox's, for everyone: Instance.new("DepthOfFieldEffect", game.Lighting) or game.Lighting.DepthOfField, kept as a BloomEffect is (depth_of_field_enabled, far_intensity, focus_distance, in_focus_radius, near_intensity).
- [`AnimationTrack`](https://docs.cashel.io/engine/scripting/familiar-object-names/animationtrack/): A sprite animation's track, from obj:LoadAnimation or obj:Play, shaped like Roblox's.
- [`Animation`](https://docs.cashel.io/engine/scripting/familiar-object-names/animation/): Names a clip for an Animator to load: Instance.new("Animation"), then set AnimationId to the clip's name, such as "walk" or a model's "Armature|run".
- [`Explosion`](https://docs.cashel.io/engine/scripting/familiar-object-names/explosion/): A blast, as Roblox's: Instance.new("Explosion"), set its Position, BlastRadius and BlastPressure, then its Parent to workspace to set it off, once, as the call's batch ends, after its breaks.
- [`Highlight`](https://docs.cashel.io/engine/scripting/familiar-object-names/highlight/): Lays a colour over an object and draws a line round it, as Roblox's: Instance.new("Highlight", part), made in a call or while the script loads, or part:FindFirstChildOfClass("Highlight").
- [`Sound`](https://docs.cashel.io/engine/scripting/familiar-object-names/sound/): A sound that plays from an object, or everywhere, as Roblox's: Instance.new("Sound", part), made in a call or while the script loads; a scene object's own sound, part:FindFirstChild("Sound"); or another found by its name in a call.
- [`SoundService`](https://docs.cashel.io/engine/scripting/familiar-object-names/soundservice/): The world's sounds, heard everywhere: Instance.new("Sound", SoundService) makes one, and SoundService:FindFirstChild(name) finds one by its name.
- [`ParticleEmitter`](https://docs.cashel.io/engine/scripting/familiar-object-names/particleemitter/): An object's particle emitter, as Roblox's: part:FindFirstChildOfClass("ParticleEmitter"), found in a call or while the script loads.
- [`Animator`](https://docs.cashel.io/engine/scripting/familiar-object-names/animator/): Loads an object's animations.
- [`Bone`](https://docs.cashel.io/engine/scripting/familiar-object-names/bone/): One bone of the skeleton of an object's 3D model, found with obj:FindFirstChild(name, true) or obj:GetDescendants().
- [`Motor6D`](https://docs.cashel.io/engine/scripting/familiar-object-names/motor6d/): A bone of a model, found with obj:FindFirstChildOfClass("Motor6D"), then by name.
- [`Tween`](https://docs.cashel.io/engine/scripting/familiar-object-names/tween/): What TweenService:Create returns.
- [`PathfindingService`](https://docs.cashel.io/engine/scripting/familiar-object-names/pathfindingservice/): Ways round the level on its walking map, shaped like Roblox's: game:GetService("PathfindingService").
- [`Path`](https://docs.cashel.io/engine/scripting/familiar-object-names/path/): What PathfindingService:CreatePath returns.
- [`PathWaypoint`](https://docs.cashel.io/engine/scripting/familiar-object-names/pathwaypoint/): One point on a path: what Path:GetWaypoints lists.
- [`DataStoreService`](https://docs.cashel.io/engine/scripting/familiar-object-names/datastoreservice/): Values kept between play sessions, shaped like Roblox's: game:GetService("DataStoreService").
- [`DataStore`](https://docs.cashel.io/engine/scripting/familiar-object-names/datastore/): One store of the game's save area, from DataStoreService:GetDataStore.
- [`ModuleScript`](https://docs.cashel.io/engine/scripting/familiar-object-names/modulescript/): One of the game's modules: Luau code in the game's modules folder that scripts share.
- [`Terrain`](https://docs.cashel.io/engine/scripting/familiar-object-names/terrain/): The world's ground: workspace.Terrain, as Roblox's.
- [`SceneryCopy`](https://docs.cashel.io/engine/scripting/familiar-object-names/scenerycopy/): One scenery copy a terrain's rules place: what Terrain:FindScenery lists, the same on every machine.
- [`TerrainSample`](https://docs.cashel.io/engine/scripting/familiar-object-names/terrainsample/): The ground at one place: what Terrain:Sample returns, read from the ground as the call has it, the same on every machine.
- [`AssetService`](https://docs.cashel.io/engine/scripting/familiar-object-names/assetservice/): Meshes made during play, shaped like Roblox's: game:GetService("AssetService").
- [`MaterialService`](https://docs.cashel.io/engine/scripting/familiar-object-names/materialservice/): The game's own materials, as Roblox's: game:GetService("MaterialService").
- [`PhysicsService`](https://docs.cashel.io/engine/scripting/familiar-object-names/physicsservice/): Which bodies bump into which, as Roblox's: game:GetService("PhysicsService").
- [`MaterialVariant`](https://docs.cashel.io/engine/scripting/familiar-object-names/materialvariant/): One of the game's materials, which MaterialService:GetMaterialVariant returns.
- [`EditableImage`](https://docs.cashel.io/engine/scripting/familiar-object-names/editableimage/): A picture a script makes while the game plays, as Roblox's: what AssetService:CreateEditableImage returns.
- [`EditableMesh`](https://docs.cashel.io/engine/scripting/familiar-object-names/editablemesh/): A mesh being built: what AssetService:CreateEditableMesh returns.
- [`Content`](https://docs.cashel.io/engine/scripting/familiar-object-names/content/): What AssetService:CreateMeshPartAsync makes a part of.
- [`Vector2`](https://docs.cashel.io/engine/scripting/familiar-object-names/vector2/): A pair of numbers, such as a texture coordinate.
- [`Model`](https://docs.cashel.io/engine/scripting/familiar-object-names/model/): Parts merged into one mesh: Instance.new("Model"), made in a call.
- [`Camera`](https://docs.cashel.io/engine/scripting/familiar-object-names/camera/): A player's camera: workspace.CurrentCamera or player.CurrentCamera, shaped like Roblox's.
- [`PhysicalProperties`](https://docs.cashel.io/engine/scripting/familiar-object-names/physicalproperties/): What a body is made of, as Roblox's: a part's CustomPhysicalProperties.
- [`Attachment`](https://docs.cashel.io/engine/scripting/familiar-object-names/attachment/): A point and an axis on a part, where a constraint joins it, as Roblox's: Instance.new("Attachment", part), made in a call.
- [`Constraint`](https://docs.cashel.io/engine/scripting/familiar-object-names/constraint/): A joint between two parts, as Roblox's constraints, made in a call with Instance.new: a WeldConstraint holds its Part0 and Part1 fast, and a HingeConstraint (a door), BallSocketConstraint (a shoulder), PrismaticConstraint (a drawer), RopeConstraint or SpringConstraint joins the parts its…
- [`IKControl`](https://docs.cashel.io/engine/scripting/familiar-object-names/ikcontrol/): A rig control, as Roblox's: Instance.new("IKControl") with its Parent the Humanoid of a character, or the AnimationController or Animator of any object whose model has bones, bends the chain of bones from its ChainRoot down to its EndEffector to bring the end to its Target: a hand onto a ledge…
- [`BindableEvent`](https://docs.cashel.io/engine/scripting/familiar-object-names/bindableevent/): An event with arguments, as Roblox's: Instance.new("BindableEvent") with a Name, made in each script that fires or hears it, since scripts share no memory: two with the same Name, any case, are the same event.
- [`RemoteEvent`](https://docs.cashel.io/engine/scripting/familiar-object-names/remoteevent/): An event between a player's character and the game's rules, as Roblox's, made like a BindableEvent: Instance.new("RemoteEvent") with the same Name in each script.
- [`VideoFrame`](https://docs.cashel.io/engine/scripting/familiar-object-names/videoframe/): A video a script plays, as Roblox's: Instance.new("VideoFrame", part), made in a call or while the script loads, shown by the object's world screens' \<video frame="Name">; or with its Parent workspace, shown by the flat screens'; or another found by its name in a call, part:FindFirstChild("TV").
