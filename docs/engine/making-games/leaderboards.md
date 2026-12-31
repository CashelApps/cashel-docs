---
title: "Leaderboards"
description: "Leaderboards rank the people who play a game, by time, score, distance or anything a script counts."
part: "making-games"
slug: "making-games/leaderboards"
order: 71
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Leaderboards

Leaderboards rank the people who play a game, by time, score, distance or anything a script counts. This guide adds one, with a finish screen in the game's own look, runs that can be watched back and ghosts to race. Read it for any game people will want to beat each other at.

Leaderboards: for a custom finish and ghost racing, add a board, design the game's finish screen and use `enable_ghosts`.

For a picture beside a shared score, use Settings > Account > Player picture > Change avatar. Choose a Winkfold character and colour or use Reset, then Save. The builder picture and team logo stay separate. Clear the player name to appear as Player with the same silhouette as everyone unnamed, even on your own row. Games receive no avatar data. Never infer a player picture, download it or collect identifiers for it.

The board: the edit `set_leaderboard` with an id and its `definition`, kept as leaderboards/\<id>.json, up to 32 a game. `source` says what is counted: {"kind": "ending_time"} for a race or speedrun; `survival_time`; `state_field` with an `object` (or "player"), `component` and `field` for points, moves or distance; `tally` with its `key`; `pack_count` with an `object` and `item`; or `script_submit`. `trigger` says when: `on_win` (the default), `on_loss`, `on_end` for either, or `on_script_submit`. `better` is `lower` or `higher`. `format` is `time_ms`, `time_sec`, `integer`, `decimal`, `distance_m` or `percent`; times are counted in seconds. All but `on_script_submit` need the game's `ending` (the `endings` guide). Add only what suits the game: `medals` (bronze, silver, gold, author) set from playtests rather than guessed, up to 16 more columns in `metrics`, a `tie_breaker`, a `reset` (daily, weekly, monthly, seasonal), `seeded` with a `period` so everyone gets the same random course for that time, and `featured` on the board the game's page shows first.

A script's own score: for laps, combos or anything the sources can't read, give the board the source `script_submit` and the trigger `on_script_submit`, and call `game.keep("leaderboard_submit:<id>", score)` when the run scores: a number, or JSON text {"score": 81.4, "metrics": {"coins": 12}}. A run may score many times; its best counts.

The finish screen: any screen reads three more names, in this game's own look and never a template.
- `finish` is null until the run scores, then { leaderboard, score, formatted, is_new_pb, projected_rank, total_players, percentile (how many players in a hundred it beats), status, status_label, medal, metrics, can_share, note }. `status` goes from `local` to `checking` and then `proven`, or `recorded`, `server_verified`, `rejected` or `unavailable`: show `status_label`, which has the words, and `note`, which says why a run can't be shared or checked.
- `leaderboards['<id>']` has { name, rows, around_me, me, total, scope, loading, unavailable, problem, can_save, saving, run_saved, saved }; a row is { id, rank, name, score, formatted, medal, verification, replay, ghost, mine } and `me` is { rank, best, formatted }.
- `ghost` has { active, name, target_score, formatted, delta_ms, ahead }: `delta_ms` is how far behind the player was at the last checkpoint, less than 0 when ahead.
Whatever isn't known yet is null, so give every number a `v-if`. Before the game is on the Marketplace, or with no connection, the run's score, medal and own best still show and the rest stays empty: design for that first. The actions, from @click only: `share_score('<id>')`, `watch_replay('<id>', row.id)`, `race_ghost('<id>', row.id)` (either without a row is the player's own best), `retry_run()` (`retry_run('<id>')` starts a seeded board's own course), `open_leaderboard('<id>')` and `leaderboard_scope('<id>', 'global')`, or 'country', 'friends' or 'special'. Cashel asks the player before anything is shared and draws the bar a replay is watched with, so make no player for replays. Sharing is the player's choice: never press it for them.

Runs worth keeping: save and replay a run even when it isn't a personal best.
- `save_run('<id>')` keeps the run in play on the player's own device, midway or at its end, once it has scored. Show its button while `can_save`, "Saving" while `saving` and "Saved" while `run_saved`; one saved midway is kept on to its end.
- `saved` lists them newest first, up to 50: { id, score, formatted, medal, metrics, when, status, status_label, can_share, note, replay, ghost }. `watch_replay('<id>', run.id)`, `race_ghost`, `share_score` (while its `can_share`) and `forget_run('<id>', run.id)` each take one. Removing can't be undone, so ask with a second press.
- A shared one joins everyone's special runs, `leaderboard_scope('<id>', 'special')`: newest first, no `rank`. Sharing needs the Marketplace; saving and watching need no connection.
- In a game with long or endless runs the script scores as it goes, so a run can be kept at any moment: put the button on its pause and finish screens, and give saved and special runs a screen.

Make it special, in this game's own art: a bare list of names is the least a board can be.
- The first three stand apart (a podium, plinths, a pole position), each with its own mark, and a `medal` is drawn as this game's medal, not only named. The player's own row (`row.mine`) stands out too.
- A best is celebrated with what this game would throw (sparks, petals, coins) by CSS `@keyframes`, each piece starting a little later: small for `finish.is_new_pb`, big when its `finish.projected_rank` is 1 to 3 too, and nothing for a run that beats no best. It ends by itself in a second or two and never covers or holds up a button. An unknown rank counts as 0 in a comparison, so ask for the rank first.
- `rows` holds up to 100, so give a long board a search, `v-if="has(row.name, local.text.find)"` on the rows over `<input c-text="find" c-keep>`, and quick filters as buttons: `leaderboard_scope` for everyone, country or friends, or a screen script's own, such as runs with a medal. `open_leaderboard` shows the whole board, with a search of its first 10,000 places.

