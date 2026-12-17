# The Outlaw Trail — Build 39

A single-file mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback) and a high-resolution pixel-art world. In Build 39 every mounted rider, wild herd horse and shrine horse is drawn as an animated **sprite-stack** character; the authored 3D rider/horse models are no longer rendered anywhere. The stacks are baked from the original rigs into rotatable pixel-art slices with separate gait and aiming layers. Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail frontier landing screen](screenshots/build39-frontier.jpg)

## Highlights
- **Sprite-Stack Gameplay Riders:** Every live rider is an animated two-part slice stack — a gait stack for horse, saddle and rider legs, and a separate upper-body/gun/hat stack that orbits the spine to aim independently. 8 frames each of Idle, Walk and Gallop, four hat silhouettes, live Outfitter colour palettes, pinto/marking patterns, boss scaling and team colours. See the Build 39 section below.
- **Frontier Redesign:** A calmer left-docked "field sheet" interface with larger type, generous spacing, fewer borders and one clear primary action per screen. The splash, landing page, riders roster, level select, Trading Post, Settings, Ledger, Trail Guide and muster screen were all reworked.
- **Landscape-Only Menus & Full-Width Landing:** The title splash and every menu now share the same clean sunset/mesa landscape with no rider silhouettes. The town landing and rider roster fill the draw area edge to edge, so there is no empty silhouette column.
- **High-Res Pixel-Art 3D Frontier with 2D Fallback:** Mounted gunfighting rendered through a virtual pixel-art grid with a limited palette and depth-edge outlines, while keeping the 3D tilt-shift camera, gallop animations, cast shadows, campfire glow, terrain elevation and remembered 3D/2D switch.
- **Sprite-Stack Source Art:** All stacks are baked from the Quaternius ranger (CC0), Quaternius animated horse (CC0), hand-built hair and Poly by Google hat/saddle (CC BY 3.0). The authored 3D models are no longer rendered in the game; they remain hidden pose data and the offline source for the slices. The rider's head may be bare or wear a slouch, wide or bowler hat; boss and commander riders carry command banners. Procedural 2D/3D art remains the automatic fallback.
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
- **Sprite-Stack Outfitter Preview:** The Trading Post preview is rendered live from the same two-part stacks and palette as the game, so coat, pinto, armour, blanket and complexion changes show on the actual sprite. A procedural 2D preview is used if the stack layer is unavailable.

## Build 39 — Sprite-Stack Gameplay Rebuild
Mounted riders in battle are no longer drawn from the 3D rigs, and no authored rider/horse model is rendered anywhere in the game. Each live rider is now an animated **sprite stack** built from the same authored model, drawn on the HUD layer over the pixel-art 3D world.

- **Two-part articulated stack:** The lower stack contains the horse, saddle, blanket and rider legs and carries the gait. The upper stack (torso, arms, gun, head and hat) is pivoted around the rider's spine so it can turn to `aimAngle` while the horse keeps its movement heading. Slouch, wide, bowler and bare-headed upper stacks each exist separately.
- **Gait and timing:** 8-frame Idle, Walk and Gallop loops are baked from the live horse clips and selected by the same speed thresholds and time scales as `_horseGait`. The horse sprite stays grounded on its lowest hoof, including airborne Gallop frames.
- **Outfitter colours live on the stacks:** The slices are baked as material-ID strips plus matching normal maps, and the runtime generates a per-look palette from `riderLook()`. Coat, pinto/light markings, cloth armour, blanket, bandana, hat and skin colours come from the current rider look; the Outfitter changes the in-game sprite immediately. Enemy reds, varied coats, boss scaling and commander/boss banners are preserved.
- **Readable scale and HUD:** The sprites are rendered at 1.5× the original rig scale so the stack detail reads at default zoom; overhead health bars and class badges are raised to match. Soft projected shadows, team glow and low-alpha ghosts for hidden enemies are drawn with the layer. Boss/commander pole flags are drawn behind the unit.
- **Death and runaway:** Killed riders vanish in the existing dust burst, and the bolting horse is now a riderless 2D Gallop stack that fades out instead of revealing a 3D horse. The old tumbling 3D corpse body is intentionally not drawn.
- **Menus are landscape-only:** The 3D menu silhouette layer and the old drawn-silhouette fallback are no longer shown. The splash, town landing, rider roster, store, levels, guide and settings all use the same sunset/mesa backdrop; the landing and roster are full-width, with no silhouette column.
- **Horse sprites everywhere else:** Wild herd horses and the shrine/medicine-wagon horse are drawn from the same horse stacks with saddle and rider pixels removed. Their authored 3D roots are hidden. Shrine horses match the wagon's route; wild herds keep their grazing, walking and stampeding gaits.
- **Outfitter preview without the 3D rig:** The Trading Post preview is a real-time sprite-stack render using the currently selected look, replacing the old 3D model preview. It is not a static image and updates on every colour click.
- **Deliberately still 3D:** The world, camp, props, weather and torches; non-horse animals (wolves, foxes, oxen) and wagons; and the existing 2D Canvas fallback. The authored rigs remain embedded only as hidden pose data for sprite state and as the offline source for the baked frames; they are never used as a visible fallback. Outfitter falls back to the procedural 2D preview, and battle falls back to procedural models, if the stack layer cannot initialise.
- **Preserved:** Riding physics, movement, aiming, collision, projectile/combat rules, AI, saves, Outfitter purchase logic, menus, audio, weather, trail events and touch controls are unchanged. Only the rider visuals and the overhead anchor offset were changed.
- **Sprite-stack runtime:** The slice rasteriser is the MIT-licensed runtime from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking), inlined into the single HTML. All frames were generated from the game's own licensed rider, horse, hat and saddle models. Full notes are in the parent archive's `Notes\BUILD_39_SPRITE_STACK_GAMEPLAY_AUDIT.md`.

