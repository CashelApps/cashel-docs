---
title: "TweenInfo"
description: "How a tween plays."
part: "scripting"
slug: "scripting/familiar-object-names/tweeninfo"
order: 61
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TweenInfo

How a tween plays. Times are seconds of game time, counted in ticks, so every player sees the same tween.

- `TweenInfo.new(time: number?, easingStyle: any?, easingDirection: any?, repeatCount: number?, reverses: boolean?, delayTime: number?)`: Defaults: 1 second, `Quad`, `Out`, no repeats, no reversing, no delay. The style is an `Enum.EasingStyle`, its name, a CSS easing (`ease-in-out`, `cubic-bezier(0.25, 0.1, 0.25, 1)`, `steps(4)`) or a Penner name (`easeOutBack`); every spelling is the same curve. A near miss is refused with the name it was probably meant to be. A `repeatCount` below 0 repeats for ever.
- `.Time` (number): Seconds one play takes.
- `.EasingStyle` (any): The curve's style.
- `.EasingDirection` (any): The curve's direction.
- `.RepeatCount` (number): Plays after the first.
- `.Reverses` (boolean): Whether each play goes back to the start.
- `.DelayTime` (number): Seconds before it starts.
