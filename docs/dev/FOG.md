# The cloudlike fog module

A volumetric medium over the valleys, built out of the cumulus pipeline itself: `fog.metal`'s density is `clouds.metal`'s
`cloudDensity` (the weather map's cells with their `core` falloff, the egg-shaped vertical profile, the billow and detail
erosion weighted by how thin the medium is, the edge sharpening with height) moved from the sky's cloud slab to a band
over the valleys. The light is the cloud module's scattering model: multiple-scattering octaves of a forward lobe, the
powder term, the sky's diffuse fill. Its extinction multiplies the scene, so it restricts vision the way clouds do.

That reuse is the point. Two earlier attempts hand-rolled a density that merely resembled cloud (noise eroded by a height
profile) and both read as haze, because the cloud look is not "noise in the air" - it is that specific construction, and in
particular the weather map's cells, which are what give a cloud an EDGE. Noise alone cannot make an edge. The one thing
that had to change is the map's frequency: its cells are ~250 blocks wide, so across a fog band it is a constant; sampled at
8x (`mcopt.shade.fog.weatherScale`) they are ~31 blocks and a valley holds a few distinct banks.

## The two fog systems, and who owns the distance

There are two fog systems in the look, and only one of them can own the distance at a time:

- the **analytic haze** (`ShadeLook`: a Rayleigh-like exponential layer, plus the low **ground mist**): what the look always
  had, and what the module replaces;
- the **march** (this module): a real medium with banks, wisps and its own light.

