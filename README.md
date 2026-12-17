# The Outlaw Trail — Build 39

A single-file mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback) and a high-resolution pixel-art world. In Build 39 every mounted rider, wild herd horse and shrine horse is drawn with **original hand-authored vector art** — thick ink outlines, flat cel shades and a warm poster palette. The open-source 3D rider/horse models and the earlier auto-carved sprite hull are no longer rendered or shipped in the game. Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail frontier landing screen](screenshots/build39-frontier.jpg)

## Highlights
- **Hand-Illustrated Rider Art:** Every live rider is an original vector character on a 2.5D rig: horse, saddle, blanket, rider coat, bandana, hat, arms and rifle are drawn from scratch with bold ink outlines and flat warm shading. Idle, Walk and Gallop animate legs, body, tail and mane; the horse keeps its heading while the rider's gun and rifle aim independently; four hat silhouettes, live Outfitter colours, pinto patches, boss scaling, team glow, shadows, ghosts and command banners are supported.
- **Frontier Redesign:** A calmer left-docked "field sheet" interface with larger type, generous spacing, fewer borders and one clear primary action per screen. The splash, landing page, riders roster, level select, Trading Post, Settings, Ledger, Trail Guide and muster screen were all reworked.
- **Landscape-Only Menus & Full-Width Landing:** The title splash and every menu now share the same clean sunset/mesa landscape with no rider silhouettes. The town landing and rider roster fill the draw area edge to edge, so there is no empty silhouette column.
- **High-Res Pixel-Art 3D Frontier with 2D Fallback:** The frontier itself is still rendered through a virtual pixel-art grid with a limited palette and depth-edge outlines, keeping the 3D tilt-shift camera, campfire glow, terrain elevation and remembered 3D/2D switch. The riders and horses are crisp illustrated characters over that world.
- **No Open-Source Models On Screen:** The Quaternius/Poly rider and horse rigs are no longer rendered in menus, battle, Outfitter, herds or shrines. The Outfitter shows an original hand-drawn Rider Card; wild and shrine horses use the same new vector horse art. The authored models remain embedded only as hidden pose data (and occasional hidden pose anchors); the visible fallback is procedural art.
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
- **Rider Card Outfitter Preview:** The Trading Post preview is a hand-illustrated 640×448 sunset rider card drawn live from the selected coat, pinto pattern, saddle/bandana, coat and complexion colours, with a subtle breathing idle. It replaces the raw enlarged gameplay sprite and the 3D model preview.

## Build 39 — Hand-Illustrated Rider Rebuild

The first Build 39 pass replaced the 3D riders with an auto-carved two-part sprite-stack hull. At gameplay scale it worked, but in a large preview it showed slice banding, noisy normal-shaded highlights and blobby anatomy. That hull, its ID/normal sheets and the MIT slice runtime were removed from the shipped game and replaced with original art:

