---
title: "Instance"
description: "Objects come from the scene, so there is nothing to make here."
part: "scripting"
slug: "scripting/familiar-object-names/instance"
order: 37
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Instance

Objects come from the scene, so there is nothing to make here.

- `Instance.new(class: string, parent: any?)`: Makes a Part, Model, Animation, Explosion, ClickDetector, Highlight, Sound, VideoFrame, Attachment, constraint, screen effect, IKControl, Sky, Atmosphere, BindableEvent or RemoteEvent. Sky and Atmosphere are children of Lighting: a Sky's celestial properties are the world's own sky settings, and an Atmosphere is the fog and hazes the real sky while it is on Lighting. A BindableEvent or RemoteEvent is made in each script that uses it, with the same `Name`.
