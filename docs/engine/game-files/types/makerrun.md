---
title: "MakerRun"
description: "How a maker made a model from a picture: enough to ask the same maker for the same model again, as a model written as code keeps its recipe and seed."
part: "game-files"
slug: "game-files/types/makerrun"
order: 274
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MakerRun

How a maker made a model from a picture: enough to ask the same maker for the same model again, as a model written as code keeps its recipe and seed. Whether the maker's seed fixes its output exactly is the maker's own: the model's file stays the only exact copy.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `gpu_seconds` | number | yes | How long the make took, in seconds. |
| `image` | text | yes | The version of the maker's program, as its answer named it. |
| `input_sha256` | text | yes | The SHA-256 of the picture it was given: 64 lower-case hex digits. |
| `maker` | text | yes | The maker's short name. |
| `seed` | whole number from 0 | yes | The seed it was asked to use. |
| `weights` | text | yes | The version of the maker's model, as its answer named it. |
| `asked` | map of text | no | The job's other settings, by their names, each as text. |
| `picture_maker` | text or null | no | When the Studio painted the picture first, the maker that painted it; absent for a picture the person gave. |
| `picture_maker_version` | text or null | no | That picture maker's version. |
| `picture_seed` | whole number from 0 or null | no | The seed that picture was painted with. |
| `seed_echoed` | true or false | no | Whether the maker's answer said it used that seed. A maker that doesn't say may not have used it. |
