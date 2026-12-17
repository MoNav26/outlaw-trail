# The Outlaw Trail — Build 39

A single-file mounted Western gunfighting browser game built with embedded Three.js r169 (with automatic 2D Canvas fallback). **Build 39's final state restores the Build 33 flat-shaded low-poly rider and horse model set**, while keeping the gameplay, physics, interface and rendering enhancements added after Build 33. The imported open-source character models, the Build 39 sprite/vector art experiments and all model payloads added after Build 33 have been stripped from the shipped game. Ride across **10 frontier territories** against **10 named kingpins**, wield **4 period guns**, recruit an **8-trade posse**, and survive random trail events and dynamic weather.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail frontier landing screen](screenshots/build39-frontier.jpg)

## Highlights
- **Build 33 Model Set Restored:** Every mounted rider, wild herd horse, shrine horse and runaway uses the original Build 33 procedural low-poly horse, rider, tack, hat and gun models. The Build 34/35 model geometry, Build 36 Quaternius/Poly imports, Build 37 hair and Build 39 sprite/vector experiments are gone from the shipped file. No GLTF, GLB, texture-strip or imported-model payload remains in the game.
- **Real-Model Outfitter Preview:** The Trading Post's `LIVE PREVIEW` is back to the actual Build 33 3D model render (640×448), so horse coat, pinto patches, saddle/blanket, rider coat, hat and complexion update live from the selected outfit. It is not an illustration or an enlarged gameplay sprite. A procedural 2D preview remains the no-WebGL fallback.
- **Kept — Deeper Riding Physics:** The Build 34 surface-aware traction, speed-sensitive steering, acceleration/braking model, boulder collisions and acceleration-driven body lean/pitch are retained (`surfaceTraction`, `accelTarget` and the lean terms in the rider sync are still present).
- **Kept — High-Res Pixel-Art Render:** The Build 37 virtual pixel-art grid, limited palette and depth-edge outlines remain, as does the boot-cover removal. The Build 33 models are rendered through this current pipeline.
- **Kept — Frontier UI & Landscape Menus:** The Build 38 field-sheet interface, Build 39 landscape-only splash/menus and full-width landing/roster remain. There are no menu silhouettes (`#menuCanvas` is absent).
- **10 Territories & 10 Kingpins:** Progress across frontier territories from *The Big Grass* to *The Last Company*, each capped by a kingpin with a distinct combat trick.
- **5 Job Types & 4 Endless Modes:** Raid, Wagon Run, Bounty, Hold the Station and Burn Them Out campaign jobs, plus Range War, The Wagon Train, Bounty Hunt and Hold the Homestead.
- **4 Period Guns & Upgrades:** Lever-Action Carbine, Colt Revolver, Coach Gun and Sharps Buffalo Rifle, with eight upgrade lines, one-job provisions and five-tier posse training.
- **8 Posse Trades:** Rifleman, Shotgun Messenger, Dynamiter, Wolf Rider, Trick Rider, Sawbones, The Enforcer and Sharpshooter.
- **Dynamic Trail Events & Weather:** Railroads with passing trains, longhorn/buffalo stampedes, rival gangs, bounty hunters, thunderstorms, dust storms, fog and blizzards.
- **Procedural Soundtrack & Directional Audio:** Layered Web Audio frontier score that intensifies with combat, gun-specific reports, surface-aware hoofbeats and ambient wildlife.
- **Full Input Support:** Keyboard, mouse, gamepad and customizable touch controls, with an adaptive live layout.
- **Day/Night Canvas Theme & Tri-Colour Icons:** Flip the menus between dark leather and parchment Light Canvas themes from the main-page sun/moon button; 74 hand-drawn SVG icons use a restrained gold, rust and teal palette.
- **Aim Lock:** An optional general lock (on by default) snaps the sights to a nearby rider and leads a moving target; switch it off in Settings → Controls for precise manual aim.
- **2D Canvas Fallback:** If WebGL is unavailable, the game still boots into its complete 2D renderer. The 3D/2D view choice is remembered.

## Build 39 — Build 33 Model Restoration (Final)

The Build 39 line went through three rejected art directions: an auto-carved sprite-hull stack, then RiderRig vector riders with a Rider Card preview. All of them are removed from the shipped game. The final Build 39 is a surgical model rollback: **the model set is Build 33's, and non-model work added since Build 33 is kept.**

