---
title: "VideoFrame"
description: "A video a script plays, as Roblox's: Instance.new(\"VideoFrame\", part), made in a call or while the script loads, shown by the object's world screens' <video frame=\"Name\">; or with its Parent workspace, shown by the flat screens'; or another found by its name in a call, part:FindFirstChild(\"TV\")."
part: "scripting"
slug: "scripting/familiar-object-names/videoframe"
order: 105
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# VideoFrame

A video a script plays, as Roblox's: `Instance.new("VideoFrame", part)`, made in a call or while the script loads, shown by the object's world screens' `<video frame="Name">`; or with its `Parent` `workspace`, shown by the flat screens'; or another found by its name in a call, `part:FindFirstChild("TV")`. Its video's sound plays from its object, or everywhere for the world's, in step with the picture. It works over `game.video_frame`, `game.set_video_frame` and `game.video_frames`: it plays on after the call that started it, the same for every player, and is saved and rolled back with the game. A `Sound` and a `VideoFrame` share names on an object: making either replaces the other, and video changes count against the tick's 2,048 sound changes and the game's 4,096 kept sounds.

- `.Video` (string, settable): The id of one of the game's videos, such as `"intro"`, or `""` for none: `""` until set. Setting it moves it to the new video's start, playing on if it played.
- `.Playing` (boolean, settable): Whether it plays: true plays on from where it is, as `Play`; false holds it there, as `Pause`.
- `.Looped` (boolean, settable): Whether it starts again at its end: false until set.
- `.Volume` (number, settable): How loud its sound is, from 0 to 10: 1 until set, as Roblox's.
- `.TimePosition` (number, settable): How far into its video it is, seconds, up to 3,600. Setting it moves it there.
- `.TimeLength` (number): How long its video lasts, seconds; 0 with no video.
- `.Resolution` (Vector2): Its video's size in pixels; 0 by 0 with no video.
- `.IsLoaded` (boolean): True: the game's videos are there before it runs.
- `.Parent` (any, settable): The object whose world screens show it and whose place its sound plays from: an object in play, `script.Parent` or a scene object such as `workspace.TV`; or `workspace` for one the flat screens show and everyone hears. One made while the script loads keeps its `Parent` once the game runs.
- `.Name` (string, settable): Its name on its object, 1 to 32 letters, digits, spaces or marks, which a screen's `<video frame="Name">` names: `VideoFrame` until set.
- `.ClassName` (string): `VideoFrame`.
- `.Played` (event): When a script plays it: heard on its object, or in a rule for the world's, on the same tick. Connect while the script loads, once its `Parent` is set.
- `.Paused` (event): When a script pauses it, heard as `Played` is.
- `.Ended` (event): When it reaches its end and stops, back at its start, with its `Video`, heard as `Played` is.
- `.DidLoop` (event): Each time it starts again at its end, with its `Video`, heard as `Played` is.
- `:Play()`: Plays it on from where it is; from its start once it has ended.
- `:Pause()`: Holds it where it is.
- `:Destroy()`: Stops it and takes it off its object; its `Parent` then reads nil. One made while the script loads stays gone for the whole game.
- `:IsA(class: string)`: True for `"VideoFrame"`, `"GuiObject"` and `"Instance"`.
