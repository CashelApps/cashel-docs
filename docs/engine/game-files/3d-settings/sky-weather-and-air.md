---
title: "Sky, weather and air"
description: "Settings for the sky, sun, moon and stars, the time of day, clouds, wind, fire, smoke, rain, snow and fog."
part: "game-files"
slug: "game-files/3d-settings/sky-weather-and-air"
order: 416
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sky, weather and air

Settings for the sky, sun, moon and stars, the time of day, clouds, wind, fire, smoke, rain, snow and fog.

## Sky colours

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sky_top` | Sky colour overhead | `colour` | `game.set_lighting`, `game.tween_lighting` | The sky's colour straight up. Setting an overhead, horizon or bottom colour paints the sky. With a sun and no painted colours or sky picture, the air and the sun's height colour the real sky. |
| `sky_horizon` | Sky colour at the horizon | `colour` | `game.set_lighting`, `game.tween_lighting` | The sky's colour at the horizon. It also fills the lower sky unless you set sky_bottom or sky_ground_horizon. |
| `sky_bottom` | Sky colour straight down | `colour` | `game.set_lighting`, `game.tween_lighting` | The painted sky's colour straight down. It blends from sky_horizon or sky_ground_horizon as the camera looks lower, and colours the sky's light and reflections from below. |
| `sky_ground_horizon` | Sky colour just below the horizon | `colour` | yes | The painted sky's horizon colour on the lower side. Omit it for a continuous fade from sky_horizon. With no sky_bottom it fills the whole lower sky. |
| `sky_ground_curve` | Sky ground curve | `number 0.1 8.0` | yes | How quickly the painted sky blends to sky_bottom. The default 0.5 matches the upper sky's curve. Smaller values reach the bottom colour sooner. |
| `sky_curve` | Sky curve | `number 0.1 8.0` | yes | How the painted sky blends from sky_horizon up to sky_top, as Godot's sky_curve: the default 0.5 is the painted sky's usual fade; smaller values (0.1 to 0.3) leave a thin horizon band under a sky mostly the top colour, larger ones (1 to 3) keep the horizon colour high up the sky, as a sunset or a hazy toon sky has it. |
| `sky_middle` | Sky colour in the middle | `colour` | `game.set_lighting`, `game.tween_lighting` | A third colour the painted sky passes through between sky_horizon and sky_top, at sky_middle_height along the fade: the pink band between a gold horizon and a blue top at dawn, or the orange between a red horizon and a purple top at dusk. Unset, the sky blends straight from the horizon colour to the top. It lights the world with the rest of the painted sky. |
| `sky_middle_height` | Sky middle colour's height | `number 0.05 0.95` | yes | Where sky_middle sits along the painted sky's fade (set by sky_curve), from 0.05 (just above the horizon) to 0.95 (almost straight up): 0.5 unless set. It does nothing without sky_middle. |
| `sky_exact_colour` | Show the painted sky's exact colours | `bool` | yes | Draw the painted background in its authored display colours, independent of camera exposure and the scene's tone curve. Fog, sky styles and screen colour effects still apply. Sky brightness still sets the sky's light and reflections. |
| `sky_nits` | Sky brightness, in nits | `number 0.0 100000.0` | `game.set_lighting`, `game.tween_lighting` | How bright a painted sky is straight up. A clear day is about 5,000; dusk about 50. The real sky's brightness comes from the sun's. |
| `ambient_lux` | Fill light, in lux | `number 0.0 100000.0` | yes | Extra even light everywhere, on top of the sky and the lights. |

## Real sky

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `turbidity` | Haze | `number 0.0 20.0` | `game.set_lighting`, `game.tween_lighting` | How hazy the real sky's air is (three.js Sky's turbidity): 2 is a clear day, 10 a hazy summer afternoon. Haze whitens the sky, dims and reddens the sun and veils distant hills. |
| `rayleigh` | Sky blueness | `number 0.0 4.0` | `game.set_lighting`, `game.tween_lighting` | How strongly the real sky's air scatters blue light (three.js Sky's rayleigh): 1 is Earth's, 0 a black sky with only haze, 3 a deep blue one with red sunsets. |
| `mie_coefficient` | Haze amount | `number 0.0 0.1` | `game.set_lighting`, `game.tween_lighting` | How much haze the real sky's air holds for its turbidity (three.js Sky's mieCoefficient): 0.005 is Earth's; 0.05 is thick haze. |
| `mie_directional_g` | Glow round the sun | `number 0.0 0.99` | `game.set_lighting`, `game.tween_lighting` | How tightly the haze glows round the sun (three.js Sky's mieDirectionalG): 0 spreads the glow over the whole sky, 0.8 is Earth's, 0.99 a small bright halo. |

## World air

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `rayleigh_colour` | Air colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The colours the real sky's air scatters, as Unreal's Sky Atmosphere's Rayleigh scattering: each channel scatters as strongly as its share of Earth's blue, scaled by rayleigh. Earth's is #74abff: blue scatters most, so the sky is blue and sunsets red. Make green the strongest for a green sky with violet sunsets, or red for a pink one. Unset keeps Earth's. |
| `haze_colour` | Haze colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The colour the real sky's haze scatters (Unreal's Mie scattering): white is Earth's, an orange-brown gives a dusty or smoggy sky and tints far hills. The haze dims every colour alike and swallows those it doesn't scatter, so a butterscotch haze with a low rayleigh gives a dusty, Mars-like sky. Unset keeps Earth's. |
| `haze_absorption` | Haze darkness | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much of the light it meets the real sky's haze swallows rather than scatters (Unreal's Mie absorption, as a share): about 0.09 is Earth's clear-day haze; 0.5 is soot or smog, darkening the sky and the sun. Unset keeps Earth's. |
| `absorption_colour` | High air's colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The colours the real sky's high layer swallows, as Earth's ozone (Unreal's other absorption): each channel as strongly as its share of Earth's green. Earth's is #9fff3c, which keeps the sky blue at dusk; black leaves dusk orange and grey. Unset keeps Earth's. |
| `planet_radius` | Planet size, in km | `number 10.0 100000.0` | `game.set_lighting`, `game.tween_lighting` | The planet's radius in kilometres (Unreal's bottom radius): Earth's is 6,360. A smaller planet curves away sooner, so a low sun shines through less air and its sunsets are paler. Unset keeps Earth's. |
| `air_height` | Air height, in km | `number 1.0 1000.0` | `game.set_lighting`, `game.tween_lighting` | How high the real sky's air reaches above the ground, in kilometres (Unreal's atmosphere height): Earth's is 100. Thin air, a few kilometres, gives a darker blue sky at noon; it does not change how thick the air is at the ground. Unset keeps Earth's. |
| `ground_albedo` | Ground brightness under the air | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much light the ground sends back up into the real sky's air (Unreal's ground albedo), 0 to 1: 0.3 is Earth's; a snow or desert world is brighter low down. Unset keeps Earth's. |
| `sky_luminance` | Sky brightness factor | `number 0.0 100.0` | `game.set_lighting`, `game.tween_lighting` | What the real sky's own light, and the haze it lays over far things, is multiplied by (Unreal's sky luminance factor), the sun's left as it is: 1 is Earth's, 0.5 a darker, moodier sky with dimmer haze, 2 a glowing one. It also changes the light the sky gives the world. Unset keeps 1. |

## Sky look

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sky_ramp_low` | Sky ramp, low colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The sky ramp's colour at its dark end (its horizon, with sky_ramp_by height). The sky's brightness (or height) picks its colour along the ramp, as a toon material's light picks one from its gradient_map, and its clouds, the sun's and moon's glow, the fog and the haze on far land take the same colours, so a toon, retro or painted sky comes from the real one and still follows the time of day. With sky_ramp_high it makes a two-colour ramp, and sky_ramp_middle adds a third between them. A picture in the world's sky_ramp slot, read along its middle row from left to right (up to 16 colours), takes their place. |
| `sky_ramp_middle` | Sky ramp, middle colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The sky ramp's colour halfway along, between sky_ramp_low and sky_ramp_high. |
| `sky_ramp_high` | Sky ramp, high colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The sky ramp's colour at its bright end (straight up, with sky_ramp_by height). With only one of sky_ramp_low and sky_ramp_high set, the other end is black. |
| `sky_ramp_by` | What places the sky on its ramp | `choice brightness height` | yes | brightness (the default): night, dusk and the shaded sides of clouds take the ramp's low colours and the bright sky and the sun's glow its high ones. height: the horizon takes the low colour and straight up the high one, while the sky's own brightness, its clouds and the time of day still show through. |
| `sky_bands` | Sky colour steps | `int 0 16` | `game.set_lighting`, `game.tween_lighting` | How many hard steps the sky, its clouds and its fog are drawn in, as a toon material's light steps: 0 (the default) keeps them smooth. With a ramp (sky_ramp_low and sky_ramp_high, or the sky_ramp slot's picture), its colours in that many flat bands; without one, the sky's brightness in that many steps from black up, so a night stays dark, with its own colours kept. |
| `sky_band_softness` | Sky step softness | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How soft the edges between sky_bands are, 0 to 1: 0 (the default) hard, 1 a smooth blend. In pixel mode with dithering on, the edges are dithered in the screen's dither pattern instead. |
| `sky_saturation` | Sky colourfulness | `number 0.0 4.0` | `game.set_lighting`, `game.tween_lighting` | How colourful the sky, its clouds and its fog are: 1 (the default) as they are, 0 grey, 2 twice as strong. For a painterly or moody sky made from the real one. |
| `sky_hue_shift` | Sky hue turn, in degrees | `number -180.0 180.0` | `game.set_lighting`, `game.tween_lighting` | Turns the sky's colours round the colour wheel by this many degrees, its clouds and fog with it: 0 (the default) keeps them, 30 leans a blue sky towards violet, 180 makes it orange. For a strange world's sky. |
| `sky_tint` | Sky tint | `colour` | `game.set_lighting`, `game.tween_lighting` | A colour the styled sky, its clouds and its fog are multiplied by, after the ramp and the hue: white (the default) keeps them. |
| `sky_lights_world` | Styled sky lights the world | `bool` | yes | Whether the sky as styled by sky_ramp, sky_bands, sky_saturation, sky_hue_shift and sky_tint also lights the world and shows in shiny things, as the real sky does: on unless set to false, when only the sky, clouds and fog that are drawn take the style. |
| `show_sun_disc` | Show the sun's disc | `bool` | `game.set_lighting`, `game.tween_lighting` | Whether the sun's disc is drawn in the sky (three.js Sky's showSunDisc). On unless set to false. |

## Sun and moon

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sun_angular_size` | Sun size | `number 0.0 60.0` | `Sky.SunAngularSize` | How wide the sun's disc is drawn, in degrees, as Roblox's Sky.SunAngularSize: 0.53 (the real sun's) unless set; 2 to 10 draw the big sun of a cartoon, storybook or alien sky, and 0 hides the disc while the sun still lights the world. Only the picture changes: the disc keeps the real sun's brightness, its light on the world stays the same, and its shadows' softness is the sun light's own light_size. |
| `sun_disc_colour` | Sun colour in the sky | `colour` | yes | Colours the sun's disc and its glow in the sky, at its light's brightness, a deeper colour drawn a little softer so it shows through the picture's tone rather than washing out white: the sun light's own colour unless set; a deep yellow for a cartoon sun, white for a harsh desert one, red or blue for an alien star. The light the sun gives the world keeps the sun light's own colour and intensity, which are set on that directional light. |
| `sun_glow` | Sun glow | `number 0.0 100.0` | yes | How bright a soft glow round the sun's disc is, on any sky, painted or real: 0 (none) unless set, 0.5 a gentle haze, 1 a clear halo, 3 to 10 the blazing sun of a cartoon, desert or summer sky. It is drawn in the disc's colour, behind the clouds and in the fog, only while show_sun_disc is on (with sun_angular_size 0 it is a glow with no disc), and fades as the sun sets with its light; the real sky's own glow from its haze (mie_coefficient, mie_directional_g) comes on top. Only the picture changes. |
| `sun_glow_size` | Sun glow size | `number 0.1 90.0` | yes | How far the glow round the sun (sun_glow) reaches, in degrees from the sun's middle: 8 unless set; 2 to 4 a tight halo, 15 to 30 a wide summer haze. It fades smoothly to nothing past it. |
| `sun_softness` | Sun edge softness | `number 0.0 1.0` | yes | How soft the edge of the sun's disc is, on any sky: 0 (sharp, unless set) to 1 (fading all the way from its middle); 0.2 to 0.4 give the soft sun of a watercolour or a hazy toon sky. The disc keeps its size (sun_angular_size). Only the picture changes. |
| `sun_plain` | Flat painted sun | `bool` | yes | Paints the sun's disc as a flat shape in its colour (sun_disc_colour, or its light's own colour) over the sky, as bright as the sky's own colours, rather than a blazing light that glows white: the flat yellow sun of a cartoon, low-poly or pixel-art sky. With sky_exact_colour it shows exactly that colour. Off unless set. sun_glow still adds its halo round it. Only the picture changes. |

## Time of day

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `clock_time` | Time of day | `number 0.0 24.0` | `game.set_lighting`, `game.tween_lighting` | The time of day in hours, as Roblox's Lighting.ClockTime: 0 is midnight, 6.5 just after sunrise, 12 noon, 18.5 dusk. It moves the world's sun (its brightest directional light) across the sky, rising in the east (+x) at 6, highest in the south (+z) at noon and setting in the west at 18, and the real sky's colours follow. A world with no directional light or sky picture gets a built-in sun for it to move, as Roblox's does: white, 100000 lux at its height, with shadows. Once the sun is 6 degrees down, the full moon lights the world and the stars come out; ambient_lux stays as set, so keep it low for a dark night. Unset, the sun shines the way its light points. |
| `day_length` | Length of a day | `number 0.0 1440.0` | `Lighting.DayLength` | How many minutes of play a whole day and night take: the time of day starts at clock_time and moves on as the game plays, taking the sun, moon and stars round with it and dimming ambient_lux, set for the hour clock_time names, through dusk to moonlight and back by day, and every creature that keeps day and night hours follows it. 24 makes a day last 24 minutes; 0 or unset keeps the clock where clock_time puts it. It does nothing without clock_time. |
| `day_clip` | Look by the hour | `text 64` | no | The keyframe clip the world plays through each day, by its name among the game's keyframe clips: pink dawns, blue noons, orange dusks and purple nights for a painted sky, or a warmer fog at dusk on the real one. Its keyframes' offsets are hours of the world's clock over 24, so 0.25 is 6 in the morning and 0.75 6 in the evening, and it runs round midnight from its last keyframe to its first; its duration, delay, iterations, direction and fill don't count. Each keyframe keys any of the world's own look settings by name, as the world writes them: the sky (sky_top, sky_horizon, sky_bottom, sky_ground_horizon, sky_ground_curve, sky_curve, sky_middle, sky_middle_height, sky_exact_colour, sky_nits, ambient_lux, show_sun_disc, sun_angular_size, sun_disc_colour, sun_glow, sun_glow_size, sun_softness, sun_plain, star_count, star_colour, star_twinkle, star_size, star_brightness, milky_way, milky_way_colour, star_exposure, stars_all_round, moon_angular_size, moon_colour, moon_markings, moon_softness, moon_plain, moon_glow, moon_glow_size, background_intensity, background_blurriness, background_rotation, environment_rotation, environment_intensity, environment_specular_scale, environment_diffuse_scale), the real sky's air (turbidity, rayleigh, mie_coefficient, mie_directional_g), the clouds (cloud_coverage, cloud_density, cloud_elevation, cloud_colour, cloud_bands, cloud_shade_colour, cloud_outline_thickness, cloud_outline_colour), the fog (fog_colour, fog_near, fog_far, fog_density, fog_height, fog_height_density, volumetric_fog_anisotropy, fog_bands, fog_far_colour) and the finished picture (tone_mapping_exposure, contrast, saturation, tint_colour, white_balance, lift, gamma, gain, vignette, bloom_strength, bloom_radius, bloom_threshold, lens_flare, lut_intensity, film_grain, chromatic_aberration, motion_blur, lens_dirt_intensity, ambient_occlusion_intensity, ambient_occlusion_radius, aperture, focus). Colours blend so dusk doesn't go grey, yes or no settings change at a keyframe, and each keyframe's easing eases on to the next. It plays while the world has a clock (clock_time, or one a script sets), with day_length running or the clock still. A script's Lighting setting wins over it until game.clear_lighting gives it back. Needs game format 24. |
| `geographic_latitude` | Latitude | `number -90.0 90.0` | `game.set_lighting`, `game.tween_lighting` | How far north of the equator the world is, in degrees, as Roblox's Lighting.GeographicLatitude: the noon sun stands 90 less this above the horizon, so 0 puts it straight overhead and 60 low in the south. Below 0 is south of the equator, where the noon sun stands in the north. 41.73 unless set. |
| `sun_elevation` | Sun height | `number -90.0 90.0` | `game.set_lighting`, `game.tween_lighting` | How high the sun stands, in degrees above the horizon, as three.js's sky example's elevation: 90 straight overhead, 2 a sunset, below 0 after it, and below -6 night under the moon. It points the world's sun (the built-in one when the world has no directional light or sky picture) when clock_time is unset; unset, the sun keeps its light's own height. |
| `sun_azimuth` | Sun bearing | `number -360.0 360.0` | `game.set_lighting`, `game.tween_lighting` | Which way round the sun stands, in degrees, as three.js's sky example's azimuth: 0 towards +z, 90 towards +x, 180 towards -z. It points the world's sun (the built-in one when the world has no directional light or sky picture) when clock_time is unset; unset, the sun keeps its light's own bearing. |

## Night sky

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `star_count` | Stars | `int 0 20000` | `game.set_lighting`, `game.tween_lighting` | How many stars the night sky shows, as Roblox's Sky.StarCount, at their real brightness, so they come out as the sky darkens and turn with clock_time. The real sky shows 3,000 unless set; a painted sky shows them only when this is set; 0 shows none. For stars in a scene exposed for daylight, such as a lit space scene, set star_exposure too, and stars_all_round for stars below the horizon. |
| `star_colour` | Star colour | `colour` | `game.set_lighting`, `game.tween_lighting` | Tints every star, each of which keeps its own real colour from blue-white to orange: white leaves them real, a warm yellow suits a cartoon night, and pixel art snaps them to its palette like everything else. |
| `star_twinkle` | Star twinkle | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much the stars twinkle, from 0 (steady, unless set) to 1 (a strong flicker): each star brightens and dims on its own, more near the horizon, where the air is thicker, as real stars do. It follows the game's clock, so a replay or a saved picture twinkles the same. |
| `star_size` | Star size | `number 0.25 4.0` | yes | How big each star is drawn, against its usual size of a pixel or so: 1 unless set, 0.25 to 4. Bigger stars show plainly in a cartoon or storybook night; each keeps its own brightness, so a big one is as bright in the middle but wider. In pixel art, with this set, the stars are drawn as hard squares a whole number of the picture's pixels across, as many as this rounds to (one at least); unset, they stay the usual soft spots. Only the picture changes. |
| `star_brightness` | Star brightness | `number 0.0 1000.0` | `game.set_lighting`, `game.tween_lighting` | How bright the stars are against their real brightness: 1 unless set. Real stars show only once the sky is dark, so raise this (10 to 100) for stars that show in a bright painted night sky (whose sky_nits is a night's, under about 1) or at dusk, as cartoon and pixel-art skies often have them; 0.3 dims them for a hazy town sky. A camera at a daylight exposure, as in a lit space scene, needs star_exposure as well: no brightness here makes up the thousands of times a daylight exposure dims them. |
| `milky_way` | Milky Way | `number 0.0 1000.0` | `game.set_lighting`, `game.tween_lighting` | How bright the Milky Way's band of faint stars, glowing clouds and dark dust lanes is: 0 (unless set) shows none, 1 is the real one on a dark country night, which shows only once the sky is dark and the moon is low or thin, and 5 to 50 make it plain in a stylised night; a painted night sky needs a night's sky_nits (under about 1) for it to show, and more (up to 1000) the brighter that sky is. It turns with the stars as clock_time moves on. |
| `milky_way_tilt` | Milky Way tilt | `number 0.0 90.0` | `game.set_lighting`, `game.tween_lighting` | How steeply the Milky Way's band crosses the sky, in degrees against the sky's equator, the sun's path: 62.87 (the real one's) unless set, 0 lays it along the sun's path and 90 runs it through the pole. |
| `milky_way_colour` | Milky Way colour | `colour` | `game.set_lighting`, `game.tween_lighting` | Tints the Milky Way, whose own colour is warm at its bright middle and bluer along its arms: white leaves it real; purple, teal or pink paint a fantasy sky. |

## Star visibility

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `star_exposure` | Star exposure | `number -6.0 20.0` | `Lighting.StarExposure`, `Lighting.StarsAllRound` | The exposure the stars and the Milky Way are drawn at (EV100), whatever the camera's own, so they show in a scene exposed for its lit objects, as Unreal's EyeAdaptationInverse keeps an emissive steady: unset, they take the camera's own exposure, as real stars do, and vanish at a daylight exposure. For a space game, or lit ships and planets under a night sky, whose camera sits at a daylight exposure (11 to 15), set -4 (a dark night's exposure) to draw them as a night camera sees them: the brightest a few pixels across and thousands of faint points; 0 to 2 shows only the brighter ones, and star_brightness and milky_way tune them from there: milky_way 1 is the real band here, and the 5 to 50 a stylised night takes at the camera's exposure would glare across the sky. The sky behind is still drawn at the camera's exposure, so paint it dark (a deep navy or black sky_top and sky_horizon); they are drawn only while the brightest would show against it. They keep their exposure while automatic exposure adapts, and show by day too, so a world whose clock runs through the day keys star_exposure in its day_clip (about 15 by day, -4 by night). Only the picture changes. |
| `stars_all_round` | Stars all round | `bool` | `Lighting.StarExposure`, `Lighting.StarsAllRound` | Whether the stars and the Milky Way fill the whole sky, below the horizon too and as bright everywhere, as seen from space with no ground or air to hide or dim them: off (unless set), they show only above the horizon, dimmed and reddened low down as the air does. Turn it on for a space game, with star_exposure, so the camera finds stars whichever way it looks; the painted sky's lower half (sky_ground_horizon and sky_bottom, or sky_horizon unless set) is drawn behind them, so paint it as dark as the sky above. Their twinkle (star_twinkle) is even all round. Only the picture changes. |

## Moon

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `moon_phase` | Moon phase | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | Where the moon is in its month, from 0 to 1: 0 new (unlit, beside the sun), 0.25 the first quarter (half lit, high in the south at dusk and setting at midnight), 0.5 full (unless set: opposite the sun, up all night), 0.75 the last quarter (rising at midnight). The moon stands as far round from the sun as its phase says, the side facing the sun lit, and its light dims to match: a half moon gives about a tenth of the full moon's light, a thin crescent almost none, so a night under it is darker (the world's ambient_lux stays as set, so lower it too for a dark painted night). A moon object's phase places it the same way; with moon_elevation set it only says how much of the disc is lit, on the side facing the sun. |
| `moon_cycle` | Moon's month | `number 0.0 1000.0` | yes | How many days of play the moon takes to go round its phases, starting from moon_phase: 29.5 is the real moon's month, 8 is a short game month. Each day is as long as day_length, so it does nothing while the clock stands still. 0 or unset holds the moon at moon_phase. |
| `moon_angular_size` | Moon size | `number 0.0 60.0` | `game.set_lighting`, `game.tween_lighting` | How wide the moon's disc is, in degrees, as Roblox's Sky.MoonAngularSize: 0.53 (the real moon's) unless set; 2 to 10 draw the big moon of a cartoon or fantasy sky, and 0 hides the disc while it still lights the world. The disc keeps the real moon's brightness and its light on the world stays the same, so a big moon doesn't make the night brighter. |
| `moon_colour` | Moon colour | `colour` | `game.set_lighting`, `game.tween_lighting` | Colours the moon's disc and its light, as bright whatever the colour: moonlight's cool white unless set; a deep orange or red for a harvest or blood moon, pale green or violet for an alien one. |
| `moon_markings` | Moon markings | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How plainly the moon's face shows its dark seas and bright craters, from 0 (a plain disc, unless set) to 1 (the real moon's face). Above 0 the disc is drawn a little less bright, so its face shows rather than glaring white. |
| `moon_elevation` | Moon height | `number -90.0 90.0` | `game.set_lighting`, `game.tween_lighting` | Places the moon by direction rather than by its phase: how high it stands, in degrees above the horizon, as sun_elevation. It then stays put as the clock moves on, lit on the side facing the sun. On the world it places the moon that lights the night; on a moon object, that moon. |
| `moon_azimuth` | Moon bearing | `number -360.0 360.0` | `game.set_lighting`, `game.tween_lighting` | With moon_elevation: which way round the moon stands, in degrees, as sun_azimuth: 0 towards +z, 90 towards +x, 180 towards -z. 0 unless set. |
| `moon_tilt` | Moon path tilt | `number -90.0 90.0` | `game.set_lighting`, `game.tween_lighting` | How far the moon's path leans from the sun's, in degrees: 0 unless set, so it rises and sets along the sun's path; 5 is the real moon's, and a second moon with 30 crosses the sky on a path of its own. |
| `moon` | One more moon | `bool` | yes | Makes this object one more moon in the sky, beside the world's own: its moon_phase, moon_cycle, moon_angular_size, moon_colour, moon_markings, moon_tilt, moon_softness, moon_plain, moon_glow and moon_glow_size describe it as the world's describe the moon, and it follows its own phase round the sky as the clock moves on, unless moon_elevation (and moon_azimuth) place it by direction instead. Its position, shape and size do nothing; give it no shape. Up to 7 show; it lights the world only with moon_lights. |
| `moon_lights` | Moon lights the world | `bool` | yes | On a moon object: whether it lights the world too, softly and without shadows, with the light a moon of its phase gives (a full one about as much as the world's full moon). Off unless set, so it is only drawn in the sky. The world's own moon always lights the night. |
| `moon_softness` | Moon edge softness | `number 0.0 1.0` | yes | How soft the edge of the moon's disc is, as sun_softness the sun's: 0 (sharp, unless set) to 1. On the world it shapes the world's moon; on a moon object, that moon. Only the picture changes. |
| `moon_plain` | Flat painted moon | `bool` | yes | Paints the moon's disc as a flat shape in moon_colour over the sky, as bright as the sky's own colours, as sun_plain paints the sun: the flat cream or pale yellow moon of a cartoon or pixel-art night, still lit by its phase (its dark part shows the sky) and marked by moon_markings. Off unless set. On the world it paints the world's moon; on a moon object, that moon. Only the picture changes. |
| `moon_glow` | Moon glow | `number 0.0 100.0` | yes | How bright a soft glow round the moon is, as sun_glow round the sun: 0 (none) unless set, 0.5 a gentle haze, 1 a clear halo, 3 to 10 the big glowing moon of a storybook or spooky night. It is drawn in the moon's colour, dims with its phase, and shows behind the clouds and in the fog. On the world it lights round the world's moon; on a moon object, that moon. Only the picture changes. |
| `moon_glow_size` | Moon glow size | `number 0.1 90.0` | yes | How far the glow round the moon (moon_glow) reaches, in degrees from its middle: 8 unless set; 2 to 4 a tight ring, 15 to 30 a wide haze. It fades smoothly to nothing past it. |

## Sky picture

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `background_intensity` | Sky picture brightness | `number 0.0 10.0` | yes | How bright the sky picture in the sky slot is drawn, with any clouds in front of it (three.js's backgroundIntensity): 1 as the picture is, 2 twice as bright. Only the drawn sky changes; how much it lights things is environment_intensity. |
| `background_blurriness` | Sky picture blur | `number 0.0 1.0` | yes | How blurred the sky picture is drawn (three.js's backgroundBlurriness), from 0 (sharp) to 1 (a soft wash of its colours), so a busy picture doesn't pull the eye from the game. |
| `background_rotation` | Sky picture turn | `vector3 -360.0 360.0` | yes | How the sky picture is turned, in degrees, as an object's rotation is: y turns it round, to put its sun where the game's sun is; x and z tilt it. Its light turns with it. |

## Environment picture

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `environment_rotation` | Environment picture turn | `vector3 -360.0 360.0` | yes | How the picture in the world's environment slot is turned, in degrees, as an object's rotation is (three.js's environmentRotation): y turns it round, to put its bright window or lamp where the game's light comes from; x and z tilt it. Without an environment picture it does nothing. |
| `environment_intensity` | Sky light strength | `number 0.0 10.0` | `game.set_lighting`, `Lighting.EnvironmentIntensity` | How strongly the sky lights things and shows in shiny surfaces (three.js's environmentIntensity): 1 is real; 0 leaves only the sun, the lights and the fill light. Works with every sky: a picture, painted colours or the real sky. |
| `environment_specular_scale` | Sky reflections | `number 0.0 1.0` | yes | How much the sky shows in shiny surfaces (Roblox's EnvironmentSpecularScale), on top of environment_intensity: 1 is real; 0 leaves shiny things reflecting only the sun and the lights, for a flat or hand-drawn look. |
| `environment_diffuse_scale` | Sky light on matt things | `number 0.0 1.0` | yes | How much of the sky's light matt surfaces gather (Roblox's EnvironmentDiffuseScale), on top of environment_intensity: 1 is real; 0 lights them only by the sun, the lights and the fill light. |

## Clouds

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `cloud_coverage` | Cloud cover | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much of the sky clouds cover (three.js Sky's cloudCoverage), from 0 (clear) to 1 (overcast). The real sky starts at 0.4; a painted sky or a sky picture stays clear unless this is set. |
| `cloud_density` | Cloud thickness | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How thick the clouds are (three.js Sky's cloudDensity), from thin wisps the sun shines through to 1 (heavy grey clouds that shade the ground); 0 draws none. 0.4 unless set. |
| `cloud_elevation` | Cloud height | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How high the clouds float (three.js Sky's cloudElevation), from 0 (low, about 500 m up) to 1 (high, about 8 km up). 0.5, about 2 km, unless set. |
| `cloud_colour` | Cloud colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The clouds' own colour (Roblox Clouds' Color), which tints the light of the sun and sky they show. White unless set. With cloud_bands or cloud_shade_colour set it is the colour of their lit side. |

## Styled clouds

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `cloud_scale` | Cloud size | `number 0.125 8.0` | yes | How big the clouds and the gaps between them are (the name three.js Sky gives its cloudScale), as a multiple of the engine's own: 1 unless set, 2 clouds twice as wide, 0.5 half as wide, which suits a small cartoon or pixel-art sky. Their cover, thickness and height stay as set. |
| `cloud_speed` | Cloud speed | `number 0.0 50.0` | yes | How fast the clouds drift with global_wind (the name three.js Sky gives its cloudSpeed), as a multiple of the wind's own speed: 1 unless set, 0 holds them still whatever the wind, 5 races them across the sky as a time-lapse or a cartoon does. Only the picture changes. |
| `cloud_bands` | Cloud light steps | `int 0 16` | yes | How many flat steps of light clouds are drawn in, as toon materials step theirs: 0, the default, shades them smoothly, as real clouds; 2 gives cartoon clouds a lit side and a shaded side, 3 or 4 a softer cel look, and 1 paints each cloud one flat colour, as a 2D cartoon does. The lit side is cloud_colour and the shaded side cloud_shade_colour, both lit by the sun and sky, so they still glow warm at dusk. Works on flat and tall clouds, in every sky, and in reflections. |
| `cloud_edges` | Cloud edges | `choice soft hard steps custom` | yes | How the clouds' edges are drawn, in the words particle_edges takes: soft (the default) fades them, as real clouds; hard cuts them clean, a crisp line about a pixel wide, for cartoon, low-poly and anime skies; steps draws their fringe in three flat bands, for toon and cel-shaded looks; custom cuts them with the game's own edge shader, named in edge_shader on the world, and any ink line round them keeps to where soft clouds fade by half; soft until it names one. In pixel mode the edges are cut on the art's own pixels. |
| `cloud_shade_colour` | Cloud shade colour | `colour` | yes | The colour of the clouds' shaded side, as an mtoon material's shade colour: a soft lilac or blue-grey suits most cartoon skies. Unset, with cloud_bands set, it is cloud_colour a little darker; set without cloud_bands, the clouds blend smoothly from it to cloud_colour. |
| `cloud_outline_thickness` | Cloud outline width | `number 0.0 0.05` | yes | From 0 to 0.05: how wide an ink line is drawn round the clouds, measured as outline_thickness measures objects' lines, a share of half the screen's height (0.003 is about 1.6 pixels on a 1080-line screen, 0.01 a bold cartoon line). 0, the default, draws none. It is drawn wherever the clouds are seen, against the sky or over land, but not in reflections. Best with cloud_edges hard or steps. |
| `cloud_outline_colour` | Cloud outline colour | `colour` | yes | The colour of the ink line round the clouds, the objects' outline_colour (black) unless set. Its last pair is opacity: below ff the line is drawn see-through. |

## Cloud kinds

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `cloud_sheets` | Flat cloud sheets | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | The share of the clouds that are flat, even grey sheets (stratus), from 0 to 1, in patches across the sky; the rest are puffy unless cloud_towers takes some. Near 1 with cloud_coverage near 1 is a dull overcast day. 0 unless set. |
| `cloud_towers` | Storm towers | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | The share of the clouds that tower into storm clouds (cumulonimbus), from 0 to 1: tall, dark-bottomed columns several times higher than the puffy clouds, spreading into flat anvils at their tops. Raise it with cloud_coverage and cloud_density to build a storm. Shares with cloud_sheets that add up past 1 are scaled down alike. 0 unless set. |
| `cirrus_coverage` | High wispy clouds | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much of the sky thin, wispy cirrus cover far above the other clouds, about 9 km up, from 0 to 1: long streaks along the wind that the sun shines through, glowing at sunrise and sunset. Drawn on every graphics level and in browsers, and with or without other clouds. 0 unless set. |
| `cirrus_speed` | High cloud speed | `number 0.0 20.0` | `game.set_lighting`, `game.tween_lighting` | How fast the cirrus drifts, as a multiple of global_wind, from 0 (still) to 20: the wind high up blows harder than at the ground. 3 unless set. |

## Wind

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `global_wind` | Wind | `vector3 -100.0 100.0` | `game.set_wind`, `Workspace.GlobalWind` | The wind, in metres a second, as Roblox's Workspace.GlobalWind: the clouds drift with it. (2, 0, 0), a light breeze along x, unless set; (0, 0, 0) is still air. |

## Fire and flow

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `natural_grid` | Natural fire grid | `choice area shared` | no | How finely a natural area's fire and heat burn. `area`, unless set: a bigger area burns in coarser detail. `shared`: an area of any size burns in the same one-metre detail; its liquid and crust still spread more coarsely in a bigger area. An area keeps the grid it started with until it is removed. |
| `natural_area` | Fire and flow area | `bool` | no | Makes this object an area where fire can spread and hot liquid such as lava can flow, lined up with the world's axes; a bigger area spreads them more coarsely, though not its fire where the world's `natural_grid` is `shared`, and a world holds at most eight. Its size is fixed once play starts, and a reset brings back what it started with. False unless set. |
| `natural_size` | Fire and flow area size | `vector3 0.1 10000.0` | no | Full world-space width, height and depth in metres, (16, 8, 16) normally. Damage and flow stay inside these declared bounds. |
| `natural_fuel` | Fuel to burn | `number 0.0 1000000.0` | no | Fuel units on a marked object, or in each cell of a declared area. Zero by default; only this explicitly supplied fuel burns. |
| `natural_heat` | Starting heat | `number 0.0 1000000.0` | no | Initial cell heat from 0 to 1000000, zero normally. Ignition requires 1000; liquid crust forms below 500. |
| `natural_liquid` | Starting liquid | `number 0.0 1000.0` | no | Initial liquid depth in metres in each area cell, zero normally. Mass is conserved as liquid flows downhill and cools into crust. |
| `natural_cooling` | Cooling | `number 0.0 10000.0` | no | Heat each cell loses every tick, 8 normally. Zero keeps a liquid cold or hot without cooling. |
| `natural_heat_damage` | Hurt by heat | `number 0.0 999.0` | no | Health points a second this object loses while the cell of an area it is in is hot. Zero unless set; the object needs a `health` state with a `points` field. |
| `natural_break` | Breaks from fire or shaking | `bool` | no | Allow this marked breakable object to fracture from fire, shaking or a lightning strike inside a declared area. False normally. |
| `natural_push` | Pushed by shaking or lightning | `bool` | no | Allow this marked loose object to receive declared-area shaking or lightning impulses. Players and character movers remain excluded. False normally. |
| `natural_look` | Fire look | `choice flat particles` | no | On the world: how the fire of its natural areas is drawn. flat, the default, draws cut-out flames, one haze of smoke and one light in the middle of each fire; particles draws rising flames, smoke and glowing embers wherever the ground burns, up to eight flickering lights that follow the fire, and scorch marks with soft uneven edges. particles suits every style, since particle_edges on the area draws its flames soft, hard or in steps, and costs more where a lot burns, so measure a big fire. The game plays exactly the same either way. For fire of the game's own look, fire_emitter, smoke_emitter and ember_emitter draw an area's fire with the game's own particle recipes. |
| `fire_emitter` | Fire's flames | `particle_emitter` | no | On an object with natural_area, in a world whose natural_look is particles: a particle emitter recipe to draw its flames with in place of the engine's own. Each burning patch, up to 32 in an area, gives it off from the ground that burns. It is used as written: its rate does not follow how much of the patch burns. |
| `smoke_emitter` | Fire's smoke | `particle_emitter` | no | On an object with natural_area, in a world whose natural_look is particles: a particle emitter recipe to draw its fire's smoke with in place of the engine's own, given off by each burning patch. It is used as written. |
| `ember_emitter` | Fire's embers | `particle_emitter` | no | On an object with natural_area, in a world whose natural_look is particles: a particle emitter recipe to draw its fire's embers and sparks with in place of the engine's own, given off by each burning patch. It is used as written. |
| `fire_colour` | Fire colour | `colour` | no | On an object with natural_area, in a world whose natural_look is particles: the colour its flames start in and light the ground with, as Roblox's Fire.Color, for green witch fire or blue gas flames. #ec8b46 when only fire_secondary_colour is set; with neither set, flames go from yellow through orange to dark red. A fire_emitter keeps its own colours. |
| `fire_secondary_colour` | Fire's second colour | `colour` | no | On an object with natural_area, in a world whose natural_look is particles: the colour its flames turn to as they rise, as Roblox's Fire.SecondaryColor, before they darken and go out. #8b5037 when only fire_colour is set. A fire_emitter keeps its own colours. |

## Particle wind

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `particle_wind` | Particles follow local wind | `bool` | yes | Let visual particles follow the shared gusts and the wind round things. False keeps them on simple steady paths. |

## Smoke volumes

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `volume_density` | Local volume density | `number 0.0 100.0` | yes | Density of an authored smoke or ash volume inside object bounds. Zero draws none. |
| `volume_colour` | Local volume colour | `colour` | yes | Authored smoke or ash scattering colour. Neutral grey normally. |
| `volume_emission` | Local volume emission | `vector3 0.0 100.0` | yes | Linear RGB light emitted by the local volume, (0, 0, 0) normally. |
| `volume_noise` | Local volume detail | `number 0.0 1.0` | yes | Visual density variation from 0 to 1. |
| `volume_scale` | Local volume detail size | `number 0.01 100.0` | yes | Noise wavelength in metres, 1 normally. |
| `volume_rise` | Local volume rise | `number -200.0 200.0` | yes | Additional visual vertical drift in metres per second, zero normally. |

## Wind turbulence

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `wind_turbulence` | Broad wind variation | `number 0.0 200.0` | no | Bounded shared wind variation in metres per second; zero disables it. The same variation affects loose bodies and graphics. |
| `wind_turbulence_scale` | Broad wind variation size | `number 0.1 100000.0` | no | Spatial wavelength in metres, 20 normally. |
| `wind_turbulence_ticks` | Broad wind variation period | `int 2 1000000` | no | Simulation ticks per wind variation cycle, 240 normally. |
| `wind_turbulence_period` | Broad wind variation period in seconds | `number 0.01 10000.0` | no | Seconds per wind variation cycle. Unset, wind_turbulence_ticks decides (240 game steps normally, 4 seconds at 60 steps a second). Set this or wind_turbulence_ticks, not both: if both are set, this one is used. |

## Smoke ash and heat

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `volume_ash` | Local visual ash | `number 0.0 1.0` | yes | Cosmetic ash deposition on upward surfaces inside the authored volume, from 0 to 1. Zero normally; never changes gameplay. |
| `volume_heat` | Local visual heat | `number 0.0 1.0` | yes | Heat shimmer strength from 0 to 1 inside the authored volume, zero normally. Never changes gameplay. |

## Wind gusts and sway

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `wind_gust` | Travelling gust strength | `number 0.0 200.0` | no | Additional metres per second in travelling bands, 0 for none. The same large gusts move graphics and enabled loose bodies; players stay excluded. |
| `wind_gust_direction` | Gust travel direction | `vector3 -200.0 200.0` | no | World-space direction of travelling gusts, (1, 0, 0) normally; must be nonzero when gusts are enabled. |
| `wind_gust_length` | Gust band spacing | `number 0.1 100000.0` | no | Metres between travelling gust bands, 40 normally. |
| `wind_gust_ticks` | Gust travel period | `int 2 1000000` | no | Simulation ticks for a gust to travel one band spacing, 120 normally. |
| `wind_gust_period` | Gust travel period in seconds | `number 0.01 10000.0` | no | Seconds for a gust to travel one band spacing. Unset, wind_gust_ticks decides (120 game steps normally, 2 seconds at 60 steps a second). Set this or wind_gust_ticks, not both: if both are set, this one is used. |
| `wind_sway` | Plant wind response | `number 0.0 0.1` | no | World metres of visual bend per metre-per-second wind, 0 for rigid objects. Follows the same wind as loose bodies, and its shadows and motion blur bend with it too. |
| `wind_root` | Plant bend root | `number -100000.0 100000.0` | no | Local-space height of the pinned root; vertices below it do not bend. Left out, the lowest point of the object's model (0 without one). |
| `wind_height` | Plant bending height | `number 0.001 100000.0` | no | Local-space height over which bending rises from zero to full. Left out, the height of the object's model (1 without one). |
| `wind_flutter` | Fine visual flutter | `number 0.0 1.0` | no | Extra bounded fine flutter in world metres, 0 normally. It affects only the picture, never gameplay. |
| `wind_spring` | Springs in the gusts | `number 0.0 1.0` | no | How springy a swaying plant is in passing gusts, 0 normally to 1: it bends into each gust late, swings past upright and settles, the taller the slower, as grass whose cover_look sets the same spring does, so a gust crossing a field moves the trees and bushes in it alike. It shows only with wind_sway and a gust (wind_gust on the world). Scenery copies and far stand-ins take it from their object. It affects only the picture, never gameplay. |
| `clear_camera` | Makes way for the camera | `number 0.0 1.0` | no | How far a plant makes way for a camera down among it, 0 normally to 1: while the camera is down among it, its parts near the lens lean away from it about their root, as stalks do, so a bush, fern, reed or low branch a third-person camera is pushed into shows the player rather than leaves against the lens. Scenery copies take it from their object. It affects only the picture, never gameplay, collisions or picking; set it on plants made of many leaves, fronds or cards, whose wind_root and wind_height cover the part that may move, with or without wind, not on one closed shape, which only stretches, nor on trunks, walls or props. |

## Wind on objects

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `wind_physics` | Wind pushes loose objects | `bool` | no | On the world: apply wind to loose dynamic bodies. New Studio 3D games set this true; absent or false leaves them still. Players and character movers are excluded. |
| `wind_catch` | Wind catch | `number 0.0 1000.0` | yes | Relative drag area for a loose dynamic body: 1 normally, 0 ignores wind, larger values catch more air. A soft object (soft) catches it over its own surface instead: a cloth or a balloon by each part of its skin facing the wind, as a flag or a sail does, and a rope across its length. Requires wind_physics on the world. |
| `wind_source` | Local wind source | `choice none directional radial vortex thermal` | yes | An ordinary object can blow a directional current, a radial blast, a lifting vortex or a thermal from its live position. A thermal is a column of rising air standing on the object, reaching wind_radius from its middle (30 m unless set, so 60 m across) and wind_column tall, lifting by its wind_lift in the middle and fading to nothing at its edge and its top: gliders, planes and loose bodies rise in it, with wind_physics on the world. None by default; at most 32 sources take part at once, the same ones on every player's machine. |
| `wind_radius` | Local wind reach | `number 0.01 100000.0` | yes | Metres from a local source, fading smoothly to zero at the boundary; 10 normally, and 30 on a thermal, measured out from its column's middle, so a thermal is twice it across. |
| `wind_velocity` | Local wind velocity | `vector3 -200.0 200.0` | yes | Directional source velocity in world metres per second, zero normally. Its total speed must be at most 200. |
| `wind_speed` | Radial wind speed | `number -200.0 200.0` | yes | Radial source speed in metres per second: positive blows out, negative pulls in; zero normally. |
| `wind_spin` | Whirlwind spin | `number -200.0 200.0` | yes | Vortex tangential speed in metres per second; negative reverses spin, zero normally. |
| `wind_inflow` | Whirlwind inward pull | `number 0.0 200.0` | yes | Vortex inward speed in metres per second, zero normally. |
| `wind_lift` | Whirlwind or thermal lift | `number -200.0 200.0` | yes | Vortex or thermal upward speed in metres per second; negative blows downward. Zero normally on a vortex and 4 on a thermal, a strong summer thermal's; 8 or more lifts a glider fast. |
| `wind_column` | Thermal column height | `number 0.1 100000.0` | yes | How tall a thermal's column of rising air stands above the object, in metres: its lift fades out over the top fifth. 300 normally. |
| `wind_core` | Whirlwind core radius | `number 0.01 100000.0` | yes | Radius in metres within which rotation stays finite; 1 normally, and no larger than wind_radius. |

## Weather

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `rain` | Rain | `number 0.0 1.0` | `game.set_lighting`, `Lighting.Rain` | How hard it rains, from 0 (dry) to 1 (a downpour): surfaces open to the sky turn wet, darker and shinier, and from about 0.5 puddles gather on flat ground. Anything under a roof or a tree stays dry, except in browsers that draw with WebGL2, where whatever faces up gets wet. It changes surfaces only: falling drops are not drawn. |
| `snow` | Snow | `number 0.0 1.0` | `game.set_lighting`, `Lighting.Snow` | How snowy it is, from 0 (none) to 1 (deep snow): snow lies on surfaces that face up and are open to the sky, in patches at first and over all of them at 1. Steep sides and anything under a roof stay clear, except that in browsers that draw with WebGL2 snow lies on whatever faces up. With a snowline (snow_from and snow_full) it lies only above the line, fully above snow_full from 0.5, and from 0.5 to 1 the whole line comes down, until at 1 snow lies fully from snow_from. Terrain painted Snow takes it all wherever it is. It changes surfaces only: falling flakes are not drawn. |
| `snow_from` | Snow from height | `number -100000.0 100000.0` | yes | The height in metres where the world's snow starts to lie, with snow_full above it: below it the ground stays clear, between the two the snow thins along a ragged edge, and above snow_full it lies fully, white from a snow of 0.5. Set alone, snow_full is 50 m above it. Unset with snow_full unset too, snow lies at every height. |
| `snow_full` | Snow full height | `number -100000.0 100000.0` | yes | The height in metres where the world's snow lies at full strength, above snow_from. Set both to give the world a snowline: white peaks over clear valleys. Set alone, snow_from is 50 m below it. |
| `snow_steepest` | Snow steepest slope | `number 5.0 85.0` | yes | The steepest slope in degrees the world's snow holds on, 5 to 85: steeper sides such as cliffs keep their rock while ledges turn white, the way painted ground's flatter_than works. Unset, snow fades out between about 37 and 70 degrees. |
| `snow_kept_off` | Snow kept off ground | `text 200` | yes | Terrain ground types the world's snow mostly stays off, by the terrain's material names separated by commas, such as "Asphalt, Pavement, Cobblestone" for roads and paths that are cleared or trodden: a quarter as much snow lies on them. None unless set. |
| `weather_soak_time` | Soak time | `number 0.0 86400.0` | no | Seconds of full rain for dry ground to become fully wet; lighter rain wets it only as far as it rains, so a rain of 0.5 stops at half wet. With weather_dry_time it makes a shower that wets the road, stops, and lets it dry: the game keeps how wet the ground is, tyres grip by it and it is drawn as wet as it is, while falling rain and its rings on puddles follow the rain itself. Unset or 0, the ground is as wet as it rains at once. 60 is a downpour on bare road; 600 is ground that soaks slowly. On the world. |
| `weather_dry_time` | Dry time | `number 0.0 86400.0` | no | Seconds for fully wet ground to dry once the rain stops: puddles shrink, then the ground turns lighter and duller, and tyres get their grip back. Unset or 0, it dries the moment the rain stops. 300 is a warm street, 1800 a cold one. On the world. |
| `snow_build_time` | Snow build time | `number 0.0 86400.0` | no | Seconds of full snow for bare ground to be fully covered; lighter snow covers it only as far as it snows. With snow_melt_time, snow piles up while it falls and stays when it stops, and scripts read how much lies as Lighting.SnowCover. Unset or 0, as much lies as it snows at once. On the world. |
| `snow_melt_time` | Snow melt time | `number 0.0 86400.0` | no | Seconds for a full cover of snow to melt once the snow stops. Unset or 0, it is gone the moment it stops snowing. 1200 is a mild day; 86400, the most, keeps it all but still for a whole game. On the world. |

## Settled

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `ash` | Ash | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much ash lies, from 0 (none) to 1 (everything that faces up): it settles as snow does, on surfaces open to the sky, dark grey and matt unless the settled_ settings say otherwise. Of snow, ash, dust, sand and leaves only the one set highest shows, and a tie goes to the first in that order. It changes surfaces only: nothing falls, and nobody slows down in it. On the world. |
| `dust` | Dust | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much dust lies, from 0 to 1, as ash is written: a thin tan coat for deserted rooms' roofs, dry towns and dirt roads. Only the highest of snow, ash, dust, sand and leaves shows. On the world. |
| `sand` | Drifted sand | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How much blown sand lies, from 0 to 1, as ash is written: warm sand gathered on whatever faces up, for a street the desert is taking back. Only the highest of snow, ash, dust, sand and leaves shows. On the world. |
| `leaves` | Fallen leaves | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How many fallen leaves lie, from 0 to 1, as ash is written: a brown autumn litter over the ground, drawn leaf by leaf with settled_look layer. Only the highest of snow, ash, dust, sand and leaves shows. On the world. |
| `settled_look` | Settled look | `choice flat layer` | yes | How the world's snow, ash, dust, sand or leaves lie: flat, the default, is a plain coat of one colour, in even patches until it covers everything; layer gathers first in hollows, along kerbs and in drifts, with a rounded lip at its edge that shades the ground beside it, a rolling top that wind can ripple, glints that move with the camera, and leaves drawn one by one, and costs a little more on each pixel it covers. A weather_shader draws it any other way. On the world. |
| `settled_colour` | Settled colour | `colour` | yes | The colour of what lies on the ground, whichever of snow, ash, dust, sand and leaves it is; unset, that kind's own: white snow, dark grey ash, tan dust, warm sand, brown leaves. Its opacity is left out. On the world. |
| `settled_roughness` | Settled roughness | `number 0.045 1.0` | yes | How rough what lies on the ground is, from 0.045 (like glass: crusted ice) to 1 (powder); unset, its kind's own: 0.8 for snow, 0.85 leaves, 0.9 sand, 0.95 ash and dust. On the world. |
| `settled_sparkle` | Settled sparkle | `number 0.0 1.0` | yes | How many glints the settled layer holds, from 0 (none) to 1: tiny bright crystals near the camera that come and go as it moves. Unset, its kind's own: 0.6 for snow, 0.15 sand, none for the rest. Only settled_look layer shows them. On the world. |
| `settled_edges` | Settled edges | `choice soft hard steps custom` | yes | How the edge of what lies on the ground is drawn, in the words particle_edges takes: soft (the default) fades it; hard cuts it clean, for pixel-art and flat cartoon looks; steps draws it in three flat bands, for toon looks; custom cuts it with the game's own edge shader, named in edge_shader on the world, soft until it names one. Both looks read it: the edges of flat's patches and of layer's drifts and loose pieces. On the world. |
| `settled_depth` | Settled depth | `number 0.0 1.0` | yes | How deep what lies on the ground looks at its most, in metres, from 0 to 1: the deeper, the rounder the lip at its edge. Unset, its kind's own: 0.15 for snow, 0.05 sand, 0.04 leaves, 0.03 ash, 0.01 dust. It is drawn, not built: the ground isn't lifted, and nothing sinks in. Only settled_look layer reads it. On the world. |
| `settled_ripples` | Settled ripples | `number 0.0 1.0` | yes | How strongly wind has rippled the top of what lies on the ground, from 0 (smooth) to 1, in fine lines a hand's width apart from close to, and broad ones further off, wider apart the deeper it is. Unset, its kind's own: 0.8 for sand, 0.15 snow, none for the rest. Only settled_look layer shows them. On the world. |
| `settled_piece_size` | Settled piece size | `number 0.0 1.0` | yes | How long each loose piece of what lies on the ground is, in metres, from 0 (too fine to see pieces, as snow and sand are) to 1: every piece is a pointed oval of its own shade, turned its own way, over a darker litter of those below, thinning out to single ones at the edge. With settled_colour it makes petals, paper or wood chips as well as leaves. Unset, its kind's own: 0.09 for leaves, 0 for the rest. Only settled_look layer shows them. On the world. |
| `shelter_softness` | Shelter softness | `number 0.0 1.0` | yes | How softly rain, snow and whatever else settles thin out round what a tree or a roof keeps clear, from 0, the default (a hard edge straight below it), to 1 (as wind blows them in: a wide soft edge under a tall crown, a narrow one under a low roof). Set it to 1 in a wood or a street with trees. The walls under a roof don't stop it, so leave it at 0 where players go indoors, or the floor just inside the walls gets wet too. On the world. |

## Rain rings

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `rain_rings` | Rain rings | `number 0.0 2.0` | yes | From 0 to 2: how many raindrops leave a ring on puddles and water as it rains, as a share of the rain: 1, the default, as many as the rain is hard; 2 twice as many; 0 none, for still water in the rain. It needs rain to show. On the world. |
| `rain_ring_size` | Rain ring size | `number 0.25 4.0` | yes | From 0.25 to 4: how wide the rain's rings on puddles and water spread and how thick they are, times their own size: 1, the default, is real rain's, spreading about 40 cm from where each drop lands; 3 big slow cartoon rings; 0.5 fine drizzle. Bigger rings are fewer, and each takes longer to spread. On the world. |
| `rain_ring_bend` | Rain ring bend | `number 0.0 2.0` | yes | From 0 to 2: how much the rain's rings bend what puddles and water reflect, as real ripples do: 1, the default, is real water; 0 none, for rings drawn only as lines; 2 twice as strong. On the world. |
| `rain_ring_lines` | Rain ring lines | `number 0.0 1.0` | yes | From 0 to 1: how strongly each of the rain's rings is drawn as a line of rain_ring_colour on puddles and water, as cartoons and pixel art draw them: 0, the default, draws none and leaves only the bending; 1 solid lines. Lit as the water's foam is. On the world. |
| `rain_ring_colour` | Rain ring colour | `colour` | yes | The colour of the rain's rings' lines (rain_ring_lines), white by default. Its opacity is left out. On the world. |
| `rain_ring_edges` | Rain ring edges | `choice soft hard steps custom` | yes | How the edges of the rain's rings' lines are drawn, in the words particle_edges takes: soft (the default) fades them; hard cuts them clean, for cartoon and pixel-art looks; steps draws them in three flat bands, for toon looks; custom cuts them with the game's own edge shader, named in edge_shader on the world; soft until it names one. Needs rain_ring_lines above 0 to show. On the world. |

## Air density

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `air_density` | Air density | `number 0.0 100.0` | no | How dense the air is at height 0, in kilograms a cubic metre: 1.225 unless set, as at sea level on Earth. Aircraft fly in it, and it thins with height as Earth's does, to about half at 6,700 metres, so they climb only so high. Lower it for a high mountain world or another planet's thin air. On the world. |

## Puddles

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `puddles` | Puddle placement | `choice noise hollows` | yes | Where the puddles lie once it rains hard enough for them (rain from about 0.5): noise, the default, scatters them over any flat ground; hollows gathers them where the ground really dips: potholes, ruts, ditches, dug ground, sagging paving and along the foot of kerbs, with only a few on ground that is flat, and none on a road's crown. They fill as the rain grows, the deepest dips first. How much of a puddle each surface takes is its material's puddles, from 0 to 1. hollows needs the full look; elsewhere it draws as noise. A weather_shader may put them anywhere else. On the world. |

## Wet ground

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `wet_darkness` | Wet darkness | `number 0.0 1.0` | yes | How much of its colour a soaked porous surface (stone, soil, brick, cloth) loses, from 0 to 1: 0.7, the default, is real wet ground; 0.3 suits bright cartoon streets; 0 leaves the colour alone and only the shine shows. Metal, glass and polished surfaces hold no water, so they darken little. On the world. |
| `wet_shine` | Wet shine | `number 0.0 1.0` | yes | How much smoother rain makes what it wets, from 0 to 1: 0.5, the default, halves the roughness, as a real film of water does; 1 makes soaked ground a mirror; 0 keeps every surface as matt as it is dry. On the world. |
| `puddle_amount` | Puddle amount | `number 0.0 2.0` | yes | How much ground puddles cover at the same rain, from 0 to 2: 1, the default, is the engine's own share (about a third of flat ground in a downpour, or the ground's dips with puddles hollows); 0 none, so the ground is wet without standing water; 2 twice as eager, for a flooded yard. They still need rain above about 0.5. On the world. |
| `puddle_size` | Puddle size | `number 0.1 20.0` | yes | How wide each scattered puddle is, times its own size (about a metre across), from 0.1 to 20: 0.4 many small ones, 4 a few wide pools. Together they cover the same ground. Puddles in hollows keep the size of the dip; this widens only the few on flat ground. On the world. |
| `puddle_edges` | Puddle edges | `choice soft hard steps custom` | yes | How the puddles' edges are drawn, in the words particle_edges takes: soft (the default) fades them; hard cuts them clean, for pixel-art and flat cartoon looks; steps draws them in three flat bands, for toon looks; custom cuts them with the game's own edge shader, named in edge_shader on the world, soft until it names one. On the world. |
| `puddle_colour` | Puddle colour | `colour` | yes | What the water in the puddles is tinted: mud, oil, blood, slime, toxic green. Unset, clear water that shows the ground. puddle_clearness says how much of the ground still shows through it. Its opacity is left out. On the world. |
| `puddle_clearness` | Puddle clearness | `number 0.0 1.0` | yes | How clearly the ground shows through the puddles' colour, from 0 to 1: 0 hides the ground, as thick mud, paint or blood does; 0.3, the default once puddle_colour is set, is cloudy water; 0.8 a faint tint; 1 clear water, whose colour doesn't show. It needs puddle_colour. On the world. |
| `puddle_darkness` | Puddle darkness | `number 0.0 1.0` | yes | How much a puddle darkens the wet ground under it, from 0 to 1: 0.4, the default, is real water a few centimetres deep; 0 leaves the ground as bright as round the puddle, 0.8 makes deep dark pools. On the world. |

## Puddle reflections

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `puddle_reflections` | Puddle reflections | `bool` | no | On the world: whether wet ground and puddles mirror what stands in and behind them (cars, signs, walls, lamps) where screen reflections are on, as well as the sky. On unless set; off saves the time that mirroring takes. |

## Precipitation

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `rain_drops` | Falling rain | `bool` | no | On the world: whether rain falls round the camera by itself while rain is above 0, with splashes, kept off what is under a roof. On unless set; off keeps the wet ground and puddles and lets nothing fall. A game with its own camera-following emitter keeps that one instead. |
| `snow_flakes` | Falling snow | `bool` | no | On the world: whether snow falls round the camera by itself while snow is above 0, kept off what is under a roof. On unless set; off keeps the white ground and lets nothing fall. A game with its own camera-following emitter keeps that one instead. |
| `rain_emitter` | Rain's particles | `particle_emitter` | no | On the world: a particle emitter recipe to fall as rain in place of the engine's own, in the same box round the camera. It is used as written: its rate does not follow the rain number. |
| `rain_splash_emitter` | Rain's splashes | `particle_emitter` | no | On the world: a particle emitter recipe for the splashes rain starts on open ground and roofs, in place of the engine's own, in the same box round the camera. It is used as written: its rate does not follow the rain number. |
| `snow_emitter` | Snow's particles | `particle_emitter` | no | On the world: a particle emitter recipe to fall as snow in place of the engine's own, in the same box round the camera. It is used as written: its rate does not follow the snow number. |

## Fog

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `fog_colour` | Fog colour | `colour` | `game.set_lighting`, `game.tween_lighting` | The colour fog fades things into, lit as brightly as the sky; set it for stylised fog. Left out, fog under the real sky is lit as a real mist is, by the sun at its angle and by the whole sky, so it glows warm towards a low sun and stays cool away from it; under a painted sky it takes the horizon's colour. Either way it meets the sky without a seam. |
| `fog_near` | Fog starts at | `number 0.0 1000000.0` | `game.set_lighting`, `game.tween_lighting` | Where fog starts, in metres from the camera (three.js Fog's near). Setting this or fog_far turns on fog that thickens evenly until fog_far; 1 metre when only fog_far is set. |
| `fog_far` | Fog is solid at | `number 0.01 1000000.0` | `game.set_lighting`, `game.tween_lighting` | Where fog hides everything, in metres from the camera (three.js Fog's far). Thick near fog without height fog saves time, as what it hides isn't drawn; 1,000 metres when only fog_near is set. Unless fog_sky_affect is lower, fog also covers the sky: at the horizon as thickly as something at the camera's far, so the world's edge never shows, and thinning above it, so a hazy day keeps blue sky overhead. |
| `fog_density` | Fog thickness | `number 0.0 1.0` | `game.set_lighting`, `game.tween_lighting` | How thick fog is (three.js FogExp2's density): fog of density d hides nearly everything 1.7 / d metres away, so 0.0002 is a faint mist that hides things about 9 km off, 0.0005 a mist that softens the far side of a 1 km valley, 0.002 hides things past about 900 m and 0.02 is a thick morning fog that hides them past 90 m. Far hills fading into a hazy sky are the real sky's haze (turbidity, mie_coefficient), not fog. Above 0 it is used instead of fog_near and fog_far, and fog thickens smoothly with distance. Unless fog_sky_affect is lower (three.js's fog leaves the sky clear, which is 0), fog covers the sky too: at the horizon as thickly as something at the camera's far, so the world's edge never shows, and thinning above it, so a hazy day keeps blue sky overhead. |
| `fog_height` | Fog height | `number -100000.0 100000.0` | `game.set_lighting`, `game.tween_lighting` | With fog_height_density, the height in metres below which fog is at full thickness, as in Godot (fog_height). Fog thins above it, so it lies in valleys. |
| `fog_height_density` | Fog thins with height | `number 0.0 10.0` | `game.set_lighting`, `game.tween_lighting` | How quickly fog thins above fog_height, as in Godot (fog_height_density): 0 keeps it the same at every height, 0.1 halves it about every 7 metres, 1 keeps it a low layer. |
| `volumetric_fog_anisotropy` | Fog glow towards the sun | `number -0.9 0.9` | yes | How much brighter fog looks towards the sun, as in Godot (volumetric_fog_anisotropy): 0 is even all round, 0.2 a soft glow, 0.8 a bright halo round the sun. Negative values glow away from it. |

## Styled fog

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `fog_bands` | Fog steps | `int 0 16` | yes | How many flat bands fog is drawn in: 0, the default, fades it smoothly with distance; 3 to 6 draw it in flat steps, nearest things clear and each band further off thicker, as cartoon, low-poly and retro games layer their distance, following fog_height too, so low valleys step into the fog before hilltops. Things past where the fog is solid are hidden either way. |
| `fog_far_colour` | Fog far colour | `colour` | yes | The colour of the thickest fog, lit as brightly as the sky: fog runs from fog_colour (or the colour it is lit to when that is unset) where it is thin to this where it hides everything, so a near haze can be pale and the far distance deep blue or sunset purple. Unset, fog is one colour. |
| `fog_sky_affect` | Fog on the sky | `number 0.0 1.0` | yes | On the world: how much of the fog covers the sky, as in Godot (fog_sky_affect): 1, the default, fogs it as thickly as the world's far edge, so the two meet without a seam; 0 leaves a painted sky, a sky picture or a sky shader clear, as three.js draws a background. Below 1, things past where the fog is solid are drawn too, in the fog's colour against the clear sky, which costs some of the time fog saves. |
| `volumetric_fog` | Light shafts in fog | `bool` | no | Whether fog is lit by the light that reaches each part of it (as Godot's volumetric_fog_enabled), so sunlight through trees or a window shows as shafts, fog in shadow stays dark and lamps glow with a halo at night. How thick the fog is stays the same either way. On unless set to false; set false for flat, evenly lit fog, as stylised and retro looks often want. The High and Medium tiers draw it on a computer; Low and the browser draw flat fog, and so does an orthographic camera or pixel mode. |
