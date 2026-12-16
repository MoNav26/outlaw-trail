# The Outlaw Trail — Build 34

A single-file 3D mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback). Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail 3D Gameplay](screenshots/gameplay.jpg)

## Highlights
- **3D Tilt-Shift Frontier with 2D Fallback:** Mounted gunfighting with lean-into-gallop animations, cast shadows, campfire glow, terrain elevation, and a remembered 3D/2D view switch.
- **Rebuilt Horse & Rider Models:** Detailed horse anatomy, articulated legs, layered Western tack, shaped riders with boots and spurs, and reshaped period guns; the Outfitter preview shows the same model.
- **Deeper Riding Physics:** Surface-aware traction, speed-sensitive steering, a new acceleration/braking model, boulder collisions and acceleration-driven body pitch make the ride feel weightier.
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

## Build 34
A major model and handling pass on Build 33. **Horse and rider models** are rebuilt from far richer geometry: shaped body masses, a segmented neck and detailed head, ears/eyes/nostrils, bridle and forelock, a mane and multi-segment tail, two-joint articulated legs with knees/fetlocks/hooves, a draped saddle blanket, girth, seat, horn, cantle, fenders, stirrups, bedroll, saddlebags and team trim; the rider gains a shaped torso, coat tails, belt, shirt/lapels, jointed sleeves and hands, face, bandana, boots, spurs, knee guards and layered hats. **Weapons** are reshaped with stocks, receivers, barrels, chambers, scopes, lever loops and trigger guards. The same model is used by the player, enemies, posse, wild horses and the Outfitter preview. **Riding physics** gains surface-aware traction, speed-sensitive steering, a new acceleration/braking/coast model, boulder collisions with reflection and shake, acceleration-driven body pitch and rider counter-lean. Top speed and the save format are unchanged. Build 33's day/night Canvas Theme, Aim Lock, tabbed Settings and three-colour icons remain. Saved riders carry over. See the parent archive's changelog for full notes.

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
