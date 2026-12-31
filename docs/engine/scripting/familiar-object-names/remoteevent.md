---
title: "RemoteEvent"
description: "An event between a player's character and the game's rules, as Roblox's, made like a BindableEvent: Instance.new(\"RemoteEvent\") with the same Name in each script."
part: "scripting"
slug: "scripting/familiar-object-names/remoteevent"
order: 104
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# RemoteEvent

An event between a player's character and the game's rules, as Roblox's, made like a `BindableEvent`: `Instance.new("RemoteEvent")` with the same `Name` in each script. Every player's game runs every script, so there is no separate server and client: `FireServer(...)`, from the script of the object a player controls, is heard by `OnServerEvent` in the rules with that player first, and `FireClient(player, ...)` or `FireAllClients(...)` by `OnClientEvent` in the script of each player's object. The arguments are those a `BindableEvent` takes, up to 1,024 bytes in all. `UnreliableRemoteEvent` is the same.

- `.Name` (string, settable): The event's name, `RemoteEvent` until set. Set before `OnServerEvent` or `OnClientEvent` is read: it can't change after.
- `.ClassName` (string): `RemoteEvent`.
- `.Parent` (any, settable): Where the script keeps it; it changes nothing.
- `.OnServerEvent` (event): Hears `FireServer` in a rule, with the player who fired it first and then its arguments.
- `.OnClientEvent` (event): Hears `FireClient` and `FireAllClients` in the script of the object a player controls, with the arguments.
- `:FireServer(...any)`: Sends the arguments to `OnServerEvent`, from the script of the object a player controls.
- `:FireClient(player: Player, ...any)`: Sends the arguments to `OnClientEvent` in the script of the object the player controls; nothing when they control none.
- `:FireAllClients(...any)`: Sends the arguments to `OnClientEvent` in the script of each player's object, one of the tick's 64 events for each: refused, sending none, when more players than that have one.
- `:IsA(class: string)`: True for `"RemoteEvent"`, `"BaseRemoteEvent"` and `"Instance"`.