**Restored from Build 33 (exact procedural model code and animation):**
- `horseParts`, `hatParts`, `gunGeo`, `weaponKind`, `riderLook`, `riderBodyGeo`, `riderLowerGeo`, `riderUpperGeo`, `makeRider3`, `makeTorch`, `makeHorse3` — low-poly barrel/neck/head/legs, tack, hats, weapons, rider torso/arms/hat/face, pinto/sock colours, boss/heavy scale, ghost materials and torches.
- Build 33 single-pivot leg gait and gallop timing in `syncRider`, `syncHerdHorse`, `animDead` and the shrine horse; the Build 34 lean/acceleration terms in `syncRider` were kept.
- Build 33 `riderGone` / `animDead` / `setGhost`, so killed riders again pitch from the saddle and leave a tumbling corpse plus a bolting riderless horse.
- `makeShrine3` / `syncShrine` and `syncHerdHorse` for the medicine-wagon horse and wild herds.
- `outfitPreviewLook` / `outfitPreviewModel` / `ensureOutfitPV` / `outfitPreview3D` and `riderTop` (2.75× overhead anchor).

**Stripped from the shipped HTML:**
- The four Build 36 model payloads (Quaternius ranger/horse, Poly by Google hat/saddle), the 2.3 MB base64 GLTF block and the 54 KB GLTFLoader/SkeletonUtils bundle.
- All Build 36/37 imported-model code: skeleton handling, `_horseGait`, `_precomputeRiderFrame`, `_buildRiderHairGeo`, imported material tinting, `_newRider`, `_newSaddle`, `_mountRiderOnHorse`, `_buildMounted`, `_makeRider3New` / `_makeHorse3New`, `syncRiderNew` and the ghost/death `isNew` branches.
- Build 34/35 model geometry and two-joint knee legs (replaced with the Build 33 model set; Build 34 physics was not touched).
- Build 37 short hair (derived from the imported head; impossible without the imported model), Build 38 saddle mid-back transplant and live menu silhouettes.
- Build 39 sprite-hull runtime/assets, RiderRig, Rider Card, Outfitter card preview and the 2.2× sprite health-bar anchor. Prototypes remain under `Prototypes/` for history only.

**Kept after Build 33:**
- Build 34 riding physics, surface traction, collision and body lean/accel pitch.
- Build 37 high-resolution pixel-art renderer and boot-cover removal.
- Build 38 Frontier UI redesign, tabs, icon system and landscape-only layout.
- Build 39 full-width landing/roster, silhouette-free menus, settings/Aim Lock, 2D fallback, saves and all gameplay/combat/posse/weather/event systems.

**Result:** `outlaw-trail/index.html` is **1,272,805 bytes (about 1.27 MB)** — down from 3.73 MB — with only two inline scripts (Three.js r169 + game). No GLTF strings, no `GLTFLoader`, no `__OUTLAW_MODELS`, no `RiderRig` and no `OutlawSpriteLayer` remain. The Build 33 model set is rendered through the current Build 37 pixel-art pipeline; if an exact Build 33 renderer (without the pixel pass) is wanted, that is a separate rollback.

![Build 39 Build 33-model Outfitter 3D preview](screenshots/build39-outfitter.jpg)

![Build 39 Build 33-model riders in a campaign battle](screenshots/build39-gameplay.jpg)

> The Build 36–38 sections below document superseded imported-model builds. Those model payloads are no longer part of the shipped Build 39; the historical archives are retained for reference.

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
Open `index.html` in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, all procedural models, textures, Web Audio synthesis and game logic live inside the single HTML file (about 1.27 MB). No model or texture assets are fetched at runtime; only the optional Google Fonts are loaded externally when online. Saves are stored locally in your browser with JSON export/import support. The no-WebGL 2D fallback is built in.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Build 33 procedural models** — the rider, horse, tack, hats, weapons, wildlife and props are original flat-shaded low-poly code built for The Outlaw Trail and restored from the Build 33 model set. No imported character, horse, hat or saddle data is present in this build.
- **Typography** — Rye, Bitter and Barlow Condensed, served through Google Fonts under the SIL Open Font License 1.1.
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
- **Historical Builds 36–38 only** — those archived builds imported a ranger and animated horse from [Quaternius](https://quaternius.com) (CC0 1.0: *Universal Base Characters*, *Modular Character Outfits — Fantasy (Male Ranger)*, *Universal Animation Library*, *Ultimate Animated Animals*) and a "Cowboy hat" and "Saddle" by **Poly by Google** via [Poly Pizza](https://poly.pizza) (CC BY 3.0: https://creativecommons.org/licenses/by/3.0/). Those packs, their payloads, the GLTF loader and the derived hair were all removed from the shipped Build 39; the credits apply only to the retained historical archives and prototype images.
- **Superseded prototype art** — the sprite-stacking runtime experiment used the MIT-licensed runtime from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking); RiderRig and Rider Card were original vector art authored for the interim Build 39. Neither is part of the shipped game; sources remain under `../Prototypes/` for history.
- **Archived Builds 36–38** still contain the respective imported-model data and their original licence notices for reference; they are not part of the live Build 39.
