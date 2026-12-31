---
title: "Online play"
description: "This guide makes a game online: hosting and joining from the game's own screens, the starting settings for each kind of game, players, smoothing and testing over a poor connection."
part: "making-games"
slug: "making-games/online-play"
order: 48
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Online play

This guide makes a game online: hosting and joining from the game's own screens, the starting settings for each kind of game, players, smoothing and testing over a poor connection. Read it before making any multiplayer game that plays over a network.

# Online play

People play together over one home network for now; play between homes comes later. A game is online when its world object sets `online_preset`; every other `online_*` setting changes that preset's own value only where it is set, and none changes the game itself, its saves or its replays. Set them with set_setting on the world object, as `{"edit": "set_setting", "target": {"on": "object", "object": "world", "key": "online_preset"}, "value": {"text": "action"}}` (a number is `{"number": 10}`).

## Hosting and joining on a home network

Players start an online game from the game's own screens: `host_game()` hosts it on this computer for people on the same network, `join_game('address', 'password')` joins the game hosted at that address, and `leave_game()` leaves it (a host ends it for everyone) and goes back to playing alone. The engine draws no Host or Join buttons of its own, so every online game needs a screen that calls them, in the game's own look. This one works as written; open it from the first screen, such as a `Play together` button that calls open('online'):

```html
<div style="padding: 5vh 5vw" c-open-when="game.online_status == 'failed'">
<div v-if="game.online_status == 'off' || game.online_status == 'failed'">
  <button @click="host_game()">Host</button>
  <form @submit="join_game(local.text.address, 'password')">
    <input c-text="address" c-keep maxlength="64" placeholder="192.168.1.10:4777">
    <input type="password" c-text="password" maxlength="128" placeholder="Password, if the host set one">
    <button>Join</button>
  </form>
  <p v-if="game.online_status == 'failed'">{{ game.online_error }}</p>
</div>
<div v-if="game.online_status == 'hosting'">
  <p>Tell the other player to type: {{ game.online_address }}</p>
  <p>For people on your own network. Not for the internet yet.</p>
  <p v-if="game.online_notice">{{ game.online_notice }}</p>
  <button @click="close()">Play</button>
  <button @click="leave_game()">Stop hosting</button>
</div>
<p v-if="game.online_status == 'joining'">Joining...</p>
<div v-if="game.online_status == 'joined'">
  <p v-if="game.online_notice">{{ game.online_notice }}</p>
  <button @click="close()">Play</button>
  <button @click="leave_game()">Leave</button>
</div>
</div>
```

