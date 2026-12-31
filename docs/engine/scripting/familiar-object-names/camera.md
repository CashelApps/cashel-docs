---
title: "Camera"
description: "A player's camera: workspace.CurrentCamera or player.CurrentCamera, shaped like Roblox's."
part: "scripting"
slug: "scripting/familiar-object-names/camera"
order: 98
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Camera

A player's camera: `workspace.CurrentCamera` or `player.CurrentCamera`, shaped like Roblox's. A script runs for the whole game, not for one player, so each camera says whose view it is: setting every player's camera (`workspace.CurrentCamera` in a rule) takes the place of what each player had of their own, and setting one player's changes theirs alone. Each part reads from the player's own camera, else every player's, else the game's own camera: the first camera object, which its camera behaviour moves as its `follows` setting says (player 1 unless set, for a first- or third-person camera), so every player reads that one place while it drives. The engine keeps the cameras with the game, so a rollback, a replay and a saved game bring them back, and sends each player their own. Only a 3D game has one to set. Its `TweenService` tweens raise `Completed` for a script holding the same player's camera.

- `.Name` (string): `Camera`.
- `.ClassName` (string): `Camera`.
- `.Parent` (Workspace): `workspace`.
- `.CFrame` (CFrame, settable): Where the camera sees from and which way it looks, along its own -z. Players see it there while the camera is `Scriptable`; while it is `Custom` it reads where the game's own camera is as the tick starts.
- `.FieldOfView` (number, settable): How wide the camera sees, degrees from the top of the picture to its bottom, 1 to 120: lower zooms in, as a scope does. It holds whichever camera type it is.
- `.CameraType` (any, settable): `Enum.CameraType.Custom`, the game's own camera, or `Enum.CameraType.Scriptable`, which a script moves. Setting `Scriptable` holds the camera where it is until the script moves it, and the player's look stays still meanwhile, as on Roblox; setting `Custom` hands it back to the game and forgets the script's `CFrame`, so a `CFrame` tween still playing places nothing until a script places the camera again, and fires `Completed` as it ends.
- `.Focus` (CFrame, settable): The point a big world streams in around for the player, as well as round the camera's own place: the camera's own place unless a script set it. Nothing is drawn from it.
- `.ExposureCompensation` (number, settable): How much brighter or darker this camera's picture is than the world's, in stops from -3 to 3. This and the settings below it are `Lighting`'s by the same names, for this camera's player alone: each reads as `Lighting`'s until it is set here, then stays the camera's own whatever `Lighting` does, until `game.clear_camera_lighting` gives it back.
- `.FilmGrain` (number, settable): `Lighting.FilmGrain` for this camera alone.
- `.Vignette` (number, settable): `Lighting.Vignette` for this camera alone.
- `.ChromaticAberration` (number, settable): `Lighting.ChromaticAberration` for this camera alone.
- `.LensFlare` (number, settable): `Lighting.LensFlare` for this camera alone.
- `.MotionBlur` (number, settable): `Lighting.MotionBlur` for this camera alone.
- `.ToneMapping` (string, settable): `Lighting.ToneMapping` for this camera alone.
- `.WhiteBalance` (number, settable): `Lighting.WhiteBalance` for this camera alone.
- `.Lift` (Vector3, settable): `Lighting.Lift` for this camera alone.
- `.Gamma` (Vector3, settable): `Lighting.Gamma` for this camera alone.
- `.Gain` (Vector3, settable): `Lighting.Gain` for this camera alone.
- `.LutIntensity` (number, settable): `Lighting.LutIntensity` for this camera alone.
- `.AmbientOcclusion` (boolean, settable): `Lighting.AmbientOcclusion` for this camera alone.
- `.AmbientOcclusionIntensity` (number, settable): `Lighting.AmbientOcclusionIntensity` for this camera alone.
- `.AmbientOcclusionRadius` (number, settable): `Lighting.AmbientOcclusionRadius` for this camera alone.
- `.Antialias` (boolean, settable): `Lighting.Antialias` for this camera alone.
- `:FindFirstChildOfClass(class: string)`: The `BloomEffect`, `ColorCorrectionEffect` or `DepthOfFieldEffect` this camera draws with while it is on, its own or else the world's, or nil. What a script changes on it changes for this camera alone.
- `:FindFirstChildWhichIsA(class: string)`: As `FindFirstChildOfClass`.
- `:FindFirstChild(name: string)`: The same by the effect's own name: `Bloom`, `ColorCorrection` or `DepthOfField`.
- `:IsA(class: string)`: Whether it is a `Camera` or an `Instance`.
- `.CameraSubject`, refuses: Stops with an error: the game's own camera follows the object its player controls. Set `CameraType` to `Scriptable` and move the `CFrame` to point it yourself; `game.set_camera_subject` keeps another object in view, fading what stands in the way.
- `.ViewportSize`, refuses: Stops with an error: each player's screen is their own, and a script runs for the whole game, not for one player.