Ghosts: the edit `enable_ghosts` with the `leaderboard`, before or after the game is published. `actors` are the objects a ghost shows, up to 8 (the player's own when left out): name the car as well as its driver, and wheels or a turret that turn by themselves. `checkpoints` are objects passed on the way, in order, for `ghost.delta_ms`. Match `look` to the art: `translucent` suits most games, `silhouette` flat, cartoon and pixel art, `wireframe` retro and neon, `fresnel` science fiction; a `tint` from the game's own palette, or one of its own shaders in `shader`. `sample_hz` 15 suits most, 30 quick turns.

Runs that can be proven: Cashel plays a shared run again to see that it is real, and marks one that scores the same as proven. So what decides a score must come out the same each time: never an AI character's answer, a connector's tool or what a shader reads back. A run that starts from the player's saved progress is refused unless the board has `allow_save`; set it only when what the save holds gives no head start. `replay` is `proven` by default; `best_effort` lets runs that can't be checked rank below those that can, and `none` keeps scores alone.

Prove it: finish a run with playtest_game, whose answer has `leaderboards`: each board's score, medal and columns, or why the run left none, and what would keep a player's run from being proven. Read read_game screens `check`, which knows these names and tries the finish screen with sample players, and see it with take_game_screenshot `screen`. Then run run_game_sync_test: the same inputs must give the same run every time, or no run of the game can be proven.

A game players already have: test as above and draft an update with the `updates` guide. Only the person sends it. Ghosts, medals, names, formats and screens keep scores. Changing source, trigger, `better`, tie-breaker, reset or seed starts the board over. Explain and ask first. Adding a second board preserves the old one. Players remove their scores in Leaderboards. See the `boards` guide for the game's page.

Worked example: screens/finish.html for a board `best-time`, the parts in use and not a look to copy.

```html
<style>
  main { padding: 5vh 5vw; color: white; }
  svg { width: 3vh; height: 3vh; }
  .gold { fill: gold; }
  .silver { fill: silver; }
  .bronze { fill: peru; }
  .author { fill: orchid; }
  .mine { background: rgba(255, 255, 255, 0.2); }
  .burst { position: absolute; inset: 0; pointer-events: none; }
  .burst i { position: absolute; left: calc(var(--at) * 8vw); width: 1vh; height: 2vh; background: gold; animation: fall 1.4s ease-in calc(var(--at) * 0.05s) both; }
  @keyframes fall { from { opacity: 1; } to { opacity: 0; transform: translateY(80vh) rotate(540deg); } }
</style>
<main c-open-when="finish">
  <div class="burst" v-if="finish.is_new_pb && finish.projected_rank && finish.projected_rank <= 3">
    <i v-for="at in [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]" :style="{ '--at': at }"></i>
  </div>
  <h1>{{ finish.formatted }}</h1>
  <p v-if="finish.medal">
    <svg viewBox="0 0 24 24" :class="finish.medal"><path d="M5 1h5l3 7H8zM14 1h5l-3 7h-5z"/><circle cx="12" cy="15" r="7"/></svg>
    {{ finish.medal }} medal
  </p>
  <p v-if="finish.is_new_pb">Your best yet</p>
  <p v-if="finish.projected_rank">Place {{ finish.projected_rank }} of {{ finish.total_players }}</p>
  <p v-if="ghost.active && ghost.formatted">{{ ghost.name }}: {{ ghost.formatted }}</p>
  <p>{{ finish.status_label }}</p>
  <p v-if="finish.note">{{ finish.note }}</p>
  <button @click="leaderboard_scope('best-time', 'global')">Everyone</button>
  <button @click="leaderboard_scope('best-time', 'friends')">Friends</button>
  <button @click="leaderboard_scope('best-time', 'special')">Special runs</button>
  <input v-if="leaderboards['best-time'].rows.length > 7 || local.text.find" c-text="find" c-keep placeholder="Find a player">
  <ol v-if="leaderboards['best-time'].rows.length > 0">
    <li v-for="row in leaderboards['best-time'].rows" v-if="has(row.name, local.text.find)" :class="{ mine: row.mine }">
      <svg v-if="row.rank && row.rank <= 3" viewBox="0 0 24 24" :class="['gold', 'silver', 'bronze'][row.rank - 1]"><path d="M2 6l5 5 5-8 5 8 5-5-2 14H4z"/></svg>
      <span>{{ row.rank }} {{ row.name }} {{ row.formatted }}</span>
      <button v-if="row.replay" @click="watch_replay('best-time', row.id)">Watch</button>
      <button v-if="row.ghost" @click="race_ghost('best-time', row.id)">Race</button>
    </li>
  </ol>
  <button @click="retry_run()">Try again</button>
  <button v-if="finish.can_share" @click="share_score('best-time')">Share</button>
  <button v-if="leaderboards['best-time'].can_save" @click="save_run('best-time')">Save this run</button>
  <p v-if="leaderboards['best-time'].run_saved">Saved</p>
  <ul v-if="leaderboards['best-time'].saved.length > 0">
    <li v-for="run in leaderboards['best-time'].saved">
      <span>{{ run.formatted }} {{ run.when }} {{ run.status_label }}</span>
      <button v-if="run.replay || run.ghost" @click="watch_replay('best-time', run.id)">Watch</button>
      <button v-if="run.can_share" @click="share_score('best-time', run.id)">Share</button>
    </li>
  </ul>
</main>
```