Screens read game.online_status (off, hosting, joining, joined or failed), game.online_address (while hosting, the address the other player types, this computer's address and port), game.online_error (while failed, why, in plain words) and game.online_notice (while hosting or joined, a notice for that player, in plain words, empty when there is none: hosting with no password it says `anyone on this network can join: there is no password`, and a player who gave a password the host never asked for reads `this host didn't ask for the password, so it may not be the game you meant`). The connection is not encrypted, so put `For people on your own network. Not for the internet yet.` on any screen that calls host_game().

The person hosting can set one optional password for every game they host in the Studio's Settings › Account › Hosting; it belongs to them, never to the game, so a game never asks for it itself and host_game() takes none. When one is set, joiners need it: they type it in an `<input type="password">`, and join_game's second argument is that box's c-text name in quotes, 'password' above. Only join_game takes what is typed there: the box draws dots, local.text.password always reads as empty text, and the box empties once the join starts or fails and when its screen closes. Leave c-keep off it and give no other box its name. A join with none uses the one the joiner's Studio last joined that address with. A wrong or missing one fails with `the host asks for a password`, `that isn't the host's password` or, after five wrong in a minute, `too many wrong passwords: try again in a minute`, in game.online_error. After many wrong passwords the host checks new computers more slowly for a while: a join turned away for that fails with `the host has had many wrong passwords and checks new ones slowly: join again in a few seconds`, and the host's game.online_notice says so while it lasts. The password never crosses the network. An address typed without a port takes the game's port: online_port (4777 unless set) is the port a hosting player's computer listens on; change it only when another program on that computer already uses 4777. The first time a player hosts, Windows asks whether to allow the game on private networks: they say yes. Online play needs the Studio's desktop app for now: in a browser host and join fail with `online play needs the desktop app`.

A failed host or join, or a host leaving, takes the game back to its first screen; the screen's c-open-when opens it again to say why, and its padding keeps it inside a TV's safe area. Its Play button, close(), goes back to the screen that opened it, whose own Play starts the game.

While someone hosts from the Studio, a change you make reaches every player at once. A joining computer can't edit the game, and the host's change of the ground or of the tick rate is refused: each is answered with its reason and the game everyone plays stays as it was. The Studio keeps such a change, so every later one is refused too until you undo it; the game played alone takes it when the online game ends.

In a game with `local_players` above 1, friends on one computer join together, each with a seat and a part of the window of their own: the `split screen` guide says how.

## The presets

- `off`, the default: the game is not online, whatever the other `online_*` settings say.
- `action`: the server decides; each player's own play is instant; others are drawn a little behind. Shooters, action, sports, racing.
- `duel`: 2 to 8 players, every copy runs the whole game and rolls back when a late input arrives. Fighting games, small exact matches.
- `world`: as an MMO, hundreds of players; the server decides, each computer runs only its own character and is sent what is near it; the server keeps the world between sessions.

Each preset's own values: online_players action 64, duel 8, world 300; online_runs everything, everything, own; online_interpolation_ms 50, 0, 100; online_rewind_cap_ms 233, 0, 300; online_snapshot_rate 0, 0, 30 (0 is every tick); online_interest_cell 16, 16, 32; online_interest_radius_cells 2, 2, 2; online_waits_for_inputs false, true, false; online_resyncs_from_server true, false, true; online_far_tier false, false, true; online_kept_world false, false, true; online_budget_kbit 256, 256, 128; online_adapts_to_line false, false, false; online_sub_tick false, false, false. More players than a preset's value is refused.

On `duel` nobody can see a rival's presses before making their own. The game waits for a player's presses for at most 160 ms, then goes on with what they last held, and a player whose presses have stopped for five seconds is let go.

On `action` and `duel`, what a player presses, with the arguments a screen sends (`game.pressed_with`), reaches every player's computer, so a choice that must stay hidden, such as a card picked face down, can be read there.

## Players and timing

- Online preset (`online_preset`, "off" unless set): how the game plays online: action (shooters and action games, the server decides, each player's own play is instant), duel (2 to 8, every copy runs the whole game with rollback), world (hundreds in a kept world); off for a game that is not online. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online players (`online_players`, the preset's own unless set): the most players a session takes: more costs the server's tick and each player's download; never above the preset's most: 64 for action, 8 for duel, 300 for world. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online smoothing (`online_interpolation_ms`, the preset's own unless set): how far behind other players are drawn: lower feels more current and shows more jumps on a poor line; try 50, 60, 100. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online hit rewind (`online_rewind_cap_ms`, the preset's own unless set): how much of a shooter's delay is allowed for when a shot is judged: higher is fairer to a far player and lets a shot land on someone already behind cover, 0 allows for none; try 0, 150, 233, 300. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online snapshot rate (`online_snapshot_rate`, the preset's own unless set): snapshots a second to each player: fewer, bigger ones cost the server less and draw others further behind; try 0 (every tick), 20, 30. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.

## What each computer hears

- Online interest cell (`online_interest_cell`, the preset's own unless set): how far what a player is sent reaches, in steps of this many metres: bigger sends further and costs bytes; try 16, 32, 64. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online interest radius (`online_interest_radius_cells`, the preset's own unless set): how many of those steps round a player are sent: more sends further and costs bytes; try 2, 3, 4. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online waits for inputs (`online_waits_for_inputs`, the preset's own unless set): the server waits a moment for every player's inputs before each step, as duel does: exact on every copy, and a late player can slow the others a little. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online resyncs (`online_resyncs_from_server`, the preset's own unless set): a copy that goes out of step is sent the game again rather than ending the match. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online far tier (`online_far_tier`, the preset's own unless set): far things are sent less often: fewer bytes in a big world, far motion less smooth. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online kept world (`online_kept_world`, the preset's own unless set): the server keeps the world between sessions and gives each player their place back. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online: what each computer runs (`online_runs`, the preset's own unless set): everything runs the whole match on every player's computer (exact pushes and pile-ups, the most processor); own runs only the player's own character (a fraction of the processor and download; what they push shows a round trip late); own_and_launched also runs ahead what the player throws or fires and what they hold, so a grenade leaves and a held gun fires on the press (costs each player's computer those objects' physics): compare frame_p99_ms and down_bytes_per_second in the online run. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online data allowance (`online_budget_kbit`, the preset's own unless set): kilobits a second the server may send each player: more keeps a crowded fight accurate, and costs the host that much bandwidth for every player; try 128, 256, 512; compare down_bytes_per_second and correction_p99 in the online run. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online: send less on a poor line (`online_adapts_to_line`, the preset's own unless set): a player on a poor line is sent less until their line copes, then more again; off sends the full allowance whatever the line. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online sub-tick (`online_sub_tick`, the preset's own unless set): other players are drawn at each picture's own time and a shot is judged at the part of a tick it was fired in; for smoother movement on a fast screen, not for better hits, which are as fair either way; each player uploads about a sixth more at 64 ticks and a third more at 128; needs online_runs = own or own_and_launched; try on and off. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.

## When a connection is full

- Online ranking (`online_ranking`, off unless set): when a player's connection is full, what matters most to that player arrives first and clutter last: better hits in a crowd for the same bytes; set online_priority on the objects that matter. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.
- Online error weight (`online_rank_error`, 1 unless set): how much sooner fast-changing objects are sent: higher fixes fast movers sooner and lets slow things wait longer; try 0, 1, 2, 4. Choose it with playtests and run_game_sync_test's `online` run; a change shows once the game is played again.

`online_priority`: On any object, and every object it holds that sets none: how soon a change to it reaches each player when that player's connection is full. vital is sent first (the ball, the flag, a thrown grenade); high before normal (characters, vehicles, things in flight); normal is the default for everything a player does not control; low is sent last (clutter that only looks). Unset, an object a player controls is high and everything else normal. It changes only the order things are sent in online, never the game. Used when the world's online_ranking is on. Set vehicles and anything thrown or fired to high, or they rank as scenery.

## Which to start with

- A competitive shooter or battle royale, where players aim at each other and share few loose objects: set `online_runs` to own, on `online_preset` action for up to 64 players or world for more, and raise `online_interest_radius_cells` until `online_interest_cell` times it covers the map's longest sight line. Running only their own character takes far less of each player's computer, and shots agree with the server either way. Other players move more smoothly on a fast screen with `online_sub_tick = true` (with `online_runs` own or own_and_launched), which is off unless you set it: hits are as fair either way, and each player uploads about a sixth more at 64 ticks and a third more at 128.
- A co-op game where players push, carry, stack or ride things together, such as a platformer or a physics puzzle: `online_preset` action with `online_runs` left unset (everything), so a crate two players push is exact and instant on both screens.
- A fighting game, or any game for 2 to 8 players where one frame matters: `online_preset` duel.
- A big shared world that is kept between sessions: `online_preset` world.

When you set these, tell the person in one line which you chose and what it trades, and change it when they ask.

## Testing it

1. Set `online_preset` and `online_players` on the world.
2. Playtest with presses for at least two players (playtest_game `inputs` with `player`), so the run has something for each seat.
3. Run run_game_sync_test with `{"online": {"line": "average"}}`, then with `{"online": {"line": "bad"}}`. The lines are near (20 ms round trip), average (60 ms, 30 ms jitter, 1% lost), bad (200 ms, 100 ms jitter, 5% lost) and bursty (losses in bursts). `players` defaults to the smaller of online_players and 16, `seconds` to the run's own length up to 30, `seed` to 1; past 8 players the rest are simulated players that send the same presses without running the game. Each seat presses what the run held for it, and nothing after the run ends.
4. Read `online.in_step` first. An online game can't finish its request until this run has passed since the last change the sync test guards, a change to any `online_*` setting but `online_port` included.

## Reading the report

- `in_step`, `out_of_step`: whether every copy stayed in step with the server, and where one didn't (the tick and the copy). Out of step is a script or behaviour that is not deterministic, such as one reading the time or iterating something unordered: fix it; no setting hides it.
- `resyncs`: times a copy was sent the whole game again. Any fails the check.
- `compared_ticks`: ticks compared and found the same on every copy (each player's own objects where computers run only their own, as on `world` or with `online_runs` own or own_and_launched). None compared fails the check: run for more `seconds`.
- `corrections_per_minute`, `correction_p99`: how often and how far a player's own character was put right. Advice says when p99 passes 0.5 units, where a correction snaps rather than glides.
- `other_age_p99_ms`: how far behind other players are drawn. Above 250 ms: lower `online_interpolation_ms` or raise `online_snapshot_rate`.
- `down_bytes_per_second`, `up_bytes_per_second`: the worst player's traffic. High down: a smaller `online_interest_radius_cells` or `online_interest_cell`, or `online_far_tier`.
- `allowance_kbit`, `lowest_allowance_kbit`, `lost_percent`: the game's data allowance for each player, the least any player's line was sent at the end, and the most any player's line lost in the last second the server judged it (0 with `online_adapts_to_line` off). With it on, the server sends less to a player whose line is dropping updates, and more again once the line recovers. Advice says when a player was sent less.
- `frame_p99_ms`, `server_tick_p99_ms`: this computer's time for a player's frame and the server's tick, as advice against one tick. A slow server tick: fewer `online_players`.
- `late_inputs`, `refusals`: presses that came too late, and what the server refused from a player.

The timing figures are advice and never fail the test.

## The surprise

A script's effect on a player's own character is instant on `action` and one round trip late on `world`, where the player's computer runs only their own character and hears what the server's scripts did. With `online_runs` own or own_and_launched the same holds on action. Test what a script does to a player on the `bad` line.

With `online_runs` own_and_launched, what a player's `weapon` or `shooter` behaviour throws or fires leaves on the press. A thing a script makes when a player presses a control shows on that player's screen one round trip later; give the object the `weapon` or `shooter` behaviour to have it leave on the press. A weapon held in a hand, or in view on the game's first-person camera, fires on the press too; one held in view on a camera made in play for a joining player fires one round trip late.

## Plays alone only

A game that is never played with other people (a colony sim, a city builder, a story or puzzle game) can give up online play with the world's `offline_only` setting. With it on, no online session, late join or shared world takes the game, its scripts may use the whole tick (the playtest's `tick_work_budget`, not `online_tick_work_budget`), and its listing and Share page say "Plays alone only, no online play". Suggest it when the game has one player and its playtests come near or past `online_tick_work_budget`. The Studio refuses the edit that turns it on until the person picks yes in a start_game_request question with the id `offline_only` and exactly the choices `yes` and `no`, to which it adds what the switch turns off; the person can turn it on themselves. With it on, each playtest says the game can't be played online and warns when its busiest tick goes past the online budget, and run_game_sync_test's `online` run still plays it as if the switch were off but only warns. Turning it off again needs that online run to pass and a playtest inside the online budget before the request can be shown. A plugin that lists `offline_only` among what it reaches is switched on only when the person says yes to turning it on, on the same card; a plugin never changes the setting itself.