`ShadeFog.weight()` says how far the module owns the distance, 0..1, and `ShadeLook.pack` scales the analytic haze down by
it. It is 0 whenever the module is not the fog (off, another dimension, the game's own fog in force, no clouds to shape it):
then the analytic haze is exactly as it was before the module existed.

The weight does **not** follow the march's density any more. It used to, so that a low sigma would not snap the analytic
haze off while the march added almost nothing; but that made a thin bank - or a fog burnt off at 9 am - hand the distance
back to a haze nobody had been seeing, so the fog vanished and a veil appeared in its place. Now the module either owns the
distance or it does not.

The one term left is geometric: the march only covers ONE SLAB of air, so it can only fog what it can see. From 100 blocks
above the deck it tints the band below and nothing else, and the far field would be clear; from well below the floor it is
the same. So the ownership fades out as the camera leaves the band (24 blocks above its top, 16 below its floor) and the
analytic haze takes the distance back smoothly rather than in one step. `mcopt.shade.fog.hazeResidual` is the player's share
of both behaviours.

## The band

The band is **world-anchored**: `bandFloor .. bandFloor + bandLid`, the same slab of air for every pixel and every ray, so
fog does not change when you climb and looking up sees the same medium as looking down. The floor sits ON the water
(`SEA`, y 63: the water's top is y 62.9; it was `SEA + 1`, y 64, until that showed as every bank starting a block over
the water and the beaches), not under it: the densest part of every bank is the flat base at the floor, and at `SEA - 4` (y 59) that
base rendered inside the water column, so looking at a river you saw fog filling the water.

There is deliberately no test on the camera's y in the pass. The old ground-anchored band - one stacked on each pixel's
surface - needed one, to stop it filling the water column; a world-anchored slab does not. The march's own clip decides
what a ray crosses: above the band you look down into it, inside it you are in the fog, below it you see the layer overhead.

The per-pixel depth probe survives only as a bounded **2x hollow gain**: a floor sitting below its surroundings gathers up
to twice as much. The daylight gate keeps it out of caves (a cave's sky light at the eye is ~0) while a valley in the open
stays full. It cannot relocate the band.

## The burn-off

`ShadeLook.fogBurn` is the shape: 1 from dusk through the early morning, down to 0 as the sun climbs (gone by 22 degrees
of sun), and back from dusk, so an evening fog forms rather than switching on at sunset. Only the RISING side burns: the sun
is losing its heat on the way down, and a fog that has formed stays. Rain holds it (the ground does not warm) - up to 60 %
of the fog survives.

The module turns it into the medium thinning in the order a real bank goes:

1. the weather map's **coverage** falls first, so the sheet breaks into a few separate wisps and **SHRINKS** rather than
   merely fading - a small patch of fog is still opaque where you look through it, so area goes before density;
2. the **erosion** climbs, so what is left is torn into tongues rather than being a smaller copy of the bank;
3. the **density** is the last thing to go (`smoothstep(0, 0.45, burn)`): still whole at half burn, gone in the final
   quarter.

Multiplying the density by the fall in area as well would thin the banks and shrink them at the same time, and the burn
would read as a fade instead of as banks breaking up.

## The light's scale (2026-12-17)

The medium is lit with `f.sky.light` x pi. `ShadeSky`'s light is the sun's irradiance / pi, the scale the terrain wants
(`direct = sun * ndl`), but the cloud scatter model the fog borrows (four HG octaves, powder, the sky's fill) was tuned on
`CloudParams`' light, `SUN_INTENSITY` x transmittance with no / pi. Fed the ground's light, a sunlit bank came out about
three times too dark: seen from the side the single and multiple scattering give 0.05..0.1 x the light, a white block in
the same sun ~0.8 x, so the fog read as a grey-beige veil, darker than the snow and the clouds overhead, and everything
behind it turned grey instead of white. (Losing the colour behind the fog is right: droplets scatter every wavelength
alike, so through a bank of T 0.07 at 20 blocks the far field is mostly the fog's own light. It was the light's level
that was wrong.)

Measured in one run (`bench-results/20261217-144413-fog-light`, mcopt DEV-26.4, 2940x1912, time 3000, `fog.burnOff=0`,
three poses at the spot toward / across / away from the sun) with temporary live keys for the sun's and the sky's scale:
sun x1 is the grey veil; sun x pi gives white banks with soft grey cores, as bright as the cumulus above; the sky's fill
x2 on top of it changed little (slightly lighter, bluer cores) and was not kept. The ambient's share (`ambBottom.w`) is
still derived from the unscaled light.

## The modes

The DEFAULT is `classic` since the merge of #83 (9e8c9645, "to preserve baseline look & performance"): volumetric
is opt-in on the Fog page, so a bench run needs `-Dmcopt.shade.fog.mode=volumetric` to see this module at all.

`mcopt.shade.fog.mode` is live (the settings screen switches it without a restart - unlike the module's own flag
`mcopt.shade.fog`, which is a startup one because the pass's pipelines are built at setup):

| mode | what runs |
|---|---|
| `volumetric` | the march. The analytic haze stands down (the scene is already fogged by the march's own extinction, and letting both run would put two extinctions on the far field). The ground mist stays: it is the low mist in the valleys, not the haze's distance. |
| `classic` | neither. The analytic haze and the ground mist are the fog, exactly as the look was tuned around. Cheap. |
| `off` | nothing. No shader fog and no ground mist. |

"Classic" is not "the module off": with the module off the analytic haze takes the distance back, which is exactly the
classic look, but the module's own pass would still be encoded. Classic runs neither.

## Regions: not one deck everywhere

Seen from afar every bank had the same shape: one floor and one lid for the whole world, one bank size (the 8x cells,
~31 blocks), one cloud type, and the billows' 120-block tile repeating across the far field. `fogDensity` now reads the
weather map once more, at the cloud's own scale and rotated 34.4 degrees off the 8x grid, and takes three slow fields from
that one sample:

- **r** (~1500-block regions) shifts the coverage by up to +-0.45 x `region`: some country holds a thick fog, some little;
- **b** (~680 blocks) sets the deck's height, 45 % to 100 % of the lid: a thin sheet over one valley, a tall bank over the
  next. Inside the band only, so the march's clip is unchanged. (A first version also lifted a low deck's floor by up to 3
  blocks; dropped, because fog hovering over the water was exactly the complaint below;)
- **a** (~170 blocks, valley-sized) shifts the type by up to +-0.35, picks the patches whose banks are the same cells at 0.41x
  (~75 blocks, `sizeMix`), and offsets the billows' tile by up to 30 blocks (`warp`), so the repeat does not line up from one
  bank to the next.

Each key at 0 gives back the old deck; all three at 0 also skip the extra sample. FogParams grew to 208 bytes (`vary`,
`base2`).

**The base.** Every bank started in the same flat plane about a block over the water and the beaches (seen in game,
2.0.3): the floor was y 64 while the water's top is y 62.9, and the toe was a 1.3-block ramp from it. The floor is now y 63
(`base` 0), and `raggedBase` (0.7) starts the toe 0..2.5 blocks up with the billows' b channel (3D, so the base differs
along its length too) and widens the ramp to up to 3 blocks: some banks sit on the water, some lift off it. Played in game
with the regions on: they looked right; the base was the remaining problem.

Looked at in one run (bench-results/20261216-*-fog-regions-vol, mcopt DEV-26.4, M3, 2940x1912, sunrise, `fog.mode=volumetric`
forced: the bench instance otherwise gets the classic default), old = regions, size mix, warp and ragged base at 0 and
`base` 1, against the defaults. Low over the sea (y 72): the old deck is a slab hovering over the water with a flat underside
and a strip of clear air below it; the new one lies on the water, uneven. From above (y 118): the old banks are a few
round puffs of one size on the water; the new ones are flatter and differ in size, and at `max` they merge into sheets.
The cost is NOT measured: in that run the paired spin phases went 22 / 85 / 149 / 53 / 43 / 36 ms of GPU a frame (other
apps busy, the game paused once, and DRS moved the resolution), so nothing can be read from them. Expected: one more
weather sample per density call (two in the size-mix patches), at half resolution and at most 24 steps. Still to do: the
ground mist (ShadeLook MIST_BASE, full density below y 67 everywhere) stays in volumetric mode and is a second flat level.
Not yet looked at in-game, and its cost is not yet measured (one more weather sample per density call, two in the size-mix
patches).

## Where the numbers live

**`FogDefaults` is the single source.** Every knob the module reads is there with its default and the range it clamps to,
and so is every knob the settings screen shows: the screen builds its slider from the same entry, so there is only one
number to be wrong about. A slider whose default differed from the module's own would show one number and the shader would
use another, and nothing would say so.

The two agree by construction, not by convention:

- a slider's positions map onto the key's own unit, and the module's clamp range always CONTAINS what the slider can
  write - so the shader never silently clips a value the player chose;
- the slider's default position is the one whose value is the default.

`FogModeCheck` (in `tools/shade/regression127/`) re-derives both from the menu's own options and fails if they stop
holding, at EVERY slider position, round-tripped through the property. It is the thing that fails when one side is changed
and the other is not.

## The keys

| key | default | range | what it does |
|---|---|---|---|
| `mcopt.shade.fog.mode` | `classic` | - | the three modes above |
| `mcopt.shade.fog.sigma` | 0.13 | 0..0.6 | extinction at density 1, 1/block, before the player's haze slider. The one thickness knob: T = exp(-sigma x distance) through a fully dense bank, so 0.13 is T 0.07 at 20 blocks. |
| `mcopt.shade.fog.coverage` | 0.72 | 0.05..0.95 | how much of the weather map holds a bank. |
| `mcopt.shade.fog.type` | 0.15 | 0..1 | the cloud type: 0 = a flat deck, 1 = towering. Low keeps the banks flat with only their cores standing up. |
| `mcopt.shade.fog.base` | 0 over sea level | -64..128 | the band's floor, as an offset from sea level. The screen shows the absolute height (y 63). |
| `mcopt.shade.fog.lid` | 22 | 4..200 | the band's thickness in blocks. A fog deck, not a cloud column. |
| `mcopt.shade.fog.burnOff` | 1 | 0..1 | how far the dawn fog burns off. 0 = a fog that stays all day. |
| `mcopt.shade.fog.hazeResidual` | 0 | 0..1 | how much of the analytic haze survives once the fog has taken the distance over. 0 = the marcher is the only fog, which is the point. |
| `mcopt.shade.fog.scale` | 0.5 | 0.125..1 | the march resolution against the render target. The medium is large and soft, so a half is plenty. |
| `mcopt.shade.fog.steps` | 24 | 4..96 | the most march samples per pixel. A ray that crosses less of the band uses fewer. |
| `mcopt.shade.fog.weatherScale` | 8 | 1..32 | the cumulus weather map's frequency multiplier. The single most important number for "does it look like clouds". |
| `mcopt.shade.fog.billowScale` | 1 | 0.25..8 | the billow noise's scale. |
| `mcopt.shade.fog.erosion` | 0.75 | 0..1 | how hard the billows eat the thin edges. |
| `mcopt.shade.fog.wisps` | 0.55 | 0..1 | the same for the fine layer. |
| `mcopt.shade.fog.edge` | 1 | 0.25..3 | the density edges' exponent, before the height-dependent sharpening. |
| `mcopt.shade.fog.detailScale` | 1 | 0.25..8 | the fine noise's scale. |
| `mcopt.shade.fog.blend` | 0.85 | 0..0.98 | the temporal history's weight. 0 draws the raw march (noisier, but a valid A/B). |
| `mcopt.shade.fog.daylight` | 0.25 | 0..1 | the daylight gate that keeps the medium out of caves. 0 disables the test. |
| `mcopt.shade.fog.valleyRadius` | 28 | 8..96 | the depth probe's radius: how wide a hollow has to be to gather the extra density. |
| `mcopt.shade.fog.near` | 2 | 0..32 | where the march starts, blocks from the camera. |
| `mcopt.shade.fog.dist` | 0 | 0..512 | how far the march runs, blocks. 0 = the render distance's fog end. |
| `mcopt.shade.fog.region` | 0.6 | 0..1 | how much the fog differs from place to place: thickness by region, deck height, type. 0 = the one uniform deck. |
| `mcopt.shade.fog.regionScale` | 1 | 0.25..4 | the regions' frequency on the weather map (1 = the cloud's own scale: ~1500 / ~680 / ~170-block fields). |
| `mcopt.shade.fog.sizeMix` | 0.5 | 0..1 | how far the valley-sized patches swap the ~31-block banks for ~75-block ones. |
| `mcopt.shade.fog.raggedBase` | 0.7 | 0..1 | how uneven the banks' base is: the toe starts 0..2.5 blocks up with the billows, over a softer ramp. 0 = one flat plane. |
| `mcopt.shade.fog.warp` | 0.5 | 0..1 | how far the billows' 120-block tile is shifted from patch to patch (up to 30 blocks at 1). |

## Notes

- Both density textures come from the cloud module, so **without the clouds there is no field to march**: the fog stays idle
  and logs why, and the analytic haze keeps the distance.
- The composite applies `scene * T + S` in place to the HDR world target, which is exactly what the VL fold does later to
  the same target; the two therefore compose in either order and the final pass grades one already-fogged scene. That is
  why this module needs no slot in `ShadePost.setVolumetric`.
- The hook is registered once and then runs EVERY frame, so its own guard (`if (!owns) return;`) matters: without it the
  pass would run in lava, with the medium composited on top of the lava fog and the analytic haze back on as well - two fog
  systems at once.
