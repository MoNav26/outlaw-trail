# The Outlaw Trail — Build 27

A single-file 3D mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback). Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail 3D Gameplay](screenshots/gameplay.jpg)

## Highlights
- **3D Tilt-Shift Frontier with 2D Fallback:** Mounted gunfighting with lean-into-gallop animations, cast shadows, campfire bloom, terrain elevation, and toggleable 2D/3D view.
- **10 Territories & 10 Kingpins:** Progress across frontier territories from *The Big Grass* to *The Last Company*, each capped by a kingpin with a distinct combat trick.
- **5 Job Types & Endless Modes:** Play *Raid*, *Wagon Run*, *Bounty*, *Hold the Station*, and *Burn Them Out* missions, plus *Range War* and endless runs.
- **4 Period Guns & Upgrades:** Fight with the *Lever-Action Carbine*, *Colt Revolver*, *Coach Gun*, and *Sharps Buffalo Rifle*, tuned at the Gunsmith's Bench alongside Trail Skills and Bunkhouse posse drills.
- **8 Posse Trades:** Recruit *Rifleman*, *Shotgun Messenger*, *Dynamiter*, *Wolf Rider*, *Trick Rider*, *Sawbones*, *The Enforcer*, and *Sharpshooter*.
- **Dynamic Trail Events & Weather:** Railroads with passing trains, longhorn/buffalo stampedes, rival gangs, bounty hunters, thunderstorms, dust storms, fog, and blizzards.
- **Procedural Soundtrack & Directional Audio:** Layered Web Audio frontier score that intensifies with combat, gun-specific reports, surface-aware hoofbeats, and ambient wildlife.
- **Full Input Support:** Keyboard, mouse, gamepad, and customizable touch controls.

## Controls

| Input | Controls |
|---|---|
| **Keyboard & Mouse** | `WASD` / Arrows ride · `Shift` spur · Aim with mouse, hold `Space` or Left-click to settle, release to fire · `F` / Right-click Cover · `G` Fan Fire · `C` or `1–3` load · `-` / `=` or wheel zoom · `Esc` pause |
| **Gamepad** | Left stick rides · Right stick aims · `RT` / `A` fires · `LT` / `B` Cover · `LB` Fan Fire · `RB` / D-pad load · `X` / `L3` spurs · `Start` pauses |
| **Touch** | Left stick rides · Right stick aims & fires · Dedicated `COVER`, `FAN FIRE`, and load buttons (customizable in Settings) |

## Play Locally

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, procedural textures, Web Audio synthesis, and all game logic live inside that single HTML file. Saves are stored locally in your browser with JSON export/import support.
