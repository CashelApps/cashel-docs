---
title: "Pacing"
description: "This guide shapes when a game's events happen: a busy opening, a quiet minute, a surprise at the next landmark."
part: "making-games"
slug: "making-games/pacing"
order: 141
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pacing

This guide shapes when a game's events happen: a busy opening, a quiet minute, a surprise at the next landmark. It compares the curve you hope for with what practice players meet, and shows how a game keeps its own rules for its events. Read it when a game feels empty, crowded or repetitive.

Pacing a game: when its events happen, quiet times between them, and how that compares with the curve someone hopes for. Use it when the person asks for a busy opening, a quiet minute, a surprise at the next landmark, or why a game feels empty or crowded. Where things appear is the world's; this is about when.

1. Call `balance_game` with `game` and `pacing` true. It reads the game's own rules for its events, which of them get in each other's way, what happens when nothing may start, and an example plan. A game without such rules can still be watched: its events can be seen, and their rules can't be changed until it has some.
2. Give a balance plan (the `balance` guide) a `pacing` part and play it with several ways of playing, one of whom never goes where the events are:
`"pacing":{"along":"time","target":[{"at":0,"intensity":6},{"at":30,"intensity":1},{"at":110,"intensity":9}],"events":[{"id":"festival","intensity":9,"started":"festival.happened.starts","on":"festival.happened.on","once":true}],"activity":{"fact":"square.square.people","name":"People nearby"}}`
`along` is `time`, `milestones`, or `{"fact":"walker.walk.x","from":0,"to":800}` for a distance. Give each event the `id` its object has in the game's rules, and `started`, a fact that counts its starts or is true while it is on. `on`, `needs` and `said` (a fact that holds the game's own words) are optional. `felt` keeps how tense real people said it was, as `[{"tester":1,"at":40,"tension":7}]`, with a number for each person and no names.
3. The answer says how many runs met each event, when, and what a quiet time held. `overlays` tells a typical run and one far from the rest event by event: `chosen`, `delayed`, `skipped` or `never`, and why when the game's rules show it. A reason it can't see is `unknown`. Never fill that in yourself.
4. Change one thing: put its number in the plan's `change`, and compare. Then show the person both and set it with edit_game_tweak, or an event's `after`, `when` and `once` as any other setting. Read `pacing` again for new conflicts.

What you tell the person: keep three things apart. The target is what someone hopes for, the counts are what practice players met, and only real players can say how tense it felt.

