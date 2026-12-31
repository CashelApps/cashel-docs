---
title: "Limits of the Studio's tools"
description: "The longest playtests and films, the largest pictures, and the other limits on what one tool call can do."
order: 17
kind: "reference"
---

The Studio's tools have limits so that every call ends in good time. When a call would go past one, it stops early and says what it needs.

| What | Limit |
|---|---|
| A playtest's game time | Up to 3,600 seconds |
| A playtest's time on the computer | 1 to 300 seconds (30 unless set) |
| Runs in one batch of playtests | 1 to 64 |
| Moments read in one replay | 8 |
| A screenshot | Full HD (1920 by 1080) unless set, up to 4K (3840 by 2160) |
| Waiting for a background job | Up to 120 seconds a call |
| A film | Up to 60 seconds long with at most 32 shots, and up to 10 minutes to make |
| Edits in one change | 20,000 (larger inputs go in as several changes) |
| Strokes in one land-sculpting call | 16 |
| A plugin's files | Up to 1,000 files. Text is at most 512 KB a file, a picture 4 MB and a short video 16 MB |

A run that needs longer than its time comes back incomplete, says what it needs and proves nothing.

## What isn't there yet

- AI apps on the web or on a phone can't reach the Studio on a builder's computer yet. See [Connect an AI agent](https://docs.cashel.io/studio/your-ai/connect/).
- Share links and the Cashel Marketplace aren't open yet, and Cashel runs no servers for online games yet. Games play alone, on a split screen or on a home network. See [Publishing](https://docs.cashel.io/studio/publishing/).
- A model running on the builder's own computer is good at small edits and tuning, but can't reliably build a whole game from one message. For a whole game, choose a stronger model or connect an agent.
