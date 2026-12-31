---
title: "set_file_pending"
description: "Mark a scene, script or module file as waiting for its content or for what it uses to be declared, or mark it complete."
part: "game-files"
slug: "game-files/edits/set-file-pending"
order: 116
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_file_pending

Mark a scene, script or module file as waiting for its content or for what it uses to be declared, or mark it complete.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `path` | text | yes | A scene, script or module path. |
| `content` | text or null | no | The file's text, kept aside until the file is complete and counted in the game's size limit; empty for a file not yet written, left out to mark the file complete. Completing a held-back scene drops what it held back: to bring its objects in, declare what it uses and write the file again. |
