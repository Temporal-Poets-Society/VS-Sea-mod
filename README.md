# Sea

Waves that follow the wind, the same sea for everyone. A code mod for Vintage Story 1.22.

Vanilla's waves are the same random bumps everywhere. Sea gives the world waves that travel downwind, build up and
calm down with the wind of the past hours, and are the same on the server and every client, so ships can ride them.
It also owns the water shaders, so ship mods ask Sea to keep waves out of their hulls instead of each patching the
shaders. Vanilla rafts and sailboats ride the waves too, and the sailboat sails by the wind.

Sea was developed primarily for [Earth](https://mods.vintagestory.at/earth), and works with or without it.

- Mod DB: https://mods.vintagestory.at/sea
- Downloads and changelogs: https://github.com/Temporal-Poets-Society/VS-Sea-mod/releases
- Wiki: https://github.com/Temporal-Poets-Society/VS-Sea-mod/wiki

## Requirements and install

- Vintage Story **1.22.0** or later. No other mod is required.
- Install on the server **and** every client (the mod is required on both sides).
- Put `sea-<version>.zip` in your `Mods` folder. Quit the game completely before swapping the zip: a world loaded
  again from the main menu keeps the old `Sea.dll` and refuses the new one ("Assembly with same name is already
  loaded").

## What it does

- **Moving waves.** Vanilla's random bumps are replaced by waves that travel downwind: a fixed set of wave trains
  (20 wavelengths from 4 to 2896 blocks, each in 18 directions), up to 24 running at once. When the sea or the wind
  changes, trains grow and fade; none of them ever changes its phase, so nothing jumps.
- **Sea state.** Wave height follows the wind of the past hours at the same place. At the default day length the sea
  takes about 6 real minutes to get up. In a storm (strength 1) it reaches about 1.3 blocks after an hour, 2.1 after
  four and 2.5 fully built; over 5 at strength 1.5. After the wind drops, the swell lingers for hours. A calm sea is
  nearly flat.
- **Storm seas.** Storms put their energy into long waves. A gale's sea is 30 times as long as it is high; stronger
  winds make it steeper, down to 18 times at Beaufort 12 (5.5 blocks high and 99 long, every 8 s). In a storm the
  whitecaps break more easily.
- **Sheltered water.** Lakes get a fifth of the waves, like vanilla. Lava and weakly waving liquids keep vanilla's warp.
- **Crest foam and spray.** Short, porous foam patches on breaking crests, opening into lace behind them. From about
  Beaufort 5 the wind tears spray off breaking crests near you, and from a gale it blows spindrift low and fast
  downwind. Local and cosmetic.
- **Reflections and night light.** Sun glitter and moon trails on the waves, the sky reflected by Fresnel, and an
  outdoor night-visibility floor on the client (real twilight, the moon by phase and height, less light under clouds,
  rain and fog). The server, spawning and gameplay light are untouched.
- **Flowing water** is drawn alike whichever way it flows, so rivers show no colour patches by flow direction.
- **Vanilla rafts and sailboats** follow the waves without any ship mod. The sailboat braces its yard and cloth to the
  wind, with useful drive at 45° off the wind and a 40° no-go cone. Water overtopping the gunwale accumulates,
  reduces buoyancy and can sink the sailboat; sneak + right-click with an empty bucket to bail.
- **Dry hulls for ship mods.** A ship mod can tell Sea where its hulls are dry inside. Sea cuts the water out of those
  hulls pixel by pixel, the waves run right up to the hull, and inside one your view isn't under water and creatures
  can breathe.
- **Coasts (off by default).** With `Coasts` on, waves feel the sea floor near shores: they turn toward the beach,
  steepen and break (whitewater, spray), are held back in the lee of land, thrown back by cliffs and sea walls, and
  drive longshore currents and rip channels that rafts and boats drift with. It is off until the coast is reworked:
  near coasts the waves showed borders where they turn toward the shore. Swash (water running up the beach) is off
  whatever the setting.

## The wind

Sea doesn't make weather. The wind the sea and ships follow is, in this order:

1. **An admin's fixed wind** (`/sea setwind`), while it lasts.
2. **A wind provider's**: a mod that registered with Sea on every side, normally **Earth** (its prevailing winds by
   month, travelling storms and gusts). Ships get its wind with gusts; the sea state follows it without them.
3. **Otherwise vanilla's** wind for ships and other mods: its strength, blowing east, since vanilla's wind has no
   direction. A wind direction mod (Pelagus Winds, Wind Vanes & Randomized Winds, Simple Wind Direction and the like)
   turns the game's wind, and ships, vanilla sailboats and other mods then get that direction. Wind Vanes turns it
   only on clients; on the server Sea reads Wind Vanes' angle itself. The sea can't follow vanilla's wind (it changes
   from tick to tick and reaches each client at another moment), so it follows a **steady wind from the config**
   (`SeaWindFrom`, `SeaWindStrength`; by default a medium breeze, 0.3, from the west), the same on every side.

