# Cashel Studio plugin

This plugin helps an AI agent make games with Cashel Studio. Cashel Studio is a game development harness: the builder's AI agent builds and tests games in Cashel Engine, three.js or Godot, and the builder decides what stays and will earn from Marketplace sales once selling opens.

It adds two things:

- **The `cashel-studio` skill.** It explains [what a builder can change by hand in an existing game](https://docs.cashel.io/studio/your-ai/existing-game/), how to connect an AI app to Cashel Studio and how to build a game with the Studio's tools.
- **The Cashel docs tool (`cashel-docs`).** This is a read-only MCP server at `https://docs.cashel.io/mcp` that searches and reads the Cashel Engine docs and the Cashel Studio docs. It needs no account or key, and it can't reach the Studio or a game.

Cashel Studio is still in build and isn't out yet. It is being built for Mac and Windows, with Linux later. To hear when it opens, join the waitlist at https://cashel.io/waitlist/.

## Install

In Claude Code:

```sh
claude plugin marketplace add CashelApps/cashel-docs
claude plugin install cashel-studio@cashel-plugins
```

## Privacy

The docs tool only answers questions about the docs. Like any website, it sees the address each request comes from. It uses that address to limit each one to about 60 calls a minute.

Cashel's privacy notice is at https://cashel.io/legal/privacy/.

## Licence

The files in this plugin are under the MIT No Attribution licence (see `LICENSE`). Cashel Studio and its engine are proprietary software with [a licence of their own](https://cashel.io/legal/studio-licence/), which doesn't allow copying, decompiling, disassembling or reverse engineering them. The docs have [their own licence](https://docs.cashel.io/ai/licence/).
