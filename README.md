# The Outlaw Trail — Build 39

A single-file mounted Western gunfighting browser game built with embedded Three.js r169 and a complete 2D Canvas fallback. The final Build 39 keeps the **Build 33 flat-shaded low-poly models as the source and silhouette**: the 3D view renders live riders and the Outfitter preview as **camera-locked stacked-cel sprites** (crisp cel shading, warm ink contour, rim light, baked contact shadows, **live outfit recolouring** through region masks), and the **2D view now renders a refined cel-shaded top-down frontier** using the same Build 33 wagons, oxen, riders, wildlife, shrine and props — with the top-down sprite-stack mode kept as an option. The 3D view, its stacked riders and Settings → Rider Style (`STACK` / `3D`, `?stacks=0`) are unchanged.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail frontier landing screen](screenshots/build39-frontier.jpg)

### 2D view is now a first-class art mode
- **Cel top-down 2D (default):** the 2D view draws cel-shaded top-down sprites baked from the Build 33 models — players/allies/enemies, full wagons, the 123 px Wagon Run wagon+oxen rig, camp ring, wild horses, wolves, foxes, trees, boulders, bushes, tall grass, the medicine-wagon shrine, and ink-drawn props/pickups — over a biome-tinted textured grass tile and a new tileable dirt road.
- **Both:** `?flat=stack` uses top-down slice stacks of the same models and the same boxes (wagon 28, rig 32, riders 32, horse 20, wolf 14, fox 10, shrine 32, trees 24/20, rocks 14/12, bush 10, grass 10); `?flat=old` restores the legacy 2D renderer. Default is cel; sizes are identical in both modes.
- **Scale & congruence:** 1 HL = horse+rider top-view length = 58 px @ camZoom 1; every 2D item is in the `ART2D` table and ×camZoom (0.82 in battle). Vehicles use a uniform 1.55× readability factor; oxen are the real Build 33 `oxGeo` pair + yoke at the 3D rig's own scale. Full audit: `Previews/2D_View_Refinement/SCALE_AUDIT.md`. 3D view untouched.

## Highlights
- **Stacked-Cel Rider Layer:** Live battle riders (player, allies, enemies, bosses/commanders) are baked from the Build 33 procedural rigs as camera-locked cel sprites — **8 headings, idle + 8 gallop frames, 4 hat styles**, separate lower (horse/tack) and upper (rider/gun) stacks, and independent aim by rotating the upper stack around its spine pivot.
- **Live Outfit Recolour:** Battle sprites use region masks for horse coat, blanket, rider coat/armour, skin, bandana and hat. Changing coats, saddle/bandana, coat or complexion changes the rider in battle (and in the Outfitter preview) via palette luminance mapping, not fixed team recolours. Hats follow each rider's actual `hatStyle`.
- **Outfitter Stacked-Cel Preview:** The Trading Post `LIVE PREVIEW` is a live on-demand bake from the current Build 33 model — cel palette, ink/rim, 24-band stack composition, 640×448 — with a `STACK`/`3D` toggle and `?preview=3d` override. 2D preview remains the no-WebGL fallback.
- **Settings → Rider Style:** `RIDERS: STACK` (default) or `RIDERS: 3D`; `?stacks=0` also forces the original Build 33 3D riders. The 3D path is automatic if the stack atlas has not loaded.
- **Clean file:** 2,983,042 bytes (~2.98 MB), five inline scripts (Three.js r169; 0.92 MB gameplay stack atlas; 2D art base assets ~0.48 MB; 2D cel assets ~0.22 MB; game). No imported GLTF/GLB model payloads, no GLTFLoader, no RiderRig/sprite-hull strips. The 200-frame atlas consists of 200 colour frames + 200 region masks (200×200 bake cells, cropped).
- **Kept — Build 34 physics:** surface-aware traction, acceleration/braking, boulder collisions and acceleration body lean/pitch.
- **Kept — Build 37 pixel-art render:** virtual pixel grid, limited palette and depth-edge outlines.
- **Kept — Build 38/39 UI:** Frontier field-sheet interface, landscape-only menus, full-width landing/roster with no silhouette column, themes, icons, Aim Lock and tabbed Settings.
- **Scope:** In the 3D view, wild herds, the shrine horse, corpse tumble and bolting runaway horses are still the Build 33 3D models. Torches at night are 3D only. Boss/commander banners and the four hat silhouettes are baked into the upper stack. In the 2D view those animals/shrine now use cel top-down (or stack) art from the same models; the eagle stays a shadow silhouette, projectiles and HUD unchanged.

