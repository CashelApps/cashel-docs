---
title: "set_setting"
description: "Change one setting."
part: "game-files"
slug: "game-files/edits/set-setting"
order: 22
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_setting

Change one setting. A missing value puts it back to its default. With `on` `objects`, `behaviours` or `states` it changes the setting on every object a selection picks.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `target` | `SettingTarget` | yes | Which setting. |
| `value` | `Value` or null | no | The new value, or none for the default. |
