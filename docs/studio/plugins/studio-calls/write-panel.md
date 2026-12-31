---
title: "write_panel"
description: "Sets one of the plugin's own panels' state for the open game: {part = \"river\", state = {...}}."
part: "plugins"
slug: "plugins/studio-calls/write-panel"
order: 35
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# write_panel

Sets one of the plugin's own panels' state for the open game: `{part = "river", state = {...}}`. Each value is checked by its control in the panel's controls file, as the person's own setting is, and a control left out takes its default. Kept only once the run finishes and its change is made.

Needs nothing. Since version 1.
