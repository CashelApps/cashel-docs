---
title: "Add the docs tool"
description: "A read-only MCP server at docs.cashel.io/mcp that lets any AI agent search and read these docs while it works, with no account."
order: 4
---

The docs tool lets an AI agent search and read these docs while it works, so it always has the current pages. One tool covers both [the Cashel Engine docs](https://docs.cashel.io/engine/) and [the Cashel Studio docs](https://docs.cashel.io/studio/). It is a small read-only MCP server at `https://docs.cashel.io/mcp`. It needs no account and no key.

## Add it

The [web version of this page](https://docs.cashel.io/studio/your-ai/docs-tool/) offers setup links for Cursor and VS Code. Check the address before confirming. For Claude Code, copy this command and run it in a terminal in the project folder.

```sh
claude mcp add --transport http cashel-docs https://docs.cashel.io/mcp
```

Other apps that take a remote MCP server over Streamable HTTP need its address, `https://docs.cashel.io/mcp`. It is a separate server from the Studio's own `cashel-studio`, and both can be added at once.

## Its tools

| Tool | Takes | Gives back |
|---|---|---|
| `search_docs` | `query`, up to 200 characters, `docs`, `engine` or `studio` to search one set (both if absent), and `limit`, 1 to 10 (5 if absent) | For each match, the page's `slug`, `title`, `url`, the product it is about and a short passage |
| `read_doc` | `slug`, such as `engine/scripting/time-and-chance`, and `offset`, where to carry on reading | The page's Markdown copy, up to 40,000 characters at a time, with `next_offset` when there is more |
| `find_api` | `name`, such as `game.time` or `list_games` | That entry's own section with its examples and the page's slug, or close names when nothing matches exactly |

## Limits

- It only reads these docs. It can't reach the Studio, a game or anything else.
- A request may be up to 16 KB.
- Each address may make about 60 calls a minute (an IPv4 address, or an IPv6 /64 block).

## Without the tool

Every page has a Markdown copy, and [llms.txt](https://docs.cashel.io/llms.txt) leads to them all. See [Using these docs with AI](https://docs.cashel.io/ai/).