- **RiderRig — original vector riders:** Hand-authored Canvas2D vector art in a Western poster/comic style: bold ink outlines, flat warm cel shades, warm rim light, shadows and dust. The horse, saddle, blanket, rider coat, bandana, hat, hair, hands and rifle are all original drawings; nothing is rasterised from a 3D model.
- **Heading, aim and gait:** The horse turns through the full 360° heading; near-vertical headings use a stable art-directed three-quarter view so the horse keeps a readable silhouette instead of collapsing to a thin front-on shape. The rifle and rider arm aim independently at the true `aimAngle`; the torso twists part-way toward the aim. Idle, Walk and Gallop animate all four legs, body bob, neck/head, waving tail and mane using the same speed thresholds and gait timing as `_horseGait`.
- **Live outfits and hats:** `riderLook()` colours drive horse coat, pinto patches, saddle leather, blanket/bandana, rider coat, hat, skin and gun immediately, so Outfitter changes show on the in-game rider. Slouch, wide, bowler and bare styles are drawn separately; boss/heavy scaling, team reds, glow, ghosted hidden enemies, ground shadows and commander/boss pole banners are preserved.
- **Rider Card preview:** The Outfitter's `LIVE PREVIEW` is now a 640×448 hand-illustrated card: a sun-and-mesa sunset, leather vignette, ground shadow, dust and a large left-facing horse and rider with a rifle. It is generated live from the selected coat, pinto, saddle/bandana, coat and skin colours, with a very subtle breathing animation. It is not a raw gameplay sprite and does not use a 3D model. A procedural 2D preview remains as a last-resort fallback.
- **Wild herds, shrine horse and runaways:** The same original horse drawing is used unridden for wild herds and the medicine-wagon horse (no rider or tack), and for the riderless bolting horse after a kill. Wild/shrine horses use their own gait and coat colours and keep clear of offscreen work. The tumbling corpse body is still intentionally replaced by dust + runaway horse.
- **Menus landscape-only:** All menus now use the splash's sunset/mesa backdrop; the 3D menu silhouette layer and the old drawn silhouettes are gone. The town landing and rider roster fill the draw area edge to edge, with no silhouette column.
- **No open-source models rendered:** Authored 3D rigs remain embedded only as hidden pose data (and are never used as a visible fallback; procedural art is the fallback). The Outfitter preview, menus, battle riders, herds and shrines all use the new art.
- **Still 3D:** Terrain, camp, props, weather, torches, wagons/oxen and non-horse animals. The 2D Canvas fallback is untouched.
- **Preserved:** Riding physics, movement, aiming, collision, projectile/combat rules, AI, saves, Outfitter purchase logic, menus, audio, weather, trail events and touch controls are unchanged. Only the rider visuals, preview and overhead anchor were changed.
- **Cleanup:** The old sprite-hull runtime and 56 ID/normal strips were removed from the single HTML (about 5.4 MB → about 3.7 MB). The original prototypes are kept under `Prototypes/` for history.
- **Original art:** The RiderRig and Rider Card illustrations were authored for this build. Older prototype art and the superseded sprite-hull pipeline remain under `Prototypes/` for reference.

![Build 39 frontier landing screen](screenshots/build39-frontier.jpg)

![Build 39 Rider Card Outfitter preview](screenshots/build39-outfitter.jpg)

![Build 39 hand-illustrated riders in a campaign battle](screenshots/build39-gameplay.jpg)

![Build 39 commander with a pole banner in a level 10 fight](screenshots/build39-commander.jpg)

![Build 39 wild herd horses drawn with the new art](screenshots/build39-wild-horses.jpg)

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

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, the base64-packed models, the inline RiderRig + Rider Card art code, textures, Web Audio synthesis and all game logic live inside that single HTML file (about 3.7 MB). No assets are fetched at runtime apart from the optional Google Fonts. Saves are stored locally in your browser with JSON export/import support.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **RiderRig + Rider Card art** — original hand-authored vector illustrations and Canvas2D rig created for Build 39 (source under `../Prototypes/Rider_Art/`). No external sprite sheet or stock illustration is used for the visible riders or preview.
- **Superseded prototype runtime** — the earlier sprite-hull experiment used the MIT-licensed runtime from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking); it is no longer part of the shipped HTML. Its licence and prototypes are retained under `../Prototypes/Sprite_Stack/`.
- **Typography** — Rye, Bitter and Barlow Condensed, served through Google Fonts under the SIL Open Font License 1.1. Barlow Condensed was added for the Build 38 labels and controls.
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
- **Rider, horse and animation poses** — [Quaternius](https://quaternius.com) CC0 1.0: *Universal Base Characters*, *Modular Character Outfits — Fantasy (Male Ranger)*, *Universal Animation Library* and *Ultimate Animated Animals*. The supplied composed ranger was distributed in the [SceneView asset release](https://github.com/sceneview/sceneview) and built from those three Quaternius CC0 packs. The horse was obtained from Quaternius' [Poly Pizza page](https://poly.pizza/m/qvTrSG9pZF). These rigs are no longer rendered in Build 39; their payloads remain embedded only as hidden pose data / fallback scaffolding. CC0 requires no attribution but we credit the authors gladly.
- **Cowboy hat** — “Cowboy hat” by **Poly by Google** via [Poly Pizza](https://poly.pizza/m/aWzUlZtGLC0), CC BY 3.0. Rescaled, refitted, attached to the rider rig and recoloured. Not rendered in Build 39.
- **Western saddle** — “Saddle” by **Poly by Google** via [Poly Pizza](https://poly.pizza/m/dSMm_V4sKNr), CC BY 3.0. Rescaled, refitted and recoloured; the texture was resized. Not rendered in Build 39.
- CC BY 3.0 licence: https://creativecommons.org/licenses/by/3.0/ · CC0 1.0 licence: https://creativecommons.org/publicdomain/zero/1.0/
