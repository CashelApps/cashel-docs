---
title: "Live inputs"
description: "A game played alone can react to the person playing it: how loud they are or the note they hum, the time where they live, how their phone leans, or something moving in front of the webcam."
part: "making-games"
slug: "making-games/live-inputs"
order: 104
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Live inputs

A game played alone can react to the person playing it: how loud they are or the note they hum, the time where they live, how their phone leans, or something moving in front of the webcam. The player says yes first on Cashel's own card, and the game only ever gets a few numbers, never the sound or the picture. Read it when a game should hear, see or be tilted by its player.

Live inputs: a game played alone can react to the real world: a ghost that hears a gasp, a bridge raised by a hummed note, a village that lights its lamps when the player's own evening comes, a marble tilted through a maze, a wave at the webcam. The game gets a few numbers, never the sound, the picture or a word. For characters that understand what a player says, read the `talk box` guide instead.

Turning them on: every scene's world object sets `offline_only` (giving up online play needs the person's yes: the `online play` guide) and `live_inputs`, the inputs the game uses and no others: `microphone, clock`. A world listing `microphone` or `webcam` can't also list `connectors`, its AI characters use only models on the device, and a run that heard any input goes on no leaderboard.

Reading them: `game.live_input(name)` gives the newest number, or nil until there is one:

- `microphone.loudness` 0 to 1 (talking is about 0.4 to 0.6, a shout 0.7 and up), `microphone.pitch` the note in hertz, 0 for none, and `microphone.clarity` 0 to 1: trust the note above about 0.6. `microphone.band1` to `microphone.band8`, low to high, are half-second averages: good for a slow glow, too slow for a beat.
- `clock.hour`, `clock.minute`, `clock.weekday` (Monday is 1), `clock.day`, `clock.month`, `clock.year` and `clock.season` (1 spring to 4 winter, as in the north).
- `tilt.x` and `tilt.y`, -1 to 1, as a ball lying on the screen would roll, and `tilt.shake`, 0 to 1.
- `webcam.movement` 0 to 1, `webcam.x` and `webcam.y`, -1 to 1, where it moved, as in a mirror, and `webcam.light` 0 to 1.

The player says yes first: the first time a script reads a microphone, tilt or webcam number the player gets Cashel's own question and the game waits. The game can't draw over it, word it or answer it. So never read one as the game starts: read it where it matters, at the first singing door, once a sign or a character has said why. `game.live_input_state("microphone")` asks nothing and says `asking`, `on`, `refused` or `unavailable`; the event `live_input` comes when it changes, its note the input's name. The clock is never asked about. After a no a script can't ask again, so give a screen, such as the pause screen, a button: `<button @click="live_ask('microphone')">Use my microphone</button>`, and `live_stop('microphone')` to turn it off. Screens show each state with `{{ game.live.microphone }}`. While one is on the player sees Microphone on or Camera on at the edge of the window and can press it, or Ctrl+Shift+M on a computer outside the browser, to turn it off, so take a `refused` in the middle of play. A player with only a controller can do neither: put that `live_stop` button on the pause screen, and know that a paused game stops listening within two seconds. Some ten seconds after the last read an input closes by itself, and the next read opens it again without a question.

Always playable without: give each input a key or button that does the same, from the start. A player may say no or have no microphone. The microphone and the clock work in the Studio and in a browser; the webcam only in a browser; tilt only in a browser on a phone or tablet; a game opened from a shared link hears only the clock. Never hold back the story, a score or a prize for a yes.

Making it feel right: rooms differ, so don't compare loudness with one fixed number: keep the quietest heard lately as the room's own noise and ask for a step above it, as the script below does. Hold a sound for 0.2 seconds before it counts, so a cough does nothing. Compare notes by their ratio, an octave up being twice the hertz, and take any octave, as voices differ. Take the tilt as the level starts for level and measure from there: nobody holds a phone flat. On a computer the game's own sound reaches the microphone from the speakers: turn the music down while the game listens and suggest headphones. Show what is heard, such as a ring that grows with loudness, so the player learns what counts.

Trying it: a playtest opens no device. Without stand-ins every input is `unavailable`, which shows the game plays without them. Then give playtest_game `live_inputs`, each a `name` with a `value`, or an input's name with a `state`, and `at`, the game second it is first heard (0 unless set): [{"name": "microphone.loudness", "value": 0.1}, {"name": "microphone.loudness", "value": 0.8, "at": 2}, {"name": "microphone", "state": "refused", "at": 4}]. Each holds until the next. Try the quiet, the loud, a no and the key. A replay hears what the game heard and opens nothing.

A worked example, a door that opens to a loud voice or a key: the calls in use, not a door to copy.

```luau
-- scripts/voice_door.luau, the door's own script: a loud voice opens it, or the game's `open` input.
local Players = game:GetService("Players")
local door = script.Parent

game:GetService("RunService").Heartbeat:Connect(function(dt)
    -- A game played alone has one player. Nothing is asked until they are near.
    local player = Players:GetPlayers()[1]
    local body = player and player.Character
    if not body or door:GetAttribute("open") then return end
    if (body.Position - door.Position).Magnitude > 4 then return end

    -- How long it has been loud, kept on the door: a script keeps nothing
    -- of its own from one tick to the next.
    local held = 0
    local loud = game.live_input("microphone.loudness")
    if loud then
        -- The room's own noise: down at once to the quietest heard, up
        -- slowly. Kept as how quiet it is, 0 until anything is heard.
        local room = math.min(loud, 1 - (door:GetAttribute("quiet") or 0) + 0.02 * dt)
        door:SetAttribute("quiet", 1 - room)
        if loud > room + 0.25 then held = (door:GetAttribute("held") or 0) + dt end
    end
    door:SetAttribute("held", held)

    if held > 0.2 or game.pressed(body, "open") then
        door:SetAttribute("open", true)
        door.CanCollide = false
        door.Transparency = 0.8
    end
end)
```