Sprite details are baked with material IDs and normals; the in-game palette draws the current coat, pinto marking, armour, banner and hat colours through the stack renderer's cel lighting.

![Build 39 frontier landing screen](screenshots/build39-frontier.jpg)

![Build 39 sprite-stack riders in a campaign battle](screenshots/build39-gameplay.jpg)

![Build 39 Outfitter sprite-stack preview](screenshots/build39-outfitter.jpg)

![Build 39 Outfitter colours live on the sprite stacks](screenshots/build39-outfits.jpg)

![Build 39 wild herd horses as unridden sprite stacks](screenshots/build39-wild-horses.jpg)

![Build 39 commander with a pole banner in a level 10 fight](screenshots/build39-commander.jpg)

![Build 39 sprite-stack rider detail](screenshots/build39-sprite-detail.png)

## Build 38 — Frontier UI Redesign & Model Silhouette Backdrop
The menus were rebuilt around a single, calmer visual system while keeping every system underneath intact.

- **Splash & landing:** the oversized revolver emblem is gone. The title screen now sits over a clean sunset/mesa landscape with no rider silhouettes. The landing page is a compact top bar, one large current-ride card, a four-tile endless row and five short town links. Duplicate descriptions, headings, dots and corner ornaments were removed.
- **Riders:** a simple roster list with one primary `NEW RIDER` action and a small "More" row for Trail Guide, Import, Export and Settings.
- **Level select:** choose a territory from a ten-card rail, then a five-chapter range (1–10, 11–20 …) and ten levels at a time. The previous fifty-tile wall and long note blocks are gone.
- **Trading Post:** a two-pane layout with the item list on the left and a sticky live detail panel on the right. Rows show name, level and price; selecting an item reveals its description and stats in the detail panel. Outfitter keeps its live preview with a cleaner swatch grid.
- **Settings, guide, ledger, muster:** restyled into rounded cards and simpler controls; verbose introductions and notes were removed. The guide remains a chapter accordion.
- **Gameplay HUD:** panels were simplified to translucent rounded shapes without the dashed double outlines and stud corners. Layout, controls, information and gameplay logic are unchanged.
- **Backdrop:** the menu screens after the splash use a transparent WebGL silhouette layer on top of a simpler 2D sunset. Three silhouettes are built from the real rider/horse rigs: one large `Idle` hero and two distant `Gallop` riders, placed with an orthographic camera and drifting dust. The title splash intentionally shows only the landscape. When WebGL is unavailable, the classic drawn silhouettes are used on the menus.
- **Saddle fit:** the saddle and rider now attach to the horse's mid-back `Torso` bone instead of the tail/croup `Back` bone, moving the whole seat forward to the middle of the horse while keeping its previous height. They follow the mid-back through the gait.
- **Preserved:** all physics, movement, aiming, collision, save format, Outfitter logic, audio, weather, train/stampede events, achievements, 2D fallback and touch controls.

