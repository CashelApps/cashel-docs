---
title: "Engines in the Studio"
description: "What Cashel Studio can do with three.js, Babylon.js, Godot and Bevy projects, what each one needs on the computer, and how to play a game from any other engine."
order: 0
---

The **Games** page, on the bar on the left of the Studio, has both ways to start. **New game** offers Cashel Engine, three.js and Godot. **Open folder** also opens Babylon.js and Bevy projects, exported HTML games, and any other game folder or program on the computer.

In version 1, Cashel Engine is a separate download, offered inside the Studio. The other engines run from the builder's own computer, with the versions installed there. **Engines** in **Settings** shows what the Studio has found, and finds a missing program with **Locate Godot**, **Locate Cargo** or **Choose browser**.

| Engine | What it needs | New games | What a test needs |
| --- | --- | --- | --- |
| Cashel Engine | Cashel's own download | Yes | Nothing more |
| three.js | A Chromium browser | Yes | Nothing more |
| Babylon.js | A Chromium browser, and `babylonjs` installed in the project | No, open an existing project | Nothing more |
| Godot | Godot 4.5 or a later Godot 4 release | Yes | The builder's yes to a temporary test bridge |
| Bevy (Rust) | Rust's build tools, with Cargo | No, open an existing project | Bevy 0.19 or 0.20 |

For a game folder with version history, **Save changes**, **Undo** and **Redo** keep versions on the computer and leave the project's Git history alone. [Working beside an agent](https://docs.cashel.io/studio/your-ai/existing-game/) explains which folders allow edits and which only play.

## Before a game runs

A game made with another engine runs as an ordinary program, with the same access to files and the internet as the person who started it. The Studio asks before the first run and names the program and the folder, and asks again when the program changes. Only open a game from someone the builder trusts.

A three.js or Babylon.js game plays in a separate browser with a new, empty profile and no internet access.

## three.js

A new three.js game includes three.js, so there is nothing to install apart from the browser. An existing project needs a `package.json` that lists `three`, the package installed in the project, and a starting file called `main.js` in its `src` folder. A Vite project works too, with an npm lockfile and one `main` file in `src`.

The assistant can play the game, press its controls, read named objects and take pictures. A builder can drag an object in the running scene, and the Studio proposes the matching change to the source for review.

To bring a three.js game into Cashel Engine instead, see [Moving a three.js game](https://docs.cashel.io/engine/making-games/moving-a-three-js-game/).

## Babylon.js

The project needs the `babylonjs` package installed. The same browser plays it, and the assistant can read named meshes, press controls and take pictures. If a project lists both three.js and Babylon.js, the builder chooses one in **Open folder**.

## Godot

The Studio can start a new Godot game in an empty folder, or open one that Godot's editor made. For an editor project, the Godot release must match the one the project was saved with, such as 4.6.

Before a test, the Studio asks to add a temporary test bridge. With it the assistant can play the game, read its nodes and take pictures. A builder who says no can still play the game in the Studio, from Godot 3.1 onwards, without tests or pictures for the assistant.

The Studio has no tool that builds a Godot game for release. Use Godot's own export for that. A C# project needs the .NET version of Godot.

## A game made with Bevy

Choose **Open folder** and pick the project's folder. The Studio finds Cargo by itself, or with **Locate Cargo**. If the project holds several programs or examples, the builder chooses which one to play.

**Play** builds the game with the project's own versions, then opens it in a window of its own. The builder can choose **Game tab** instead to play it inside the Studio. A game that won't fit there stays in its own window, and the Studio says why.

A build can download packages and run their build scripts. The Studio asks before the first run, and again when the build tools or their settings change. It also shows the command before each run.

With Bevy 0.19 or 0.20 the assistant can play the game, press its controls and read named objects, and nothing is added to the game's code. The first test builds the game, so it can take a few minutes. Tests draw nothing, so the assistant can't take pictures or judge how the game looks. Projects on other versions still open and play.

The Studio has no tool that builds these games for release. Use Cargo for that.

## An exported HTML game

Choose **Open folder → HTML game** and pick the exported folder. It must have one `.html` file at its top level and hold everything the game uses. The folder can have up to 2,048 files and folders and 64 MiB in total, with no file over 16 MiB.

Files from the internet, extra pages, web workers and saved browser data don't work in this player.

## Any other engine

**Open folder → Choose local folder** plays a game from any engine, and **Open executable** plays one that is already built. The Studio looks for programs it can start and offers the usual commands without running them. The builder can also choose the program, its arguments and a build step. The game opens in its own window, or in the **Game tab** if the builder chooses that. Nothing is added to the project.

**Rebuild and play** builds the game first. If a build fails, the last game that worked can still be played and is marked as older.

The Studio asks before every build and every play of a game opened this way. Its assistant doesn't work on these games. A notes box beside the game copies what happened, with the program's output, for the builder's own editor or AI agent. To use the assistant, [connect the engine](https://docs.cashel.io/studio/engines/connect/).

## Move a game to another engine

With a project open, press **Changes** in its title bar, then **Move to another engine**. It makes a second project in a new folder. The original is only read.

1. **Show the plan** lists every part of the game, and says whether it comes across, needs rebuilding or can't come.
2. **Play the original** runs its saved tests and keeps the results.
3. **Make the new game** writes the new folder, with the parts to rebuild as a checklist.
4. **Compare with the original** plays the same presses in both games and shows what passed, changed or failed, beside both pictures.

A move rarely finishes by itself. Scripts and shaders usually have to be rewritten, and the plan says which ones. For some engines, **See it in** shows the opening scene in the other engine first, beside the original.

[Games from other engines](https://docs.cashel.io/engine/making-games/games-from-other-engines/) covers what comes across when the new engine is Cashel Engine.

## Compare engines on one scene

Press **+** after the last tab beside the game, then **Compare**. It plays the same small scene in several engines on the builder's computer. It checks that the versions match, then measures frame times, start times, memory and download size. Everything but the download size needs a computer with a graphics chip. The report never picks a winner. It says what each version did better, and what that result depends on.

## Publishing

Where a finished game can go depends on its engine. See [Publish a game from another engine](https://docs.cashel.io/studio/engines/publish-games/).
