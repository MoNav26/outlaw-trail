# The Outlaw Trail — Build 32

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
- **Canvas Theme & Tri-Colour Icons:** Switch the menus between the dark leather house style and a parchment Light Canvas; the 72 hand-drawn SVG icons use a restrained gold, rust and teal palette.
- **Actual-Model Outfitter Preview:** The Trading Post preview renders the real 3D horse and rider with the current colours and weapon, with an in-game 2D fallback when WebGL is unavailable.

## Build 32
A theme, colour and preview pass on Build 31. **Canvas Theme** in Settings → Display & Performance switches the menus between **Dark Leather** and a parchment **Light Canvas**; the preference is stored in the browser, and the splash and battlefield stay dark. The 72 inline SVG icons are recoloured in a restrained **gold, rust and teal** palette, with contrast-aware colours on gold buttons and price bubbles. The Outfitter preview now renders the **actual in-game 3D horse and rider** using the same geometry, materials, current gun and outfit colours; if WebGL is unavailable it falls back to the in-game 2D drawing. Build 31's icon size and redrawn artwork, Build 30's preview-before-buy Outfitter and Build 29's wider battlefield all stay. Saved riders carry over. See the parent archive's changelog for full notes.

## Controls

| Input | Controls |
|---|---|
| **Keyboard & Mouse** | `WASD` / Arrows ride · `Shift` spur · Aim with mouse, hold `Space` or Left-click to settle, release to fire · `F` / Right-click Cover · `G` Fan Fire · `C` or `1–3` load · `-` / `=` or wheel zoom · `Esc` pause |
| **Gamepad** | Left stick rides · Right stick aims · `RT` / `A` fires · `LT` / `B` Cover · `LB` Fan Fire · `RB` / D-pad load · `X` / `L3` spurs · `Y` looks back · `Start` pauses |
| **Touch** | Left stick rides · Right stick aims, hold to settle and lift to fire · Dedicated `COVER`, `FAN` and load buttons (customizable in Settings) |

## Play Locally

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, procedural textures, Web Audio synthesis, and all game logic live inside that single HTML file. Saves are stored locally in your browser with JSON export/import support.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
