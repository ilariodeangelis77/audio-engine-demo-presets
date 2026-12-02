# Audio Engine Demo Presets

The example library of the Audio Engine preset manager, made real: patches, snippets and module presets built only from the engine's own modules.

## Subscribe

In Audio Engine, open the preset browser, choose **Manage repos…** and add this link:

```
https://raw.githubusercontent.com/ilariodeangelis77/audio-engine-demo-presets/main/index.json
```

The app fetches `index.json`, lists the presets, and installs the ones you pick into `Documents\Audio Engine\Repos\audio-engine-demo-presets\`. Some hosts cache files for a few minutes, so an update can take that long to arrive.

## What is in it

Every preset is built from the engine's own modules: no samples, SoundFonts, MIDI files or captures, so `index.json` lists no files besides the presets.

| Preset | Kind | Category | Snapshots | Morph | Folder |
| --- | --- | --- | --- | --- | --- |
| Glass Pad | patch | Pad | Calm, Tense, Bright, Lo-fi | A/B | Patches/Essentials |
| Lost Reveries Blackhole Pad | patch | Pad | None |  | Patches/Experiments |
| Cryogenic Freeze Space Drone | patch | Drone & Atmosphere | Frozen, Thaw | A/B | Patches/Experiments |
| Sodium Haze | patch | Pad | Dusk, Neon | A/B | Patches/Night Shift Pads |
| Mutating Jungle Breakbeat Pad | patch | Arp & Sequence | None |  | Patches/Experiments |
| Tidal Choir | patch | Vocal | Ah, Oo | A/B | Patches/Night Shift Pads |
| Brass Stab Swell | patch | Brass & Wind | Soft, Hard | A/B | Patches/Essentials |
| Kelp Forest | patch | FX & Texture | None |  | Patches/Tape & Dust |
| Slow Bloom Keys | patch | Keys | Dry, Bloom | A/B | Patches/Essentials |
| Hammond Tonewheel Leslie | patch | Keys | Slow, Fast | A/B | Patches/Essentials |
| Orbit Bass | patch | Bass | None |  | Patches/Essentials |
| Dust Halo | patch | Drone & Atmosphere | None |  | Patches/Tape & Dust |
| Cryogenic Freeze | patch | FX & Texture | None |  | Patches/Experiments |
| Harbour Lights | patch | Keys | Near, Far | A/B | Patches/Night Shift Pads |
| Midnight Arp | patch | Arp & Sequence | Dotted, Straight | A/B | Patches/Night Shift Pads |
| Salt Flats | patch | Pad | Noon, Dusk | A/B | Patches/Night Shift Pads |
| Night Bus Keys | patch | Keys | Clean, Worn | A/B | Patches/Night Shift Pads |
| Neon Rain | patch | Lead | Drizzle, Downpour | A/B | Patches/Night Shift Pads |
| Wow and Flutter | patch | Keys | None |  | Patches/Tape & Dust |
| Sketch: Ring Bells | patch | Bell & Mallet | None |  | Patches/Modular Lab Sketches |
| Sketch: FM Growl | patch | Bass | None |  | Patches/Modular Lab Sketches |
| Basic Saw Lead | patch | Lead | None |  | Patches/Grid Basics |
| Basic Sub | patch | Bass | None |  | Patches/Grid Basics |
| Lodestone Drift | patch | Pad | Velvet, Glass, Hollow, Ember, Cathedral | Field | Patches/Lodestone Studies |
| Gravity Bass | patch | Bass | Sub, Growl, Rubber, Wobble | Field | Patches/Lodestone Studies |
| Pendulum Keys | patch | Keys | Felt, Bell, Reed, Tines | Field | Patches/Lodestone Studies |
| Comet Pluck | patch | Pluck | Dry, Dotted, Starlight, Wide, Underwater, Glare | Field | Patches/Lodestone Studies |
| Tidal Field | patch | Drone & Atmosphere | Calm Sea, Surf, Rain, Wind, Deep | Field | Patches/Lodestone Studies |
| Tape Wobble | snippet | FX & Texture | None |  | Snippets |
| Rotor Cabinet | snippet | FX & Texture | None |  | Snippets |
| Blackhole Tail | snippet | FX & Texture | None |  | Snippets |
| Glacial Drift | module | Utility | None |  | Module Presets |
| Haze Lowpass | module | Utility | None |  | Module Presets |
| Harbour Hall | module | FX & Texture | None |  | Module Presets |
| Slow Bloom | module | Utility | None |  | Module Presets |

## Lodestone Studies

The patches in `Patches/Lodestone Studies` are saved in the Lodestone field: each snapshot is a well, and a stone moves among them under their pull, so the sound keeps blending on its own as soon as you play. Load one and open the Field panel from the Snapshots bar to watch the stone, throw it, or move the wells.

| Patch | Wells | Motion |
| --- | --- | --- |
| Lodestone Drift | Velvet, Glass, Hollow, Ember, Cathedral | restarts on play; speed 0.35; friction 0.04, drive 0.55, wander 0.08 |
| Gravity Bass | Sub, Growl, Rubber, Wobble | thrown on each note; speed 1; friction 0.2, drive 0.45, wander 0.05 |
| Pendulum Keys | Felt, Bell, Reed, Tines | restarts on play; speed 0.5, synced to the tempo; friction 0.06, drive 0.5, wander 0.1; walls wrap |
| Comet Pluck | Dry, Dotted, Starlight, Wide, Underwater, Glare (pushes) | restarts on play; speed 0.7; friction 0.03, drive 0.6, wander 0.1 |
| Tidal Field | Calm Sea, Surf, Rain, Wind, Deep | runs freely; speed 0.3; friction 0.25, drive 0.35, wander 0.35; wells roam 0.6 |

## Filter blends

Where snapshots differ in Filter type (Low Pass, Band Pass, High Pass), blending them glides the filter through Band Pass instead of switching halfway. Glass Pad, Lodestone Drift, Tidal Field do this. Gravity Bass and Pendulum Keys use the Filter's Morph type, whose knob moves smoothly between low, band and high pass; the snapshots set the knob, and in Gravity Bass the wobble LFO sweeps it too. These need an Audio Engine build from 2026-12-02 or later: an older build plays the Morph type as Tilt.

## Packs and art

Each folder of `Patches/` is a pack of its own in the browser, with its own art; the snippets and module presets belong to the repository itself. Every picture is original, drawn by the same script from shapes and noise: a square tile (512 x 512) and a 3:1 banner (1536 x 512), palette PNGs without interlacing. The browser crops a banner to its height and keeps its focus point (x, y from 0 to 1) in view; the accent is a hint the app snaps to its own pack hues.

| Pack | Folder | Accent | Focus | Tile | Banner |
| --- | --- | --- | --- | --- | --- |
| Audio Engine Demo Presets | (the repository) | `#d08a4e` | 0.75, 0.50 | 58 KiB | 121 KiB |
| Essentials | Patches/Essentials | `#dbb155` | 0.72, 0.50 | 64 KiB | 137 KiB |
| Experiments | Patches/Experiments | `#ed6335` | 0.72, 0.50 | 65 KiB | 138 KiB |
| Grid Basics | Patches/Grid Basics | `#b5cf5a` | 0.69, 0.50 | 40 KiB | 123 KiB |
| Modular Lab Sketches | Patches/Modular Lab Sketches | `#4fc4d1` | 0.72, 0.50 | 56 KiB | 120 KiB |
| Night Shift Pads | Patches/Night Shift Pads | `#e07a8f` | 0.72, 0.41 | 36 KiB | 68 KiB |
| Tape & Dust | Patches/Tape & Dust | `#e5c07b` | 0.72, 0.50 | 58 KiB | 118 KiB |
| Lodestone Studies | Patches/Lodestone Studies | `#3fb29c` | 0.72, 0.50 | 47 KiB | 120 KiB |

## Licence

All presets and pictures are by Ilario De Angelis and licensed under the Creative Commons Attribution 4.0 International licence (CC-BY-4.0): you may use, share and adapt them, including commercially, with credit. Sounds you make or record with the presets are yours, with no credit needed. See LICENSE.md.

## How it is made

The presets are generated by a script in the Audio Engine project and published with the app's own "Make repository from folder" code, which writes `index.json` with each preset's size, SHA-256 and version. Changing a preset and publishing again bumps its version; ids stay the same.
