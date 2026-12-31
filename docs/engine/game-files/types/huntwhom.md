---
title: "HuntWhom"
description: "Whom a stalk or chase goes after."
part: "game-files"
slug: "game-files/types/huntwhom"
order: 250
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# HuntWhom

Whom a `stalk` or `chase` goes after.

One of: `seen` (The one it would go after of those it sees: after `sees_among` or `near_among` of `hunts`. Already after it, it goes on; switching quarry mid-hunt keeps the hunt's clock.); `herd` (Its herd's quarry, which its mate still sees: after `herd_doing` `hunting`, `stalk` or `chase`.); `hurt` (Whoever hurt it: only in `hurt`, after `knows_who`.).