Giving a game rules of its own: make these with ordinary edits, leaving out settings it doesn't need. Seconds everywhere. The behaviours `game.event` and `game.quiet` only hold rules, so the `code` of each is a script of its own that holds only `function on_touch() end`.
- Each event is an object with a behaviour of the game's own, such as `game.event`, with the number settings `earliest`, `latest` (0 for no end), `delay`, `weight`, `cooldown` and `lasts`, the texts `after` (ids of other events, with commas) and `when` (a yes or no value, as `walker.walk.in_town`), and `once`, yes or no. It carries a state `happened`: whole numbers `starts`, `times`, `from`, `to` and `first`, `on`, yes or no, and a text `held`.
- A quiet time is an object with `game.quiet`: `quiet_after` (an event's id) or `quiet_from`, and `quiet_for`. It carries a state `calm` with `on`, yes or no.
- One object has `game.pace`, run by the script below: `spacing` between two starts, `most_at_once` (0 for any number), `recovery` after a failure, and `fallback`, the event that fills in when nothing else may start. It carries a state `clock`: `now` and `fails` start at 0 and `failed` at -1.

What an event does is its own script's: it reads its `happened.on`. If the game forgets `happened` when a player goes back to a checkpoint, an event with `once` comes twice, and the runs show it. In the script, `walker` and `walk.falls` stand for whatever counts a failure in this game:
```luau
-- Starts this game's events by the rules on the objects that carry them.
-- Settings are in seconds and the clock counts frames.
local EVENT, QUIET = "game.event", "game.quiet"
local function frames(seconds) return math.floor(seconds * game.tick_rate() + 0.5) end
local function rule(event, key) return game.setting(event, key, EVENT) end
local function got(event, key) return game.get(event, "happened." .. key) end

-- A fact of the object called `id`, or nothing when the game has no such object
-- or fact. A wrong name in a rule then holds back its own event and no other.
local function fact(id, name)
  local ok, value = pcall(function() return game.get(game.find(id), name) end)
  return if ok then value else nil
end

local function quiet(zone, now)
  local after, from = game.setting(zone, "quiet_after", QUIET), nil
  if after == "" then
    from = frames(game.setting(zone, "quiet_from", QUIET))
  elseif (fact(after, "happened.times") or 0) > 0 then
    from = fact(after, "happened.to")
  end
  return from ~= nil and now >= from and now < from + frames(game.setting(zone, "quiet_for", QUIET))
end

local function done(event, now)
  for name in string.gmatch(rule(event, "after"), "[%w_-]+") do
    if (fact(name, "happened.times") or 0) == 0 then return false end
    if now < fact(name, "happened.first") + frames(rule(event, "delay")) then return false end
  end
  return true
end

local function is_true(name)
  local object, value = string.match(name, "^([%w_-]+)%.(.+)$")
  return name == "" or object ~= nil and fact(object, value) == true
end

-- What keeps an event from starting now, or nothing.
local function held(self, event, now)
  local function pace(key) return game.setting(self, key) end
  local latest = rule(event, "latest")
  if now < frames(rule(event, "earliest")) then return "early" end
  if latest > 0 and now > frames(latest) then return "late" end
  if not done(event, now) then return "after" end
  if not is_true(rule(event, "when")) then return "when" end
  if got(event, "times") > 0 then
    local again = math.max(got(event, "to") + frames(rule(event, "cooldown")), got(event, "from") + 1)
    if rule(event, "once") or now < again then return "done" end
  end
  local failed = game.get(self, "clock.failed")
  if failed >= 0 and now < failed + frames(pace("recovery")) then return "recovery" end
  for _, zone in game.objects("calm") do
    if quiet(zone, now) then return "quiet" end
  end
  local on, close = 0, false
  for _, other in game.objects("happened") do
    if got(other, "times") > 0 then
      if got(other, "to") > now then on = on + 1 end
      close = close or now < got(other, "from") + frames(pace("spacing"))
    end
  end
  if pace("most_at_once") > 0 and on >= pace("most_at_once") then return "crowded" end
  return if close then "spacing" else nil
end

local function pick(self, now)
  local can, all, rest = {}, 0, nil
  for _, event in game.objects("happened") do
    if held(self, event, now) == nil then
      if game.kind(event) == game.setting(self, "fallback") then
        rest = event
      elseif rule(event, "weight") > 0 then
        table.insert(can, event)
        all = all + rule(event, "weight")
      end
    end
  end
  local at = if #can > 1 then game.random() * all else 0
  for _, event in can do
    at = at - rule(event, "weight")
    if at < 0 then return event end
  end
  return can[#can] or rest
end

function on_tick(self, dt)
  local now = game.get(self, "clock.now") + 1
  game.set(self, "clock.now", now)
  local falls = fact("walker", "walk.falls") or 0
  if falls > game.get(self, "clock.fails") then
    game.set(self, "clock.fails", falls)
    game.set(self, "clock.failed", now)
  end
  local event = pick(self, now)
  if event then
    local over = now + frames(rule(event, "lasts"))
    if got(event, "times") == 0 then game.set(event, "happened.first", over) end
    game.set(event, "happened.from", now)
    game.set(event, "happened.to", over)
    game.set(event, "happened.times", got(event, "times") + 1)
    game.set(event, "happened.starts", got(event, "starts") + 1)
  end
  for _, one in game.objects("happened") do
    game.set(one, "happened.on", got(one, "to") > now)
    game.set(one, "happened.held", held(self, one, now) or "")
  end
  for _, zone in game.objects("calm") do
    game.set(zone, "calm.on", quiet(zone, now))
  end
end
```
