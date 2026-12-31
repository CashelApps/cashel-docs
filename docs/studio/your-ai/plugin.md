---
title: "Add the Cashel skill and plugin"
description: "The Cashel Studio skill teaches an AI agent how to read these docs, connect to the Studio and build a game with its tools. Claude Code takes it as a plugin with the docs tool."
order: 5
---

The Cashel Studio skill helps an agent answer questions about [editing a game the builder already has](https://docs.cashel.io/studio/your-ai/existing-game/). It also explains how to read these docs, connect to the Studio and build and test games with its tools.

## In Claude Code

The Cashel plugin holds the skill and the [docs tool](https://docs.cashel.io/studio/your-ai/docs-tool/). Add Cashel's plugin list once, then install the plugin:

```sh
claude plugin marketplace add CashelApps/cashel-docs
claude plugin install cashel-studio@cashel-plugins
```

The plugin only reads these docs. To build games, the agent still connects to the Studio itself, as [Connect an AI agent](https://docs.cashel.io/studio/your-ai/connect/) explains.

## In other agents

Agents that read skills take the same file. It is listed at `https://cashel.io/.well-known/agent-skills/index.json`, with the skill at `https://cashel.io/.well-known/agent-skills/cashel-studio/SKILL.md`. The same skill sits in the `CashelApps/cashel-docs` repository on GitHub, beside these docs as Markdown.

## What the plugin sends

The docs tool uses the address each request comes from only to keep each address to about 60 calls a minute. The plugin sends nothing of its own.
