---
title: "read_settings"
description: "Reads the plugin's own settings, which the person sets under its name in Customize: studio.read_settings({}) gives {game = {...}, me = {...}}, each setting of its settings part for the game and for me by its key, at its start where the person set none."
part: "plugins"
slug: "plugins/studio-calls/read-settings"
order: 54
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_settings

Reads the plugin's own settings, which the person sets under its name in Customize: `studio.read_settings({})` gives `{game = {...}, me = {...}}`, each setting of its `settings` part `for` the `game` and `for` `me` by its key, at its start where the person set none. A part the plugin hasn't is empty. Only the person changes them.

Needs nothing. Since version 6.
