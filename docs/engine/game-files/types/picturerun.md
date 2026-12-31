---
title: "PictureRun"
description: "How a picture the Studio's picture maker painted was made: what was asked for, in which style and for what, which maker painted it with which seed, and the painting it gave back."
part: "game-files"
slug: "game-files/types/picturerun"
order: 322
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PictureRun

How a picture the Studio's picture maker painted was made: what was asked for, in which style and for what, which maker painted it with which seed, and the painting it gave back. A material's pictures made from the painting carry the same run, so each says where it came from; the provenance's model and licence say under which terms. The picture itself holds a machine-readable mark that it was made by AI (EU AI Act Article 50), and a picture with a run never goes into training data.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asked` | text | yes | What was asked for, in plain words, such as "weathered red brick wall". |
| `maker` | text | yes | The maker. |
| `painting` | text | yes | The painting's hash as the maker gave it back: `sha256:` and 64 lower-case hex digits. |
| `seed` | whole number from 0 | yes | The seed it was painted with. |
| `style` | text | yes | The art style it was painted in, such as `realistic` or `pixel_art`. |
| `use` | `PictureUse` | yes | What the picture is for. |
| `version` | text | yes | The maker's version. |
| `strips` | list of `StripPainting` | no | For a trim sheet whose strips were each painted from their own words (from game format 104): every strip painted, top to bottom, each by this maker in this style with this seed. The first is the run's own `asked` and `painting`. Empty for one painting. |
| `watermark` | text or null | no | The maker's own invisible watermark, when it adds one, by the name the maker gives it. |
