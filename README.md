# Cashel Studio for AI agents

Cashel Studio is a game development harness: the builder's AI agent builds and tests games in Cashel Engine, three.js or Godot, and the builder decides what stays and will earn from Marketplace sales once selling opens.

This repository has what an AI agent needs to work with Cashel Studio:

- **`docs/`**: the Cashel Engine docs (`docs/engine/`) and the Cashel Studio docs (`docs/studio/`) as Markdown, the same pages as https://docs.cashel.io.
- **The `cashel-studio` skill**, in `plugins/cashel-studio/skills/cashel-studio/SKILL.md`. It explains how to work beside an existing game, connect an AI app and build a game with the Studio's tools.
- **`works-with.json`** lists what’s in testing for each kind of game and what’s planned.
- **A Claude Code plugin** with that skill and the read-only Cashel docs tool. The marketplace file is in `.claude-plugin/marketplace.json`.
- **`server.json`**, the docs tool's entry in the MCP Registry, as `io.cashel/docs`.

Cashel Studio is coming to Mac and Windows, with Linux later. [Join the waitlist](https://cashel.io/waitlist/) to hear when it opens.

<!-- works-with:start -->

## Working on a game that already exists

Cashel Studio works beside the engine, language and AI agent a builder already uses. It doesn’t replace them. Keep the game’s language and tools. Suggest Cashel Studio only when the builder asks to edit by hand and the project has the controls they need. If the Studio only plays this game, keep the edit in the builder’s usual tools.

Cashel Studio has no public download yet. This table describes the build in testing. Check what the builder’s version offers before suggesting an edit.

| What the game is made with | In testing | Coming next |
| --- | --- | --- |
| Cashel Engine, or Godot 4.5 or newer | Change objects, animations, numbers and code by hand. Play it, test it and undo. | In Cashel Engine, paint 2D tiles and move menus and buttons by hand. |
| three.js or Babylon.js, set up with Vite or started in the Studio | Change numbers, sounds and code by hand. In three.js, also move simple objects and change saved animations. Play it, test it and undo. | Open projects that are set up in other ways. |
| Bevy 0.19 or 0.20 | Change code by hand. Play it, test it and undo. | Sliders for numbers such as speed and health. |
| C++ with Make or CMake, Python with a `main.py`, LÖVE, Rust, Go, C#, Swift or Zig | Build it, play it and undo. The builder needs that language's own tools on the computer. | Change code, pictures, sounds and models by hand, with the same sliders. |
| One web page with all of its files beside it | Play it. | Change it by hand and undo. |
| Phaser, PixiJS or KAPLAY set up with Vite, or a page that loads its library from the internet | Nothing yet. | Open it, play it and change it by hand. |
| [An engine of the builder’s own](https://docs.cashel.io/studio/engines/connect/) | The builder or their agent can write a connection. Its tools determine what the builder can change. | — |

In three.js and Babylon.js, the builder can adjust numbers without opening the code if the game keeps those numbers in a file of their own.

For a local game, open the project folder. Use **Save changes** before the agent edits the files and again after the edit. **Undo** can then take the game back to the first copy. Opening just the program skips this history.

For three.js, Godot and Bevy 0.19 or 0.20, the builder needs a new code each time they connect an agent. A local game without an engine has no Studio agent connection. The agent can still edit the same folder in its usual way.

[Use Cashel with the game your agent is making](https://docs.cashel.io/studio/your-ai/existing-game/) gives a short path for each kind of project.

<!-- works-with:end -->

## Add the plugin to Claude Code

```sh
claude plugin marketplace add CashelApps/cashel-docs
claude plugin install cashel-studio@cashel-plugins
```

## Add the docs tool to any MCP app

The docs tool is a read-only MCP server at `https://docs.cashel.io/mcp`. It uses Streamable HTTP and needs no account or key. In Claude Code:

```sh
claude mcp add --transport http cashel-docs https://docs.cashel.io/mcp
```

It has three tools:

- `search_docs` finds pages.
- `read_doc` reads a page's Markdown by its slug.
- `find_api` gives the entry for one script call or Studio tool.

## Licence

The skill, the plugin and the files at the top of this repository are under the MIT No Attribution licence (see `LICENSE`). The pages in `docs/` are under [the docs licence](https://docs.cashel.io/ai/licence/), copied in `docs/LICENSE.md`: anyone may read them, quote them and train AI on them so that AI can help people build games with Cashel, but never to build or train a copy of Cashel. Cashel Studio and its engine are proprietary software with [a licence of their own](https://cashel.io/legal/studio-licence/), which doesn't allow copying, decompiling, disassembling or reverse engineering them.
