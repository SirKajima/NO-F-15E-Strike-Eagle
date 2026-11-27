# F-15E Strike Eagle for Nuclear Option (0.1.3)

Two-seat strike fighter built on the Blueprinter framework, with a BepInEx plugin (F15E.Systems) for the animations and flight systems.

## Install
Copy these into `Nuclear Option\BepInEx\plugins\F15E\` (and delete any older `F-15E Strike Eagle_*.nobp`):
- `F-15E Strike Eagle_0.1.3.nobp`: the aircraft (needs the Blueprinter plugin)
- `F15E.Systems.dll`: animations, Stability Assist modes and fixes (needs BepInEx)
- `F15E.FlightDebug.dll` (optional): flight debug recorder. It writes `BepInEx\F15E_Debug\<date>_F15E\events.log` + `telemetry.csv` for every sortie. F8 drops a MARK, F9 toggles the on-screen readout.

Optional: Multi-Missile and the Aryx Weapon Pack. Their weapons show up in the loadout when those mods are installed, and are skipped when they are not.

## What's in it
- War Thunder model with working animations: control surfaces, flaps, airbrake, canopy, landing gear (fold, oleo compression, wheel spin, nose-wheel steering), tail-hook fairing, afterburner nozzle petals, moving intake cowls/ramps/bypass doors, engine fans
- 2 × F100-PW-229 with FS-12 Revoker exhaust effects, flame set deep in the nozzle near the turbine
- Stability Assist on: 9 g and an AoA limiter. Stability Assist off: up to 11 g with no AoA limiter. Over about 12.6–13.4 g a wing tears off.
- Damage display with F-15E part silhouettes, 2 engine fire lamps
- Weapon stations, all seated on the skin or on the pylons:
  - wing rails (outboard/inboard), for AAMs
  - wing pylons, for AGMs, bombs, rockets and tanks
  - CFT lower rows, outer stations and aft stations, for bombs (the aft stations also take single AAMs)
  - CFT forward AAM stations (you can load these or the lower rows, not both)
  - centreline
  - intake pod stations
  - M61A1 20 mm gun with 512 rounds
  - tail hook, as a loadout option you can add or remove
- Fixes carried over from the Hornet and Tomcat: see-through canopy glass in first person, the cockpit near-clip bug after airfield spawns, mounts never colliding with the airframe, structure assist so the airframe doesn't shake, and a clear targeting camera

## Changes in 0.1.3
- Smooth surface shading. The War Thunder model has flat, per-face normals and split vertices, which showed as stripes and checkered lines on the skin (most visible on the nose). Normals are now averaged across split vertices, including the left/right centreline seam, but only between faces within 40° of each other. Wing edges, intake lips and panel steps stay sharp. Geometry, UVs, liveries and the flight model are unchanged.

## Changes in 0.1.2
- Gear stance: the jet stands on the compressed (War Thunder frame 81) piston; the strut extends after liftoff, then the gear folds.
- Rudder authority eases from 100 % at 250 KEAS to 50 % at 450 KEAS (stops rudder + full-roll departures).

## Changes in 0.1.1
- Conformal fuel tanks keep their own texture (the livery was painting the airframe texture onto them)
- Sharper airframe texture (4096, high-quality compression, anisotropic filtering)
- Selection-screen icon is now the F-15E
- Landing gear: the ground ray now starts well above the tyre, so the wheels no longer lose the ground in hangars or at full compression (that caused the stuck spawns, sinking and broken nose wheel). Stiffer nose strut, firmer main struts.
- Wheels spin about their real axle (no more wobble), smoother oleo animation
- Nose-wheel steering 20° at walking pace, narrowed with speed so a full-deflection turn stays under 0.3 g sideways, plus a ground roll stabiliser: no more tipping over
- Rotation: aft stick lifts the nose at a weight-scaled rotation speed (about 125 kt light, 157 kt at max weight)

## Settings
Everything is in `BepInEx\config\f15e.strikeeagle.systems.cfg`: animation toggles, g and AoA limits, transonic model, structure assist and the over-g failure.

## Credits
The 3D model, textures and the Galm/Mobius liveries come from War Thunder and its community. Mod coded with Claude's Opus 5.5.