Vanilla's own weather effects (trees, rain, clouds, wind sound, wind chill) are the provider's to drive, or vanilla's
without one: a fixed wind from `/sea setwind` only reaches Sea's sea and ships.

Strength is in vanilla's units, at most 1.5 (a provider's stronger wind is capped there):

| Strength | Vanilla name | Beaufort |
|---|---|---|
| 0.15 | light breeze | 3 |
| 0.3 | medium breeze | 4 |
| 0.6 | strong breeze | 7 |
| 1 | storm | 10 |

## Multiplayer

Nothing about the wind or the waves is sent while you play, except a clock. When you join, the server sends one small
packet: a wind key (random, made for the world and saved with it; it tells nothing about the seed), the config, and
the ring and calendar sizes. After that the server and every client compute the same sea from the game time. The
waves run on the server's own clock, sent to each player every 5 seconds; a client eases toward it by at most 2%, so
the waves never jump. The server decides anything that matters, such as ships' speed and height. An admin's fixed
wind is the only other thing sent later.

## Compatibility

- **Earth:** optional. On Earth worlds the weather is Earth's, and Sea follows its wind.
- **Cylinder World:** every wave train fits a whole number of waves around the ring, so the waves repeat exactly
  around it.
- **Astra Terra for Earth** (mod ID `astraearth`) or **AstraTerra**: the water's moon glint, sun colour and sunset
  glow follow it.
- **World Map 0.5 or later:** its distant sea continues Sea's waves and glint. Sea no longer patches World Map 0.4's
  far terrain.
- **Ships and Magelan:** ride Sea's waves and use its dry-hull cut. Ships has its own `SailByWind` in `ships.json`.
- **Wind direction mods** (Pelagus Winds, Wind Vanes & Randomized Winds, Simple Wind Direction): see "The wind".
- **SheyderMod:** Sea's water code goes into its water shader. Sea keeps the water's reflections: SheyderMod's own
  water reflection is skipped while Sea draws the water. Its other features, its water ripples among them, stay on;
  nothing in its settings is changed.
- **LOD mods** other than World Map's far terrain are not supported. Glints and foam fade by your view distance
  setting, not by the shaders' view distance, which some LOD mods raise.
