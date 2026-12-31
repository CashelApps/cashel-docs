---
title: "Lighting"
description: "The world's look while the game plays, as Roblox's: game:GetService(\"Lighting\") or game.Lighting, with the screen effects on it."
part: "scripting"
slug: "scripting/familiar-object-names/lighting"
order: 63
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lighting

The world's look while the game plays, as Roblox's: `game:GetService("Lighting")` or `game.Lighting`, with the screen effects on it. Each setting starts as the world sets it in the Game document and is the game's own once a script sets or tweens it: saved, rolled back and carried to every player. `TweenService` tweens any of them; only rules hear such a tween's `Completed`, as the lighting belongs to no object.

- `.ClockTime` (number, settable): The hour of the day, from 0 to just under 24, which places the sun, moon and stars: 14 unless the world sets `clock_time`. A set hour wraps round, so 25 is 1 in the morning. With the world's `day_length` the clock moves on as the game plays, from the hour last set; without one it stands. Creatures that keep day or night hours follow it.
- `.TimeOfDay` (string, settable): `ClockTime` as text, `"14:30:00"`.
- `:GetMinutesAfterMidnight()`: `ClockTime` in minutes.
- `:SetMinutesAfterMidnight(minutes: number)`: Sets `ClockTime` in minutes.
- `.FogStart` (number, settable): Where fog starts, metres from the camera, from 0 to 1,000,000: the world's `fog_near`, else 0.
- `.FogEnd` (number, settable): Where fog hides everything, metres from the camera, from 0.01 to 1,000,000: the world's `fog_far`, else 100,000, which is no fog to speak of.
- `.FogDensity` (number, settable): Smooth fog's thickness, from 0 to 1, the engine's own: above 0 it wins over `FogStart` and `FogEnd`. The world's `fog_density`, else 0.
- `.FogColor` (Color3, settable): The colour fog fades things into: the world's `fog_colour`. A world without one reads light grey, but its fog takes the sky's colour at the horizon until a script sets this.
- `.Rain` (number, settable): How hard it rains, from 0 (dry) to 1 (a downpour): wet surfaces and puddles; falling drops aren't drawn. The world's `rain`, else 0.
- `.Snow` (number, settable): How snowy it is, from 0 to 1 (deep snow on everything facing up). The world's `snow`, else 0.
- `.Ash` (number, settable): How much ash lies, from 0 to 1. The world's `ash`, else 0. Of `Snow`, `Ash`, `Dust`, `Sand` and `Leaves` only the highest shows, and a tie goes to the first in that order; the world's `settled_look` and the other `settled_` settings style it.
- `.Dust` (number, settable): How much dust lies, from 0 to 1. The world's `dust`, else 0.
- `.Sand` (number, settable): How much blown sand lies, from 0 to 1. The world's `sand`, else 0.
- `.Leaves` (number, settable): How many fallen leaves lie, from 0 to 1. The world's `leaves`, else 0.
- `.GroundWetness` (number, settable): How wet the ground is for cars' tyres, from 0 to 1: the world's `ground_wetness`, else as wet as its `rain`, or as the rain has soaked it when the world sets `weather_soak_time` or `weather_dry_time`. A game that keeps a `ground` state with a `wetness` field grips by that until a script sets this, which then wins over it. Set it with `Rain` so a storm makes roads slippery.
- `.SnowCover` (number, settable): How much of the full snow lies on the ground, from 0 to 1: the game's lying snow when the world sets `snow_build_time` or `snow_melt_time`, else as much as it snows (`Snow`). Setting or tweening it holds the snow there until `game.clear_lighting("snow_cover")` gives it back to the weather, so make snow fall with `Snow`.
- `.CloudCover` (number, settable): How much of the sky clouds cover, from 0 to 1: the world's `cloud_coverage`, else 0.4 on the real sky and none on a painted sky or picture.
- `.CloudDensity` (number, settable): How thick the clouds are, from 0 to 1: the world's `cloud_density`, else 0.4.
- `.CloudElevation` (number, settable): Cloud height from 0 low to 1 high; 0.5 unless the world sets it.
- `.CloudSheets` (number, settable): Share of clouds that are flat sheets, 0 to 1.
- `.CloudTowers` (number, settable): Share of clouds that are storm towers, 0 to 1.
- `.CirrusCoverage` (number, settable): Coverage of high cirrus, 0 to 1.
- `.GeographicLatitude` (number, settable): Latitude in degrees north, from -90 to 90.
- `.SkyTop` (Color3, settable): The world sky setting `sky_top` while the game plays.
- `.SkyHorizon` (Color3, settable): The world sky setting `sky_horizon` while the game plays.
- `.SkyNits` (number, settable): The world sky setting `sky_nits` while the game plays.
- `.EnvironmentIntensity` (number, settable): How strongly the sky lights things, 0 to 10; 1 unless the world sets `environment_intensity`.
- `.Turbidity` (number, settable): The world sky setting `turbidity` while the game plays.
- `.Rayleigh` (number, settable): The world sky setting `rayleigh` while the game plays.
- `.MieCoefficient` (number, settable): The world sky setting `mie_coefficient` while the game plays.
- `.MieDirectionalG` (number, settable): The world sky setting `mie_directional_g` while the game plays.
- `.RayleighColor` (Color3, settable): The world sky setting `rayleigh_colour` while the game plays.
- `.HazeColor` (Color3, settable): The world sky setting `haze_colour` while the game plays.
- `.HazeAbsorption` (number, settable): The world sky setting `haze_absorption` while the game plays.
- `.AbsorptionColor` (Color3, settable): The world sky setting `absorption_colour` while the game plays.
- `.PlanetRadius` (number, settable): The world sky setting `planet_radius` while the game plays.
- `.AirHeight` (number, settable): The world sky setting `air_height` while the game plays.
- `.GroundAlbedo` (number, settable): The world sky setting `ground_albedo` while the game plays.
- `.SkyLuminance` (number, settable): The world sky setting `sky_luminance` while the game plays.
- `.SunElevation` (number, settable): The world sky setting `sun_elevation` while the game plays.
- `.SunAzimuth` (number, settable): The world sky setting `sun_azimuth` while the game plays.
- `.StarCount` (number, settable): The world sky setting `star_count` while the game plays.
- `.MoonAngularSize` (number, settable): The world sky setting `moon_angular_size` while the game plays.
- `.MoonPhase` (number, settable): The world sky setting `moon_phase` while the game plays.
- `.StarBrightness` (number, settable): The world sky setting `star_brightness` while the game plays.
- `.StarExposure` (number, settable): The exposure of the stars and the Milky Way, from -6 to 20 EV100. Set it or tween it. Start a tween by setting the starting EV when the world leaves it unset: the script reads 0 by default while the stars take the camera's own exposure. `game.clear_lighting("star_exposure")` gives it back to the world and its day clip.
- `.StarsAllRound` (boolean, settable): Whether the stars and the Milky Way extend below the horizon. `game.clear_lighting("stars_all_round")` gives it back to the world and its day clip.
- `.StarColor` (Color3, settable): The world sky setting `star_colour` while the game plays.
- `.MilkyWay` (number, settable): The world sky setting `milky_way` while the game plays.
- `.MilkyWayTilt` (number, settable): The world sky setting `milky_way_tilt` while the game plays.
- `.MilkyWayColor` (Color3, settable): The world sky setting `milky_way_colour` while the game plays.
- `.MoonMarkings` (number, settable): The world sky setting `moon_markings` while the game plays.
- `.MoonElevation` (number, settable): The world sky setting `moon_elevation` while the game plays.
- `.MoonAzimuth` (number, settable): The world sky setting `moon_azimuth` while the game plays.
- `.MoonTilt` (number, settable): The world sky setting `moon_tilt` while the game plays.
- `.StarTwinkle` (number, settable): The world sky setting `star_twinkle` while the game plays.
- `.ShowSunDisc` (boolean, settable): Whether the sun disc is visible.
- `.DayLength` (number, settable): The minutes of play a whole day and night take, 0 to 1440, 0 standing the clock still: the world's `day_length` until set. Changing it (or tweening it) carries the clock and the moons' months on from where they are, so neither jumps.
- `.CirrusSpeed` (number, settable): How many times as fast as the wind the cirrus drifts, 0 to 20; 3 unless the world sets `cirrus_speed`. The streaks speed up or slow down from where they are.
- `.MoonColor` (Color3, settable): The world's moon's colour, at the moon's usual brightness: the world sets `moon_colour`.
- `.SkyBands` (number, settable): How many hard steps the sky, its clouds and fog are drawn in, 0 to 16, 0 smooth (`sky_bands`).
- `.SkyBandSoftness` (number, settable): How soft the edges between `SkyBands` are, 0 hard to 1 (`sky_band_softness`).
- `.SkySaturation` (number, settable): How colourful the sky is, 0 grey to 4; 1 as it is (`sky_saturation`).
- `.SkyHueShift` (number, settable): Degrees the sky's colours turn round the colour wheel, -180 to 180 (`sky_hue_shift`).
- `.SkyTint` (Color3, settable): A colour the styled sky is multiplied by (`sky_tint`).
- `.SkyRampLow` (Color3, settable): The sky ramp's low colour (`sky_ramp_low`): setting any ramp colour draws the sky through a ramp of them, the ends left the world's ramp's own.
- `.SkyRampMiddle` (Color3, settable): The sky ramp's middle colour (`sky_ramp_middle`).
- `.SkyRampHigh` (Color3, settable): The sky ramp's high colour (`sky_ramp_high`).
- `.FogHeight` (number, settable): The height in metres below which fog is at full thickness (`fog_height`).
- `.FogHeightDensity` (number, settable): How quickly fog thins above `FogHeight`, 0 to 10 (`fog_height_density`).
- `.CloudColor` (Color3, settable): The clouds' colour: the world's `cloud_colour`, else white.
- `.ExposureCompensation` (number, settable): Stops brighter (up to 3) or darker (down to -3) the whole picture is, over the camera's own exposure: 0 until set.
- `.Bloom` (BloomEffect): The world's glow while it is on; stops with an error while it is off. `ColorCorrection` and `DepthOfField` find the other screen effects the same way.
- `.ColorCorrection` (ColorCorrectionEffect): The world's colour correction while it is on.
- `.DepthOfField` (DepthOfFieldEffect): The world's lens blur while it is on.
- `.FilmGrain` (number, settable): Moving grain over the picture, as with film, from 0 to 1.
- `.Vignette` (number, settable): How much the corners darken, as with a camera lens, from 0 to 1: tween it up as the player is hurt.
- `.ChromaticAberration` (number, settable): Red and blue edges that grow towards the corners, from 0 to 1: a quick tween makes a hit or an explosion jolt.
- `.LensFlare` (number, settable): Rings and copies of very bright lights across the picture, from 0 to 1. Only on desktop computers with a strong graphics chip.
- `.MotionBlur` (number, settable): How long the camera's shutter stays open, from 0 to 1: 0.5 is film's look, and more suits a boost or a dash. Only on desktop computers.
- `.ToneMapping` (string, settable): The colour curve's name, how light becomes screen colours: `none`, `linear`, `reinhard`, `cineon`, `aces_filmic`, `agx`, `neutral` or `custom`, the shader the world's `tone_mapping_shader` names. It is set, never tweened. Roblox's `ColorGradingEffect` picks from its own list of presets instead.
- `.WhiteBalance` (number, settable): The colour of light that comes out white, in kelvin from 1,700 to 15,000: 6,500 changes nothing, lower is bluer and higher warmer.
- `.Lift` (Vector3, settable): Red, green and blue added to the darkest parts, each from -1 to 1. A `Color3` works too when setting it.
- `.Gamma` (Vector3, settable): Red, green and blue brightness of the mid-tones, each from 0.1 to 10: 1 changes nothing. A `Color3` works too when setting it.
- `.Gain` (Vector3, settable): Red, green and blue multipliers for the brightest parts, each from 0 to 4: 1 changes nothing. A `Color3` works too when setting it.
- `.LutIntensity` (number, settable): How much of the world's colour grading table shows, from 0 to 1. A world with no `lut` picture shows nothing of it.
- `.AmbientOcclusion` (boolean, settable): Whether corners and creases are shaded; it can't be tweened. Only on desktop computers.
- `.AmbientOcclusionIntensity` (number, settable): How dark the shade in creases is, from 0 to 2.
- `.AmbientOcclusionRadius` (number, settable): How far from a corner that shade reaches, from 0.05 to 5 metres.
- `.Antialias` (boolean, settable): Whether edges are smoothed; it can't be tweened. Pixel art never smooths, whatever this says.
- `.Sky` (Sky): The Sky child while it is present on Lighting.
- `.Atmosphere` (Atmosphere): The Atmosphere child while it is present on Lighting.
- `:FindFirstChildOfClass(class: string)`: The world's screen effect, Sky or Atmosphere of this class while present on Lighting, else nil.
- `:FindFirstChildWhichIsA(class: string)`: As `FindFirstChildOfClass`.
- `:FindFirstChild(name: string)`: The world's screen effect, Sky or Atmosphere by its name while present on Lighting, else nil.
- `:WaitForChild(name: string)`: As `FindFirstChild`, stopping with an error when it is off.
- `:GetChildren()`: The screen effects, Sky and Atmosphere on Lighting, in a call.
- `:SetShaderParameter(name: string, value: any)`: Sets a uniform of the screen effects' shaders and of the world's `weather_shader`, as a part's `SetShaderParameter` does; every one of them that declares it takes it, and nil gives it back. `TweenService` tweens `["shader_parameter/<name>"]` on `Lighting`.
- `.Name` (string): `Lighting`.
- `.ClassName` (string): `Lighting`.
