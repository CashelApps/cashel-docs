---
title: "Object data"
description: "This guide gives objects the game's own data, such as a shop's stock list or which key opens a door, and reads extra data stored in glTF models."
part: "making-games"
slug: "making-games/object-data"
order: 99
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Object data

This guide gives objects the game's own data, such as a shop's stock list or which key opens a door, and reads extra data stored in glTF models. Read it when a game's rules need facts about objects.

Object data: give an object the game's own data, such as a shop's stock list, which key opens a door, how many logs a tree gives or a guard's patrol path, in its `user_data` setting rather than making up settings or shared state for it. In a scene file write it as JSON itself, `"user_data": {"stock": [{"item": "hat", "price": 3}]}`; three.js's `userData` and glTF's `extras` are read as the same setting, and the game keeps it as `user_data`. With `set_setting` give it as JSON text. An object's data holds at most 4 KiB of JSON and 256 values (each list, object, key and value counts one), since a script reads it whole in one call; keep a bigger table in a module. Its keys may come back in another order than you wrote them. It is configuration, part of the game like its other settings: it never changes during play, is no part of a play's saves or shared state, and costs nothing until a script reads it. A script reads it with `obj:GetUserData()`, which gives tables, numbers, text and booleans (a JSON null is a value `obj:IsUserDataNull(v)` is true of, so a list keeps its length; check it before using an entry); its tables are read-only, so copy one to change it. `obj:GetAttribute(name)` and `GetAttributes()` also give its top-level numbers, text and booleans, with a shared-state field winning when both have the name. A call reads an object's data once however often it asks, but each read costs work (data at its most takes up to half a call's): read it in the calls that need it, not every tick for every object. A model's data has no such limit, so read a model with many extras once, when the game starts. Anything that changes during play, such as stock sold, belongs in shared state, set from the data when the game starts. A model's glTF `extras` are kept when it is imported and read with `obj:GetModelData()` on the object showing it: a list of records, one per glTF node with extras (`index` from 0, `name`, `extras`) and then one for every other glTF object with extras (`kind` `gltf` and a `path` such as `{"materials", 0}`). A model made with Blender (`bpy`) carries custom properties into its extras when its export asks for `export_extras`: objects, bones, meshes, materials, the scene, skins, actions, pictures (a baked picture lists each image it was drawn from under `images`, by name) and Image Texture nodes (on the glTF texture; a baked one's under `nodes`). Prove a read with playtest_game, and read the `api` guide for the exact calls.
