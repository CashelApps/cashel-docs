---
title: "ModelRun"
description: "How a model written as code was made."
part: "game-files"
slug: "game-files/types/modelrun"
order: 291
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModelRun

How a model written as code was made. The recipe is the model's source: the same recipe, values, seed and versions make the same file, byte for byte.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `engine` | text | yes | What ran it, with its version. |
| `file` | text | yes | The exported file's hash: `sha256:` and 64 lower-case hex digits. |
| `recipe` | text | yes | The recipe's hash: `sha256:` and 64 lower-case hex digits. |
| `seed` | whole number from 0 | yes | The seed all its randomness came from. |
| `tool` | text | yes | The tool that ran it, such as "three.js". |
| `versions` | map of text | yes | The tool's parts and their versions. |
| `export` | text or null | no | The file it keeps of several its script exported, by the name Blender gives the file it writes, such as `wheel.glb`: one part of a kit, or one level of a model's detail, so running it again keeps the same file. Absent when the run kept the file it chooses itself, the last one written or a model's most detailed level. Only in format 170 or newer. |
| `helpers` | list of `HelperUse` | no | The Python helper sources supplied to this run, by name and hash. |
| `params` | map of `ParamValue` | no | The control values it was made with, made and live alike. |
| `uses` | list of `ModelUse` | no | The models its code brought in, in the order it first loaded them, or for a picture drawn as code every one of the game's pictures it was handed, in the order they were named. Each is the id the code opens it by and its file's hash, so running it again uses the same files and the Studio can show what it is made of. Only in format 15 or newer. |