No new model assets were added. The interface loads **Barlow Condensed** from Google Fonts (SIL Open Font License) for labels, with the existing Bitter/Georgia fallbacks.

![Build 38 title screen](screenshots/build38-splash.jpg)

![Build 38 Trading Post](screenshots/build38-shop.jpg)

![Build 38 level select](screenshots/build38-levels.jpg)

![Build 38 gameplay HUD](screenshots/gameplay.jpg)

![Build 38 saddle fit on the mid-back](screenshots/build38-saddle.jpg)

## Build 37 — High-Res Pixel-Art Render
The 3D scene now goes through a high-resolution pixel-art render while keeping the rigged 3D models, independent aiming, gait animation and the full Outfitter underneath:

- **Render:** a virtual art grid at 960×600 on a 16:10 screen (600 lines high, width follows the display aspect), nearest-grid sampling, a 16-step colour palette, and depth-derived outlines around silhouettes. MSAA and the animated film grain are off for crisp sprite-like edges; the tilt-shift/bloom settings remain available.
- **Models:** the same Quaternius rider and horse, Poly by Google saddle and hat, and custom gear from Build 36. The rider now has short brown hair built from the head scalp: it shows under every hat and fully on the bare-headed style used by some enemies. Nothing needs a separate sprite sheet, so outfit colours, horse coats, bandana, hat variants, command banners, ghosting, death/runaway states and individual aiming keep working.
- **Outfitter:** the live preview is rendered at 320×224 with 16-step colour quantization and nearest-neighbour display, matching the new look.
- **Boot:** the old “Saddling up the imported horse and rider models…” cover is gone; the splash waits for the model preload with no loading message.

This is the pixel-art-render route: it is still the live 3D rigs under the render, not separate hand-drawn 2D billboard sprites. The 2D fallback artwork and the crisp HUD are unchanged.

![Build 37 pixel-art mounted ranger detail](screenshots/build37-ranger-detail.png)

![Build 37 rider hair detail with slouch hat](screenshots/build37-hair-detail.png)

## Build 36 — Character Model Redo
The procedural horse and rider were replaced with embedded, professionally authored open-source models from **Quaternius** (CC0) and **Poly by Google** (CC BY 3.0).

- **Rider:** Quaternius' assembled *quaternius_ranger* (Universal Base Characters + Modular Character Outfits: Fantasy Ranger + Universal Animation Library), adapted with the hood and pauldron removed, a riding lower-body pose baked in, the UAL aiming pose baked into the torso/arms, and a leather-and-bandana frontier recolour. The hat, bandana, gun mount, saddle blanket and command banner are fitted to the new skeleton; skin tone and rider coat use the existing palette.
- **Horse:** Quaternius' *Ultimate Animated Animals* horse, with its original **Idle**, **Walk** and **Gallop** clips blended by speed. Its mounted saddle and rider are parented to the horse's back bone, so the whole mount moves with the gait. Wild herds and the shrine horse use the same animated asset.
- **Tack and hats:** A Poly by Google **western saddle** and **cowboy hat** (CC BY 3.0) are rescaled, fitted and recoloured. The saddle blanket is trimmed low, narrowed and tucked under the leather saddle so it clears the rider's legs and no longer clips through them; the blanket, bandana and hat band carry the chosen banner colour.
- **Performance:** Mesh/material groups were merged (rider 10 meshes/11 primitives → 5 primitives; horse 8 materials → 3 primitives), the rider was simplified (about 28k → 11k triangles) and its textures resized to 512px JPEGs. The complete imported payload is about 1.73 MB before base64, keeping a test hunt near the old draw-call/triangle budget.
- **Preserved:** riding physics, boulder collision, top speed, controls, Aim Lock, day/night theme, tabbed Settings, icons, save format and the 2D fallback are unchanged. The Outfitter's live 3D preview now renders the imported model, and the 2D preview remains available without WebGL.

![Build 36 mounted ranger detail](screenshots/build36-ranger-detail.png)

Full asset sources, licences and modification notes are in the Credits section below, and in the parent archive's `Notes\BUILD_36_CHARACTER_MODEL_AUDIT.md`.