## Build 39 — Build 33 model set + stacked-cel gameplay layer

Final Build 39 keeps the requested Build 33 procedural model set and adds the approved sprite-stack look:

**Restored from Build 33:** `horseParts`, `hatParts`, `gunGeo`, `weaponKind`, `riderLook`, `riderBodyGeo`, `riderLowerGeo`, `riderUpperGeo`, `makeRider3`, `makeTorch`, `makeHorse3`, `legGeo`; Build 33 single-pivot leg gait/timing; Build 33 `setGhost`, `riderGone`, `animDead`; `makeShrine3`/`syncShrine`, `syncHerdHorse`; Build 33 `outfitPreviewLook`/`outfitPreviewModel`/`ensureOutfitPV`/`outfitPreview3D` and `riderTop`.

**Stacked-cel layer (final):**
- Baked from the Build 33 rig at PITCH 55°, orthographic, 8 headings; lower stack has idle + 8 gallop frames; upper stack has 4 hats × 8 headings. Geometry sets: player, ally, enemy, boss/commander. `outfitPreviewModel`/`riderBodyGeo` etc. remain the single source — no hand-redrawn anatomy, no imported assets.
- **Live recolour:** each colour frame ships a region-ID mask (horse, blanket, armour, skin, bandana, hat). Runtime maps base luminance to the rider's actual `riderLook()` colours; region masks are applied on demand and cached per look. Allies/enemies now show their real randomized coat/armour/skin/bandana/hat colours; the player's selected Outfitter colours update in battle.
- **Aim:** upper stack rotates in 2D around the baked spine pivot by `aimAngle − angle`; lower stack follows heading/gait. Boss/commander look carries the baked banner and 1.35× scale; heavy riders 1.12×; ghost alpha and 2D contact shadows.
- **Outfitter:** live stacked-cel bake from the current selected look, 640×448, `STACK`/`3D` toggle; live colour updates; 2D fallback.
- **Safety:** 3D fallback via Settings or `?stacks=0`; images load asynchronously and 3D stays visible until the atlas is ready; death path keeps 3D tumble + runaway; no-WebGL boot remains clean.

**Known limits (deliberate Phase 1B):**
- Wild herds, shrine horse, corpse tumble and bolted runaway horses remain 3D; torches/team glow are not drawn on stack riders.
- Weapon geometry is the baked set per geometry class (player rifle, ally rifle, enemy pistol, boss longrifle); a player carrying another gun keeps the rifle silhouette. Pinto/sock markings are not masked yet — coats are solid recoloured.
- Aim is a 2D upper-stack rotation, not baked aim sectors; extreme angles are approximate.
- The Outfitter runtime bake is slow under headless SwiftShader (~8–13 s); real-GPU timing wasn't measured. Gameplay draws two images per rider plus cached recolours.

![Stacked-cel gameplay — campaign battle](screenshots/build39-gameplay.jpg)

![Stacked-cel gameplay — commander fight](screenshots/build39-commander.jpg)

![Build 39 Outfitter stacked-cel preview](screenshots/build39-outfitter.jpg)

![2D view — cel top-down campaign](screenshots/build39-2d-view.jpg)

