---
title: "Use Cashel with the game an agent is making"
description: "Which game folders Cashel Studio can open, what a builder can change by hand and when to keep using the original editor."
order: 0
---

An agent has made a racing game in Python. The builder wants to slow the car down. The agent can change the speed in the original file. In the build under test, the builder can open the folder with `main.py` and play the result. A speed slider for that game is still planned.

## Find the game's setup

<!-- works-with:start -->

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

## Where to start

**Cashel Engine or Godot.** Open the project folder. Use the Godot version that saved the project. Stop play, change an object and play again. Use **Undo** to put it back.

**three.js or Babylon.js.** Open the project folder with its dependencies installed. Stop the game, change a line in **Scripts**, press **Save** and play again.

**Bevy 0.19 or 0.20.** Open the project folder, choose the game and check the Cargo command before allowing the build. Change the code in **Scripts** and play again to rebuild.

**A local game.** Choose **Open folder → Choose local folder**. Check the program and build step before approving either. After a change, run a Python game again. For C++, C#, Go or Rust, choose **Rebuild and play**.

**A web page.** Choose **Open folder → HTML game** and pick the folder with the page and its files. The Studio can only play it. Keep editing in the original tools.

**A web project the Studio cannot open.** Use the project’s usual development server and browser. Keep the existing setup while work on these projects continues.

**A custom engine.** Choose **New game → Custom engine**. Follow [Connect an engine step by step](https://docs.cashel.io/studio/engines/connect/) to add the program or ask an agent to write a connection. Review the connection before allowing it to run.

<!-- works-with:end -->

## Make a game easier to change

Give objects names the builder will recognise, such as "Finish line". Put the numbers, colours and words that someone might change together. Give each a label and a useful range where it makes sense. For a car, that could mean a setting called "Top speed" with a range of 10 to 80. Keep pictures and sounds in separate files so the agent can replace one without rewriting the game.

## Work in the same folder

Use **Open folder** to choose the folder the agent already works in. The builder can keep the agent open beside the Studio. There's no need to move the game to another engine.

Open only a trusted project. A build can run programs on the computer. Check the program and folder before allowing it to run. Where the Studio offers **Agent connection**, the builder can choose **Connect agent**. Keep the private code out of the chat and the game files.

[Engines in the Studio](https://docs.cashel.io/studio/engines/engines-in-the-studio/) lists the versions and tools each project needs.
