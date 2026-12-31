---
title: "Boards"
description: "A board is the game's own page in the Library and on the Cashel Marketplace, with its pictures, news and leaderboards in any style."
part: "making-games"
slug: "making-games/boards"
order: 70
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Boards

A board is the game's own page in the Library and on the Cashel Marketplace, with its pictures, news and leaderboards in any style. It is written as one more screen and never shows while the game plays. Read this guide before sharing or listing a game.

Boards: a game's board is its own page on the Library and the Marketplace (pictures, news, leaderboards, in any style), drawn under the parts every page keeps (title, Play, Wishlist, ratings). It is one more screen, screens/game-page.html, written as the `screens` guide says, and it never shows in play: never open('game-page') from a flow or a screen. A board reads only listing (title, builder, tagline, about, style, genre, players, rating, reviews, released, features), pictures (the game's own picture assets, each { src, name }: \<img :src="p.src">), videos (game clips, each { src, name }), leaderboards (rows by the leaderboard's id: rank, name, score, when, you; the `leaderboards` guide makes them), screen and board (its own width and height). It may ask, from @click only, for play(), wishlist(), open_picture(n), open_game('listing'), show_leaderboard('id') (open_page('id') turns a book's pages, never a game's board): what a hover, focus or timer asks for is left undone and becomes a finding. Nothing from outside the game's own files: no web links, no data: addresses. A board is as tall as its content (up to 4000 px) at any width from 280 to 1600 px, so lay it out to flow: check it at 360, 760 and 1200 px wide. Keep its text readable on its own colours, and design each for this game's style, never a template. In Board mode the chat changes only screens/game-page.html and the game's fonts; add pictures and videos in Game mode. A board can show up to four local video assets of at most 16 MiB each, without sound. Use \<video src="trailer" autoplay loop>\</video> to play a clip, or leave off autoplay to show its first frame. Then run read_game screens `check` once and fix what it finds.
