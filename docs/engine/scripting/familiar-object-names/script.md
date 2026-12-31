---
title: "Script"
description: "The global script: the script that is running."
part: "scripting"
slug: "scripting/familiar-object-names/script"
order: 48
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Script

The global `script`: the script that is running.

- `.Parent` (Part): The object whose script this is. In a rule it names no object, so a rule connected to `script.Parent.Touched`, its `Broken` or the events of its tracks or tweens stops with an error instead of never hearing them: at its first tick if it also connects to `Heartbeat` or `Stepped`, otherwise at the first touch or event it hears. Connect to an object found through `workspace`, such as `workspace.Lava.Touched`, or define `on_touch`.
- `.Name` (string): Always `"Script"`.
