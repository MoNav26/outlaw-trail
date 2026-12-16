# The Outlaw Trail — Build 33

A single-file 3D mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback). Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail 3D Gameplay](screenshots/gameplay.jpg)

## Highlights
- **3D Tilt-Shift Frontier with 2D Fallback:** Mounted gunfighting with lean-into-gallop animations, cast shadows, campfire glow, terrain elevation, and a remembered 3D/2D view switch.
- **10 Territories & 10 Kingpins:** Progress across frontier territories from *The Big Grass* to *The Last Company*, each capped by a kingpin with a distinct combat trick.
- **5 Job Types & 4 Endless Modes:** Raid, Wagon Run, Bounty, Hold the Station and Burn Them Out campaign jobs, plus Range War, The Wagon Train, Bounty Hunt and Hold the Homestead.
- **4 Period Guns & Upgrades:** Lever-Action Carbine, Colt Revolver, Coach Gun and Sharps Buffalo Rifle, with eight upgrade lines, one-job provisions and five-tier posse training.
- **8 Posse Trades:** Rifleman, Shotgun Messenger, Dynamiter, Wolf Rider, Trick Rider, Sawbones, The Enforcer and Sharpshooter.
- **Dynamic Trail Events & Weather:** Railroads with passing trains, longhorn/buffalo stampedes, rival gangs, bounty hunters, thunderstorms, dust storms, fog and blizzards.
- **Procedural Soundtrack & Directional Audio:** Layered Web Audio frontier score that intensifies with combat, gun-specific reports, surface-aware hoofbeats and ambient wildlife.
- **Full Input Support:** Keyboard, mouse, gamepad and customizable touch controls, with an adaptive live layout.
- **Day/Night Canvas Theme & Tri-Colour Icons:** Flip the menus between the dark leather house style and a parchment Light Canvas from the sun/moon button on the main page; the 74 hand-drawn SVG icons use a restrained gold, rust and teal palette.
- **Aim Lock:** An optional general lock (on by default) snaps the sights to a nearby rider and leads a moving target; switch it off in Settings → Controls for precise manual aim.
- **Actual-Model Outfitter Preview:** The Trading Post preview renders the real 3D horse and rider with the current colours and weapon, with an in-game 2D fallback when WebGL is unavailable.

## Build 33
A controls and settings pass on Build 32. The **Canvas Theme** control has moved out of Settings to a **day/night sun/moon button** on the top-right of both main pages; the icon shows the current mode and the preference still saves on this browser. The old touch-only Aim Help is replaced by a general **Aim Lock** setting (on by default) that snaps to a rider near your aim, leads moving targets, and keeps the lock while your aim stays near the target; turn it off for precise manual aim. Settings are now split into **Audio, Display, Controls** and **Touch** tabs (Touch appears on touch devices), with controls and feedback grouped and the long all-at-once list removed. Build 32's three-colour icon set (now 74 icons, including the new sun/moon glyphs), actual-model Outfitter preview and light/dark canvas all remain. Saved riders and settings carry over; the save format is unchanged. See the parent archive's changelog for full notes.

## Controls

| Input | Controls |
|---|---|
| **Keyboard & Mouse** | `WASD` / Arrows ride · `Shift` spur · Aim with mouse, hold `Space` or Left-click to settle, release to fire · `F` / Right-click Cover · `G` Fan Fire · `C` or `1–3` load · `-` / `=` or wheel zoom · `Esc` pause |
| **Gamepad** | Left stick rides · Right stick aims · `RT` / `A` fires · `LT` / `B` Cover · `LB` Fan Fire · `RB` / D-pad load · `X` / `L3` spurs · `Y` looks back · `Start` pauses |
| **Touch** | Left stick rides · Right stick aims, hold to settle and lift to fire · Dedicated `COVER`, `FAN` and load buttons (customizable in Settings) |

**Aim Lock** is on by default for mouse, touch and gamepad; turn it off in Settings → Controls for precise manual aim.

## Play Locally

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, procedural textures, Web Audio synthesis, and all game logic live inside that single HTML file. Saves are stored locally in your browser with JSON export/import support.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
