---
title: "Share an engine"
description: "Planned: how a builder sends an engine connection to Cashel for review, what the form asks for, and how other builders find, install and update it."
order: 3
---

**Planned.** Sending an engine for review needs a Cashel builder account that is verified and has an @name, and accounts aren't open yet. Until then a connection works privately, and this page shows what to prepare.

A reviewed engine appears under **Engines** in the Studio's Marketplace and on the [Marketplace website](https://marketplace.cashel.io/engines/). Other builders can install it from the Studio.

## Before sending it

- Connect the engine, pass the check and save it. An engine that only opens existing projects can't be shared, since a reviewer has to be able to create a game with it.
- Have the right to share every file in the package. If the engine's own program can't be passed on, leave it out, and other builders point the Studio at their own installed copy.
- Remove passwords, keys, private games and paths from the builder's own computer. The Studio looks for keys, passwords and paths, but it can miss some and can't recognise a private game.
- Keep the whole package within 16 MB.

## Send it for review

Find the engine in the list where it was saved, press **Submit to Cashel for review** and fill in the form:

| Field | What to give |
|---|---|
| Logo | Optional. Check the picture on both backgrounds. Include only artwork the publisher has the right to share. |
| Distribution licence | The licence other builders get the connection under. It is required. |
| Marketplace description | Optional. What the engine is good for, in up to 240 characters. |
| Keywords | Optional. Up to 8 words or short phrases to find it by, each up to 32 characters, with commas between them. Keywords need a description. |
| Include my runtime for distribution | Tick it only when the engine's licence allows its program to be passed on. |

**Preview submission** shows exactly what will be sent. After reading it, the builder ticks the box confirming their rights to the files and presses **Submit to Cashel for review**. This is the builder's own action, and no AI agent has a tool for it.

## What review checks

A reviewer checks that the publisher may share the logo and that it cannot be mistaken for another engine's mark or a Cashel review badge. The reviewer reads the files, then tries the engine on every kind of computer it lists. They create a game in an empty folder, play it, change it, and open it again. Approval and release are separate steps, so an approved engine can wait a while before it appears.

| Status | What it means |
|---|---|
| Awaiting review | Cashel has it. |
| Changes requested | The reviewer's note says what to change. Send it again with **Preview resubmission**. |
| Approved, awaiting release | It passed, and isn't listed yet. |
| Released | Other builders can install it. |
| Rejected | This version won't be listed. The note says why. A changed package can be sent with **Preview resubmission**. |
| Withdrawn | New downloads have stopped. Copies already installed keep working. |
| Revoked | Cashel stopped it. Installed copies are blocked once the Studio hears of it. |

**Refresh status** fetches the latest answer.

## Update it

An update needs a new version number, such as `1.1.0`, and its own review, even if only the public logo changes. A builder who installed an earlier version can choose **Use this version for an existing game**, so no game changes version by itself.

## How other builders use it

In the Studio, open **Marketplace**, then **Engines**, or press **Browse reviewed engines** when starting a new game. **Install** adds the engine. When its program isn't included, the Studio asks where it is installed.

Review doesn't limit what an engine can do. An installed engine runs as a normal program and can reach the computer's files and the internet, so a builder should install only from publishers they trust.
