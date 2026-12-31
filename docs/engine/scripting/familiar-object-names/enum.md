---
title: "Enum"
description: "Named choices."
part: "scripting"
slug: "scripting/familiar-object-names/enum"
order: 35
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Enum

Named choices. `Enum.UserInputState` is what a bound action's function receives; any other `Enum.Group.Item` is a name that compares equal to itself.

- `Enum.UserInputState` (any): `Begin`, `Change`, `End` and `Cancel`.
- `Enum.RaycastFilterType` (any): `Exclude` and `Include`: what a `RaycastParams`' `FilterType` does with its list.
- `Enum.EasingStyle` (any): A tween's curve: `Linear`, `Sine`, `Quad`, `Cubic`, `Quart`, `Quint`, `Exponential`, `Circular`, `Back`, `Bounce` and `Elastic`.
- `Enum.EasingDirection` (any): Which end of the curve eases: `In`, `Out` and `InOut`.
- `Enum.PlaybackState` (any): A tween's state: `Begin`, `Delayed`, `Playing`, `Paused`, `Completed` and `Cancelled`.
- `Enum.PathStatus` (any): How a path's search went: `Success`, `ClosestNoPath`, `ClosestOutOfRange`, `FailStartNotEmpty`, `FailFinishNotEmpty` and `NoPath`. A path is only ever `Success`, `ClosestNoPath`, `ClosestOutOfRange` or `NoPath`.
- `Enum.PathWaypointAction` (any): What a walker does to reach a waypoint: `Walk`, `Jump` and `Custom`. The waypoints of a path are all `Walk`.
- `Enum.AnimationPriority` (any): Which of an object's clips wins it, lowest first: `Core` (every track's start), `Idle`, `Movement`, `Action`, `Action2`, `Action3` and `Action4`. A track's `Priority` is one of these.
- `Enum.PartType` (any): A part's shape: `Ball`, `Block`, `Cylinder`, `Wedge` and `CornerWedge`. A plain part is a `Block` or a `Ball`.
- `Enum.UserInputType` (any): What an input came from: `MouseButton1` (the left button), `MouseButton2` (the right), `MouseButton3` (the middle), `MouseMovement`, `MouseWheel`, `Touch`, `Keyboard` and `Gamepad1`, with Roblox's values. Only the mouse's are ever heard: a game reads keys and pads through its own actions.
- `Enum.HighlightDepthMode` (any): Whether a `Highlight` shows through what is in front of its object: `AlwaysOnTop`, its start, or `Occluded`, hidden behind it, with Roblox's values.
- `Enum.Material` (any): What things are made of, every one of Roblox's with its value, from `Plastic` to `Rubber`. Terrain takes its 23: `Air` (a hole, for digging), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`. A 3D part takes any but `Air` and `Water` as its `Material` (version 39). A ray that meets an object's own surface says its `Material`, `Plastic` unless a script made it of another.
- `Enum.ImageCombineType` (any): How a draw on an `EditableImage` goes over what is there, with Roblox's values: `BlendSourceOver` (1), `Overwrite` (2, every draw's start but `DrawImage`'s), `Add` (3), `Multiply` (4), `AlphaBlend` (5, `DrawImage`'s start) and `Subtract` (7). `NormalMapBlend` (6) is named and refused: it isn't drawn here.
- `Enum.AntiAliasing` (any): Whether a circle's or a line's edge on an `EditableImage` is soft, with Roblox's values: `Enabled` (1), the start, or `Disabled` (0), a hard edge.
- `Enum.ResamplerMode` (any): How `EditableImage:DrawImageTransformed` reads its image, with Roblox's values: `Default` (0), the start, weighing its four nearest pixels for a smooth look and a soft edge, or `Pixelated` (1), its nearest pixel and a hard edge, for pixel art.
- `Enum.TextXAlignment` (any): Where `EditableImage:DrawText` puts its shorter lines in its box, with Roblox's values: `Left` (0), the start, `Right` (1) or `Center` (2).
- `Enum.ImageAlphaType` (any): How a draw on an `EditableImage` keeps its alpha, with Roblox's values: only `Default` (1), the start, is drawn; `LockCanvasAlpha` (2) and `LockCanvasColor` (3) are named and refused.
- `Enum.HumanoidStateType` (any): What a walking character is doing, as a `Humanoid`'s `GetState` answers, with Roblox's values: `Running` (8, on the ground, standing still too), `Jumping` (3, in the air and rising), `Freefall` (5), `Climbing` (12), `Swimming` (4), `Seated` (13), `Physics` (16, limp or with no behaviour walking it) or `Dead` (15). Roblox's other states are named so their values match, and never answered.
- `Enum.CameraType` (any): How a camera moves, with Roblox's values: `Custom`, the game's own camera, and `Scriptable`, which a script moves, are the two a script sets. `Fixed`, `Attach`, `Watch`, `Track`, `Follow` and `Orbital` are listed so their values match, and setting one stops with an error that says what to write.
- `Enum.RenderFidelity` (any): How much detail a dense model is drawn at, a part's `RenderFidelity`: `Automatic`, `Precise` and `Performance`, with Roblox's values.
- `Enum.IKControlType` (any): What an `IKControl` matches, its `Type`, with Roblox's values: `Transform`, its start, brings the end bone to its target's place and turn, `Position` to its place, `Rotation` to its turn, and `LookAt` points the end bone's front at it, the chain sharing the turn.
