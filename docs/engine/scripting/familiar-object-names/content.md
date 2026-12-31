---
title: "Content"
description: "What AssetService:CreateMeshPartAsync makes a part of."
part: "scripting"
slug: "scripting/familiar-object-names/content"
order: 95
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Content

What `AssetService:CreateMeshPartAsync` makes a part of. `typeof` gives `"Content"`.

- `Content.fromObject(object: EditableMesh | EditableImage)`: Content showing an `EditableMesh`, or an `EditableImage`.
- `Content.fromCamera(camera: Instance)`: Content showing what a 3D object in play sees, such as `Content.fromCamera(workspace.SecurityCamera)`, for a part's `TextureContent`: a security monitor, a car's reversing screen or a window into another room. The view is drawn live from where the object is, facing the way it faces, with a camera object's own field of view, and the part gives it off as a screen does. How sharp it is and how often it is drawn come from the part's own material when that shows a `view`, else from 512 pixels and the world's `camera_view_redraw`. It is only drawn: a script can't read its pixels. When the object leaves play the part shows its own look again. A player's own camera, a flat object and a `Model` are refused. An old browser without WebGPU shows the part's own look.
- `Content.none` (Content): Content showing nothing.
- `Content.fromUri`, refuses: Stops with an error: a game loads no assets while it plays. Build the mesh with `AssetService:CreateEditableMesh()` and use `Content.fromObject(mesh)`, or put the model in the scene and `Clone` it. `fromAssetId` stops the same way.
- `Content.fromAssetId`, refuses: The same as `fromUri`.
- `.Object` ((EditableMesh | EditableImage | Instance)?): The mesh or picture it shows, or the object it is seen from, or nil for `Content.none`.
- `.SourceType` (string): `"Object"`, `"Uri"` for a part's `MeshContent`, whose `Object` is nil, or `"None"` for `Content.none`.