## Build 35
A realism and simplification pass on Build 34's models, with the Build 34 **physics and movement untouched**. The horse gets a slimmer anatomical body, a smoother skull and tapered jaw/face, a lighter muzzle and recessed nostrils, a ring noseband, cleaner mane tufts and refined ears, eyes and tail; the tack drops the saddlebags, bedroll and wide fenders, keeping a smaller saddle pad, girth, saddle, horn, cantle, stirrup leathers and correctly placed stirrups. The rider gets a proportioned chest and waist, buttons, belt, smaller head with eyes/nose/mouth, jointed arms, simpler trousers and boots with toes/heels and spurs, plus a creased slouch crown and smaller brim. The broad sashes, layered shirt/lapels, knee guards and chaps panels are removed for a cleaner silhouette; team colour remains on the bandana and saddle pad. Build 34's handling, Aim Lock, day/night Canvas Theme, tabbed Settings, three-colour icons, actual-model Outfitter preview and save format remain unchanged. The 2D fallback artwork is unchanged. Parent archive changelog has the full notes and verification.

## Controls

| Input | Controls |
|---|---|
| **Keyboard & Mouse** | `WASD` / Arrows ride · `Shift` spur · Aim with mouse, hold `Space` or Left-click to settle, release to fire · `F` / Right-click Cover · `G` Fan Fire · `C` or `1–3` load · `-` / `=` or wheel zoom · `Esc` pause |
| **Gamepad** | Left stick rides · Right stick aims · `RT` / `A` fires · `LT` / `B` Cover · `LB` Fan Fire · `RB` / D-pad load · `X` / `L3` spurs · `Y` looks back · `Start` pauses |
| **Touch** | Left stick rides · Right stick aims, hold to settle and lift to fire · Dedicated `COVER`, `FAN` and load buttons (customizable in Settings) |

**Aim Lock** is on by default for mouse, touch and gamepad; turn it off in Settings → Controls for precise manual aim.

## Play Locally

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, the base64-packed rider/horse/hat/saddle models and animation poses, the sprite-stack runtime and baked sprite frames, textures, Web Audio synthesis and all game logic live inside that single HTML file (about 5.4 MB). No assets are fetched at runtime apart from the optional Google Fonts. Saves are stored locally in your browser with JSON export/import support.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Sprite-stack runtime** — the slice rasteriser and normal-shaded cel renderer are from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) (MIT), inlined into Build 39; the licence text is preserved at `../Prototypes/Sprite_Stack/LICENSE-sprite-stacking.txt`.
- **Build 39 sprite frames** — all lower/upper slice stacks, material-ID maps and normal maps were generated from the game's own rider, horse, hat, saddle and custom hair/gear models below; no external sprite sheets were used.
- **Typography** — Rye, Bitter and Barlow Condensed, served through Google Fonts under the SIL Open Font License 1.1. Barlow Condensed was added for the Build 38 labels and controls.
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
- **Rider, horse and animation poses** — [Quaternius](https://quaternius.com) CC0 1.0: *Universal Base Characters*, *Modular Character Outfits — Fantasy (Male Ranger)*, *Universal Animation Library* and *Ultimate Animated Animals*. The supplied composed ranger was distributed in the [SceneView asset release](https://github.com/sceneview/sceneview) and built from those three Quaternius CC0 packs. The horse was obtained from Quaternius' [Poly Pizza page](https://poly.pizza/m/qvTrSG9pZF). We removed the hood and pauldron, baked the riding and aiming pose, simplified the mesh, resized textures and recoloured the outfit; CC0 requires no attribution but we credit it gladly.
- **Cowboy hat** — “Cowboy hat” by **Poly by Google** via [Poly Pizza](https://poly.pizza/m/aWzUlZtGLC0), CC BY 3.0. Rescaled, refitted, attached to the rider rig and recoloured.
- **Western saddle** — “Saddle” by **Poly by Google** via [Poly Pizza](https://poly.pizza/m/dSMm_V4sKNr), CC BY 3.0. Rescaled, refitted and recoloured; the texture was resized.
- CC BY 3.0 licence: https://creativecommons.org/licenses/by/3.0/ · CC0 1.0 licence: https://creativecommons.org/publicdomain/zero/1.0/
