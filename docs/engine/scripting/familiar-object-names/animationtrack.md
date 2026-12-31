---
title: "AnimationTrack"
description: "A sprite animation's track, from obj:LoadAnimation or obj:Play, shaped like Roblox's."
part: "scripting"
slug: "scripting/familiar-object-names/animationtrack"
order: 69
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AnimationTrack

A sprite animation's track, from `obj:LoadAnimation` or `obj:Play`, shaped like Roblox's. The engine keeps what plays, so it goes on after the call that played it and survives a rollback.

- `:Play(fadeTime: number?, weight: number?, speed: number?)`: Plays one of a 3D model's clips from its start, fading in over `fadeTime` seconds (0.1 if left out). It plays with the other clips, and playing one that already plays starts it again. A sprite animation ignores the numbers.
- `.Name` (string): The animation's name.
- `.Animation` (string): The animation's name, as `Name`.
- `.IsPlaying` (boolean): Whether it plays now, as of the start of this batch of scripts and what this call has done since. False once it has ended or been stopped.
- `:Stop(fadeTime: number?)`: Stops it, fading out over `fadeTime` seconds (0.1 if left out), then it leaves. `Stopped` fires now, `Ended` once it has left. A sprite animation goes back to the object's own.
- `:AdjustSpeed(speed: number)`: How fast it plays: 1 as made, 0 paused, below 0 backwards. A 3D clip only.
- `:AdjustWeight(weight: number, fadeTime: number?)`: How strongly it shows against the other clips, 0 to 1, fading over `fadeTime` seconds (0.1 if left out). A 3D clip only.
- `.Looped` (boolean, settable): Whether it starts again at its end; the default is true. It can be set before or after playing.
- `.Length` (number): The clip's length, seconds; 0 when the game doesn't know it.
- `.Speed` (number): How fast it plays now.
- `.WeightCurrent` (number): How strongly it shows now, partway through a fade.
- `.WeightTarget` (number): The weight it fades to.
- `.TimePosition` (number, settable): How far into its clip it is, seconds.
- `.Stopped` (event): When a script stops it: it fires at once, though the track may still be fading out. Connect while the script loads, to a track loaded then.
- `.Priority` (any, settable): Which of an object's clips wins it: an `Enum.AnimationPriority`, `Core` (the default, lowest) up to `Action4`. A higher priority takes its share of the weight first, so an `Action` clip at weight 1 hides a `Movement` one; clips of one priority blend by weight. Set it in the call that plays the track, before or after `Play`, or any time while it plays. A track keeps it when it plays again, even while an earlier play fades out; one that has ended starts at `Core` again.
- `.Additive` (boolean, settable): Whether it adds to what the object's other clips pose rather than taking its share: its difference from its own first frame, scaled by its weight, is laid over the rest (a turn on the turn, a move on the move and a size times the size), so a breath, a lean, a recoil or a flinch plays over a walk without stopping it. A clip that starts where the body stands adds nothing there. Additive clips go on after every clip that takes its share, whatever their priorities, then by `Priority` and in the order they played. `false` until set. Set while the script loads, it holds for every play of the track; set in a call, it changes the track at once, and a track that has ended plays again as the script set it while loading. An additive clip may not show on every character in a big crowd, so put what must always read in the base. It calls `game.animate_additive`.
- `:GetMarkerReachedSignal(name: string)`: Fires when the track reaches the marker called `name`: a named moment in the clip's animation notes, such as a footstep. The function gets the marker's name. It fires on the tick the clip passes it, once, the same on every machine and after a rollback, and again each round of a clip that loops. Connect while the script loads, to a track loaded then; a marker a clip doesn't have never fires. It fires in rules, and in the script of the object that plays the track.
- `.KeyframeReached` (event): Fires with the name of each marker the track reaches, whichever it is, on the same ticks as `GetMarkerReachedSignal`. Connect while the script loads, to a track loaded then.
- `.DidLoop` (event): Fires each time a track that loops starts its clip again, on the tick it does. Connect while the script loads, to a track loaded then.
- `.GetTimeOfKeyframe`, refuses: Not yet: connect to `GetMarkerReachedSignal(name)` to hear a moment in the clip, or read `TimePosition` each tick.
- `.Ended` (event): When an animation that plays a set number of times finishes its last frame; one that loops never ends. Connect while the script loads, to a track loaded then. It fires in rules, and in the script of the object that plays it.
