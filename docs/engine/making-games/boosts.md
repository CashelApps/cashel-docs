---
title: "Boosts"
description: "This guide makes nitrous, boost pads and a car's boost meter, with flames from its exhaust."
part: "making-games"
slug: "making-games/boosts"
order: 127
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Boosts

This guide makes nitrous, boost pads and a car's boost meter, with flames from its exhaust. Read it when vehicles should go faster for a moment.

Boosts: `vehicle_boost` on the `car`: `nitrous` adds `boost_power` (0.5 unless set: half again) of its engine's pull through its gears while the throttle is down, `thrust` pushes it along its forward at `boost_power` of its weight, in the air too; a full meter fires for `boost_seconds` and fills again by `boost_refill` (`time`, `drifting` sliding sideways, `slipstream` close behind another car, or `none`) over `boost_refill_seconds`. Players hold a `boost` action; a declared `car` state's `boost` field shows the meter out of 100 and setting it fills it, for pick-ups and pads, and `vehicle.dashboard` keeps `boost` and `boosting` for the HUD. AI drivers fire it as `driver_boost` says (`racing` on straights, to finish a pass and to hold off a car behind; `getaway` while fleeing). Name each exhaust once: an object with no shape inside the car, named for it, such as `Exhaust left`, placed where the pipe ends and turned to face out of it (+z); not a `marker`, which would list it among the game's places. For a car that is one model, give its recipe an empty at each pipe's end (`exhaust_left`), read where it is from make_game_model's facts.points (in the engine's frame) and set the exhaust object's `position` and `rotation` there; not `parent_bone`, which effects don't follow. Put each boost effect inside the exhaust with no position of its own: it rides there, turned with it, and follows the car. `boost` is the only effect today; anything else put inside shows all the time. For flames and a whoosh, give the effect no body, `vehicle_effect` `boost`, its model (flames), a `particle_emitter` or both, and a looping sound: it is drawn, emits and sounds only while the boost fires. Never push a physics car from a script for a boost.
