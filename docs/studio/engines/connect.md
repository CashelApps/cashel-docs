---
title: "Connect an engine step by step"
description: "How a builder adds an engine to Cashel Studio from their computer or with an AI agent, checks the connection, saves it and makes a first game, and what to try when it fails."
order: 1
---

There are two ways to connect an engine. Both end on the same review page, and both keep the connection on the builder's own computer.

| Way | When it fits |
|---|---|
| **Add from this computer** | The engine's program opens a project when it is given one file or one folder, or it has its own MCP server. |
| **Set up with my agent** | The program needs other options, or the assistant should be able to play and check games. An AI agent writes the connection and the builder approves it. |

## Open the Custom engine page

In the Studio, press **Games** on the bar on the left, then **New game**, then **Custom engine**. The same page opens from **Manage engines** in **Open folder**, and from **Engines** in the Studio's Marketplace.

## Add from this computer

1. Press **Add from this computer** and keep **Program** in the list. **Folder** takes a folder holding a single program, and **Packaged connection** takes a connection somebody already packed.
2. Give the engine's name and its installed version. A version needs three parts, so write 4.5 as `4.5.0`.
3. Say how the program opens a project: the project file, the project folder, or the program's own MCP connection.
4. Give the project file's name, such as `game.json`. The Studio knows a folder is one of this engine's projects when it holds that file.
5. Leave **Create a project file for new games** ticked to start new games in the Studio, and paste the text a new project file should begin with, if it needs any. With the box off, the connection only opens projects that already exist.
6. Press **Choose program** and pick the engine's program.

For a project file or folder, the Studio starts the program with one argument, the full path of that file or folder. The project's folder is the working folder. Anything the program writes to its error output, or an exit code other than 0, counts as an error.

For the program's own MCP connection, the Studio starts the program with no arguments and sends it messages instead. The program must answer the tools on [the adapter page](https://docs.cashel.io/studio/engines/adapter/).

Each start gets a new, empty home folder, which is deleted afterwards. An engine that keeps its licence or settings in the builder's home folder won't find them there.

## Set up with an agent

1. Press **Set up with my agent**, give the engine's name and version, and press **Connect agent**. Pick the engine's program when the Studio asks.
2. Add the Studio to the agent's app as a local MCP server, with the command and arguments under **Local MCP configuration**.
3. Press **Show private code** and enter the code in that app's secret settings for this server, under the name `CASHEL_ENGINE_SESSION`. Keep it out of the chat.
4. Press **Copy guide for my agent** and paste the guide into the agent's chat. It tells the agent what to read and what to propose.
5. Wait for the agent's proposal to appear in the Studio.

The agent can propose a connection and read the result of a check. Only the builder can choose the program, allow it to run and save the engine. A session lasts up to ten minutes, and going back ends it.

## Add a logo

When setting up a program, a folder or an agent connection, press **Add logo** below the version number. Choose a PNG, JPEG, WebP or SVG. The Studio fits the whole picture inside a square and shows it on light and dark backgrounds.

After saving, open **Manage engines** to add, change or remove the logo. Games already made with the connection keep working. Without a logo, the Studio shows the first letter of the engine's name.

## Review, check and save

The review page lists the connection's files and what it can do.

1. Read the files. A connected engine runs as a normal program, so it can reach the computer's files and the internet, and the Studio can't limit that.
2. Press **Locate runtime** if the Studio asks where the engine is installed.
3. Press **Check connection**. The Studio makes a throwaway game and starts it. A connection that only opens existing projects has its files checked, and the engine isn't started.
4. Press **Save engine**, which works once the check has passed.

The result says how much was proved:

| Result | What it means |
|---|---|
| Studio checked the files and did not start the engine. | The connection only opens existing projects. Use **Open folder** on one to try it. |
| The game started without errors. No gameplay was checked. | The engine opens a project. This is all a simple launcher can show. |
| Studio played the game once. | The adapter pressed controls and reported what changed. |
| Studio played the game and repeated the same result. | The same controls gave the same result twice, so saved tests can be trusted. |

## Make a first game

Give the game a name and an idea, press **Create**, and choose an empty folder. The Studio asks before it runs a program. To work on a game that already exists, press **Open folder** on the **Games** page and choose the folder that holds the project file.

Make one visible change to a project file, play the game, close it and open the same folder again. If the change is still there, the connection works from end to end.

## When it doesn't work

The Studio's words differ a little between the two ways of connecting, so this table goes by what went wrong.

| What went wrong | What to try |
|---|---|
| The new game has no project file | The files a new game begins with must include one with the exact name given as the project file. |
| The program didn't start | Start it once by hand. On Mac and Linux, check the file is allowed to run. |
| The engine starts by hand, but not from the Studio | It may be looking for a licence or settings in the home folder, which is empty here. Have an adapter pass their location, if the engine takes one. |
| No answer in time | Each answer has 15 seconds. Return from `run` as soon as the game has started, without waiting for it to end. |
| A feature couldn't be verified | The adapter claims a feature the check couldn't see working. Mend it, or remove it from the list. |
| The game starts, but the check reports an error | A program the Studio starts directly must keep its error output for errors. Send ordinary log lines to the normal output, or use an adapter that leaves them out. |
| The Studio asks for tool names, requests or replies to be checked | The adapter lacks a tool its features need, or an answer has the wrong shape. Compare it with [the adapter page](https://docs.cashel.io/studio/engines/adapter/). |
| "Use the approved connection for this engine" | The name contains the name of an engine that can't be connected this way. If that engine is in the Studio's list, choose it there. |
| "This connection expired" | The agent's session ran out. Go back and start a new one. |
