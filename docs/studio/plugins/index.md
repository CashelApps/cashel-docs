---
title: "Plugins"
description: "How builders extend Cashel Studio with plugins: the manifest, what a plugin can do and the calls it makes."
---

A plugin adds to Cashel Studio, for example a new tool for the AI agent or a new panel. Every plugin has a manifest that says what it is and what it may touch.

To install one, press **Customize** on the bar on the left of the Studio, then **Plugins**, then **Add**. A plugin starts off in every game. Open the game, press **Plugins** in its title bar and switch the plugin on there. [Customize](https://docs.cashel.io/studio/around/customize/) has the rest. When the [Cashel Marketplace](https://docs.cashel.io/studio/publishing/marketplace/) opens, it will also carry plugins, asset packs and templates that builders share.

The machine file [plugin-manifest.schema.json](https://docs.cashel.io/machine/plugin-manifest.schema.json) is the manifest's JSON Schema, and [studio.d.luau](https://docs.cashel.io/machine/studio.d.luau) declares the Studio calls a plugin's scripts make as Luau types.