- **Rough Seas** ([Mod DB](https://mods.vintagestory.at/roughseas)): following discussion with
  [hoblin](https://mods.vintagestory.at/show/user/99CD92DD551C516918AE), Rough Seas and Sea stay separate mods. Sea
  keeps its own wave surface and hull water cut, and publishes open contracts (see "For other mods") that his mod and
  others can read without referencing Sea. These contracts are **a proposal, not yet agreed** with hoblin. Every
  shader name Sea injects starts with `sea_`, so it does not clash with Rough Seas' `seaWaves`. Rough Seas 5.0.1
  does not read the contracts, so the two together are not supported yet.

## Commands

Server (`/`, admin where marked):

- `/sea`: wind and waves where you stand, your latitude, and where the wind comes from.
- `/sea setwind <from> <strength> [game hours] [built]` (admin): fix the wind everywhere for the sea and ships.
  `from` is a compass point (`N`, `NE`, `SSW`…) or degrees. Hours `0` keeps it until `/sea clearwind`. `built` makes
  the sea fully up at once; without it the sea builds over about 3 game hours. A fixed wind is saved with the world.
  Example: `/sea setwind E 1.5 0 built`.
- `/sea clearwind` (admin): back to the provider's or vanilla's wind. The sea the fixed wind raised dies down over the
  next game hours.
- `/sea probe [x] [z] [t]` (anyone): what the open sea contracts answer at a place and wave time, as one line. `.sea probe` with
  the same arguments must print the same line on a client; a difference is a bug.

Client (`.`, your own game only):

- `.sea`: what Sea is doing on your client: wind source and wind, sea state and drawn waves, the wave clock, whether
  its shader code went in, dry hulls, active patches.
- `.sea night <0–4>`, `.sea sky <0–4>`, `.sea glint <0–4>`: tune night light, sky reflection and glints on your
  client until you leave the world. `.sea night` alone shows the value; `.sea night default` and `.sea reset` go back
  to `sea.json`, which they never change.
- `.sea foam all|wind|off`: show or hide breaking-wave crest foam and spray.
- `.sea coast`: the coast where you stand (depth, shelter, breaking, current, rips) and what the coast map has cost.
- `.sea drawn`: how far the drawn water is from the per-place answer around you.
- `.sea cost`: times Sea's shader work.

## Configuration

`VintagestoryData/ModConfig/sea.json` on the server; clients get the server's values.

| Key | Default | Meaning |
|---|---|---|
| `WaveScale` | 1 | multiplies wave heights, the chop too (0 draws a flat sea) |
| `StormHeightScale` | 1 | 0–4, storm-only height multiplier, blended over wind strengths 0.4–0.8; 2.2 gives about 12-block seas at strength 1.5. Wavelength scales with height. Larger seas are opt-in and need ship and shore playtesting |
| `SeaWindFrom` | 270 | without a wind provider: the compass bearing (degrees) the sea's steady wind blows from |
| `SeaWindStrength` | 0.3 | without a wind provider: that steady wind's strength, 0–1.5 (0 = a calm sea) |
| `CelestialReflections` | 1 | sun and moon trails; 0 restores vanilla highlights; range 0–2 |
| `SkyReflections` | 1 | the sky reflected by Fresnel, near and on World Map's distant sea; 0 disables; range 0–2 |
| `Coasts` | false | waves feel the sea floor near coasts (see "What it does"). Off by default until the coast is reworked |
| `SailboatsByWind` | true | vanilla sailboats sail by the wind (no speed within 40° of it). Off, the sail is vanilla's throttle again (full speed whatever the wind); waves, flooding and dry hulls stay |
| `NightVisibility` | 1 | outdoor night floor, real twilight and moon correction on the client; 1 = clear moonless 0.10, high full moon 0.40; 0 keeps the game's own night and twilight; range 0–2 |

A negative, NaN or infinite number goes back to its default when the server loads the file; `SeaWindFrom` may be any
finite number. A `sea.json` with an error is left as it is. Weather settings from Sea 0.3 (`WindModel`, `Gusts`,
`StormFrequency` and the like) are gone; an old file keeps them until the server writes it back.

**Per-world storm height:** the world option `seaStormHeight` (`json`, `1`, `1.5` or `2.2`) overrides
`StormHeightScale` for one world. It is not on the world-creation screen; new worlds take the server's `sea.json`. An
admin sets it with `/worldconfig seaStormHeight 1.5`; restart the world or server to apply.

## Known limitations

- **Coasts and swash are off** until they are reworked (see above).
- With `Coasts` on: the lee of land is a geometric estimate, not a real diffraction pattern. Fetch is judged only
  within the coast map's 64-block reach, so a sheltered gulf or a lake a few kilometres across gets the open sea's
  waves away from its shores. Growth limited by depth is not applied. Reflected waves carry no orbit of their own, so
  a boat before a wall rises and falls without being pushed to and fro. Where the size of the waves changes within a
  block or two, the drawn surface can fold over itself at a few points, and a boat's height there may be up to
  0.2 blocks off the drawn one.
- The drawn water uses the camera's wave trains, so far off it can differ from the per-place answer where the wind
  varies.
- If a graphics driver won't take Sea's shader code, Sea logs the error and tries again without the dry-hull cut, and
  if that fails too uses vanilla's water. `.sea` says so.

## For other mods

### Typed API

Reference `Sea.dll` without copying it (`Private="false"`) and add `"sea"` to your modinfo dependencies.

```csharp
var sea = api.ModLoader.GetModSystem<Sea.SeaSystem>();
Sea.Wind w = sea.WindAt(x, z);        // w.X, w.Z: where the air goes; w.Strength; w.FromDegrees (compass)
Sea.SeaState s = sea.SeaAt(x, z);     // Height (blocks), DirX/DirZ (where waves run), Period (s), Wavelength
sea.Model?.At(x, z, totalHours);      // any place and game time (pure, thread-safe)

// the waves, the same on the server and every client
var place = new Sea.WavePlace();      // one per thing that rides or looks at the waves (a ship)
sea.SampleWaves(place, x, z);         // each tick or frame: the trains running there now, at sea.WaveTime
place.HeightAt(x, z);                 // the surface (with Coasts on, the surf included near a beach)
place.SurfAt(x, z);                   // breaking, whitewater and depth
sea.WaveFactorAt(x, z);               // 1 on the open sea .. 0.2 sheltered
sea.WaveHeightAt(x, z);               // both sides: the surface there now, sheltered water included
sea.WaveTime;                         // seconds on the shared wave clock
sea.CoastAt(x, z);                    // depth, travel time, direction, lee per direction, rip
sea.LeeAt(place, x, z);               // share of the sea that gets past the land
sea.CurrentAt(place, x, z);           // the surf's current (longshore and rips) in m/s

// a wind provider (e.g. Earth): call on every side with the same pure, thread-safe functions (BCL types only,
// so it can be bound by reflection without referencing Sea)
bool ok = sea.SetWindProvider("earth",
    (x, z, totalHours, gusts) => (toX, toZ),    // vanilla units: +X east, +Z south, length = strength 0..1.5
    (x, z, totalHours) => (toX, toZ));          // the month's prevailing wind, or null
sea.ClearWindProvider("earth");
sea.WindProviderName;

// a fixed wind (server)
sea.ChangeOverride(ov);               // as an admin's setwind/clearwind
sea.FixedWindNow;

// dry hulls
sea.AddWaterClipSource(src);          // client: an IWaterClipSource giving hull footprints each frame
sea.AddDrySpaces(src);                // both sides: an IDrySpaces answering IsDry(x, y, z) quickly
sea.IsDry(x, y, z);
```

`SetWakeHull` and `RemoveWakeHull` remain only for compatibility (wakes were removed in 0.5.1).

### Dry hulls

A ship is an entity, not blocks, so the world has water inside its hull below the waterline. A ship mod that wants
rooms down there tells Sea two things:

- **Where the water isn't drawn:** mark the hull's `WaterClipBox` as `Dry`, with `DryInset` (the outline's margin
  inside the footprint), `DryDepth` and `DryHeight`. The water shaders then discard every water pixel inside that
  outline, in the hull's own frame, so it leans with the clip's `SlopeAlong` and `SlopeAcross`. Optional: a detailed
  outline `DryProfile` (4 rows of 32 half-widths, rows at `DryLevel0 + j * DryLevelStep` above the waterline, stern to
  bow), a raked transom `DryRake`, and water in the hull (`Flooded`, `FloodY`, a level world y under which the sea
  isn't cut away). Hulls not marked dry keep the water held at the waterline with a calm ring around it.
- **Where it's dry for creatures and the camera:** register an `IDrySpaces` on both sides and answer `IsDry(x, y, z)`
  (and optionally `IsDryWithin(x, y, z, seconds)`). There, the client's eyes aren't under water (no blue fog, tint or
  muffled sound), creatures can breathe, and walking makes no splashes, sediment or water particles. Only dimension 0
  has dry places.

### Open sea contracts

So other mods can read the waves without referencing `Sea.dll`, Sea publishes three roles in `api.ObjectCache`,
each a `Dictionary<string, object>` of named members using .NET base types only:

- `seacontracts:seastate`: `at`, `shelter`, `current`, `surf`, `lee`.
- `seacontracts:surface`: `seconds`, `trains`, `height`, and `pose` (with Rough Seas' `PoseOf` meaning).
- `seacontracts:hulls`: `register` (hull records), `registerDry`, `isDry`. A hull registered by record is cut as
  finely as one through the typed API.

Sea also reads a published `seacontracts:weather` owner (Earth publishes one) and follows its wind when no mod has
called `SetWindProvider`. Units: 1 block = 1 m, +X east, +Z south, vectors toward where things go, wind in m/s, game
time in total game hours, wave time in `surface.seconds`. Every side answers for the asked place itself. The typed API
stays. The contracts are a proposal, not yet agreed with Rough Seas' author; the implementation is
[src/Contracts/SeaContracts.cs](src/Contracts/SeaContracts.cs).

## Build and test

The project references the game's DLLs from `VintageStoryPath` (or the `VINTAGE_STORY` environment variable).

```bash
dotnet build -c Release                  # release/sea-<version>.zip; refuses to overwrite an existing zip
dotnet run --project tests/SeaTests      # offline: wind, sea state, waves, shader injection, dry hulls, configs, contracts
dotnet run --project tests/ShaderCheck   # on this machine's GPU: the edited water shaders compile and link; the dry cut is right
dotnet run --project tests/SkyIntegrationCheck -- --vanilla   # sky path without AstraTerra
tools/run_selftest.sh [--with-cworld]    # headless server; exits 1 unless "SELFTEST ALL OK"
```

`tests/ShaderCheck` needs a desktop session. It builds the game's water shaders the way the game does, with and
without Sea's code, compiles and links them on your graphics driver, and compares Sea's dry-hull test on the GPU pixel
by pixel with its C# twin. Run it after any change to Sea's shader code; the offline tests only see the text.

## Credits

- Wave physics after published work: Pierson–Moskowitz storm spectrum, Gerstner crest shape, reflection after Seelig
  and Ahrens, longshore currents after Komar (1979), and swash run-up after Stockdon.
- Ship wakes (removed in 0.5.1) took Bobrik00's
  [Immersive Wakes 0.9.1](https://github.com/Bobrik00/ImmersiveWakes), a port of Goby56's Minecraft Wakes, as a
  feature reference. Sea's implementation was original; no upstream code or assets were copied.

**AI disclaimer:** AI tools are used in development. The ideas and design are mine, and I put extensive work into testing, refining and improving the mod.

## Licence

GPL-3.0. See [LICENSE](LICENSE).
