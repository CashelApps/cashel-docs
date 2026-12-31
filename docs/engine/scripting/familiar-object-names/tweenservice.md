---
title: "TweenService"
description: "Smooth changes run by the engine on game ticks: game:GetService(\"TweenService\")."
part: "scripting"
slug: "scripting/familiar-object-names/tweenservice"
order: 62
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TweenService

Smooth changes run by the engine on game ticks: `game:GetService("TweenService")`.

- `:Create(object: Part | Workspace | Camera | Lighting | BloomEffect | ColorCorrectionEffect | DepthOfFieldEffect | Sky | Atmosphere, info: TweenInfo, goals: {[string]: any})`: Tweens a part, workspace wind, camera, lighting, screen effect, or the numbers and colours of a Sky or Atmosphere on Lighting. Switches such as Sky's CelestialBodiesShown can't be tweened: set them.