![2D view — Wagon Run with cel wagon+oxen rig and new road](screenshots/build39-2d-wagon-run.jpg)

![2D view — staged showcase of wildlife, shrine, pickups and props](screenshots/build39-2d-showcase.jpg)

> The Build 36–38 sections below document superseded imported-model builds. Those model payloads were removed from the shipped Build 39; the historical archives are retained for reference.

## 2D view art pass (Build 39 addendum)

The flat 2D Canvas view was rebuilt as a cel top-down frontier while the 3D view stays exactly as delivered.

- **Terrain:** 512² biome-tinted grass tile (periodic mottling, blade clusters, flowers) tiled in world space; tileable cel dirt road strip for Wagon Run (112 px wide, 28 px wheel-gauge ruts, pebbles, grass verge, anchored under the wagon); stamped camp clearing, ruts/hoofprints, campfire, flag.
- **Models from Build 33:** cel top-down players/allies/enemies with heading and health bars; full wagon 90 px; defence rig 123 px (wagon + yoke + two real `oxGeo` oxen, 32-slice stack option); camp wagons 54 px (0.60× full, matching `makeCamp3`); wild horses, wolves, foxes, medicine-wagon shrine, boulders, broadleaf/pine, bushes and tall-grass cover; lone-tree/shrub props and redrawn firepit/wheel/bones/ovoo; cel gold coins and powerup crates.
- **Scale & congruence:** 1 HL = horse+rider top-view length = 58 px @ camZoom 1; every item has a documented px size in the `ART2D` table and is multiplied by `camZoom` (0.82 in battle). Uniform 1.55× vehicle readability factor over raw 3D lengths; oxen keep the rig's model scale; camp wagons 0.60× full; rider heading offset exact; cel and stack use the same boxes. Full table: `Previews/2D_View_Refinement/SCALE_AUDIT.md`.
- **Switches:** default 2D view = cel top-down; `?flat=stack` = top-down stacks; `?flat=old` = legacy 2D. 3D view and its stacked riders unchanged (verified `flatArtOn()=false`, stacks active).
- **Files:** 2D assets are embedded inline; local build 2,983,042 bytes / five inline scripts. `node --check` passes all scripts; campaign, Wagon Run, showcase, legacy 2D, 3D and no-WebGL boot produce no page errors or console warnings.
- **Known limits:** eagle remains a soft shadow silhouette; projectiles/arrows/HUD unchanged; 2D view stacks are static top-down poses (no multi-frame gait); the 2D map's special pickups/powerups use redrawn cel icons, not 3D models. The 3D view's own limits above still apply.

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
Open `index.html` in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, the 0.92 MB stacked-cel atlas, all textures, Web Audio synthesis and game logic live inside the single HTML file (about 2.26 MB). No model or texture assets are fetched at runtime; only optional Google Fonts load externally. Saves use local browser storage with JSON export/import. The no-WebGL 2D fallback is built in.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Build 33 procedural models + derived stacked-cel frames** — original flat-shaded low-poly horse/rider/tack/hat/gun code created for The Outlaw Trail; all stacked-cel frames and region masks are derived from those models. No external sprite sheet or character model is used.
- **Typography** — Rye, Bitter and Barlow Condensed via Google Fonts (SIL Open Font License 1.1).
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
- **Historical Builds 36–38 only** — those archived builds imported a ranger/horse from [Quaternius](https://quaternius.com) (CC0 1.0) and a "Cowboy hat"/"Saddle" by **Poly by Google** via [Poly Pizza](https://poly.pizza) (CC BY 3.0). Those packs, their payloads, GLTF loader and derived hair were removed from shipped Build 39; the credits apply only to the retained historical archives.
- **Superseded prototype art** — the sprite-stacking runtime experiment used the MIT-licensed runtime from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking); RiderRig and Rider Card were original vector art authored for the interim Build 39. Neither is part of the shipped game; sources remain under `../Prototypes/` and `../Previews/` for history.

