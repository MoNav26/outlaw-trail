# The Outlaw Trail — Build 39

A single-file mounted Western gunfighting browser game built with embedded Three.js r169 and a complete 2D Canvas fallback. The final Build 39 keeps the **Build 33 flat-shaded low-poly models as the source and silhouette**: the **3D view and Outfitter preview use the original Build 33 3D models** (low-poly riders, wagons and oxen, cel/in-game presentation), and the **2D view renders a refined cel-shaded top-down frontier** from the same wagons, oxen, riders, wildlife, shrine and props — with top-down sprite-stack mode kept as an option. The camera-locked stacked-cel rider layer in the 3D view and the stacked Outfitter preview were removed on 18 Dec 2026; the 2D stacks are a separate 2D-only feature.

**▶ Play in your browser:** https://monav26.github.io/outlaw-trail/

![The Outlaw Trail frontier landing screen](screenshots/build39-frontier.jpg)

### 2D view — one combined mode (18 Dec 2026)
- **Two views only: 3D and 2D combined.** Settings → View and Pause → View offer **3D** (original Build 33 models) or **2D** (combined). The 4-way Vector/Cel/Stack selector is gone; `twoDStyle`, `?flat` and `outlaw_2d_style` no longer change the view. 2D persists via `outlaw_view=2d`.
- **Landscape from the cel/stack art:** world-sticky textured grass tile, world-anchored cel road strip (112 px), cel scatter trees/rocks/bushes, map boulders and grass cover. The new frontier landscape is kept as-is.
- **Models from the original 2D vector art:** player, posse, enemies, horses, camp ring + wagons + fire/flag, wagon + ox team, wild herds, wolf packs/wolves, foxes, healing shrine, gold pickups, power-ups and props all use the old vector draw code. The cel/stack early-return branches for those entities are bypassed (the old cel draw helpers remain in the file but are unused).
- **Brought to scale:** vector models are scaled to sit with the cel landscape — riders ×1.45, wagons ×1.35, wild herds ×1.35, packs/wolves ×1.25, fox ×1.3, shrine/pickups/props ×1.2; camp rings stay at gameplay radius. Scale reference stays 1 HL = horse+rider 58 px @ camZoom 1 for the cel landscape; vector riders now read at ~45–55 px next to it.
- **Unchanged:** 3D view; landscape sizes; collision; HUD; the rest of the frontier. See `Previews/Build_39_Combined_2D_and_Gunbelt/combined-2d-board.png`.

### UI/UX pass (18 Dec 2026) — one board, fewer buttons, no scroll
- **All menus contained on one grid**: a shared fixed board (max 1420×880 inside 96vw/94dvh), CSS-grid cards, one top bar, no inner scroll areas. `fitUX()` measures overflow after every screen/resize and scales only if a screen cannot fit; at 1280×800+ every menu renders at 1.00 with no scroll. Tested 1920×1080, 1440×900, 1366×768, 1280×800, 1024×640, 900×600 and 768×1024 — document scroll never exceeds the viewport.
- **Trading Post consolidated into one till**: no tabs — Outfitter live 3D preview + every swatch, Armory (4 guns), Gunsmith (8 upgrades), Saddlebags (4 provisions) and Posse size + all 8 training rows are visible and purchasable on one page.
- **Settings is one board**: View & Display · Audio · Controls · Feedback · Almanac & Data (+ Touch on touch devices); no Audio/Display/Controls tabs; Import/Export moved here. Original 4-way View choice has since been collapsed to **3D / 2D combined** (see above).
- **Ledger + Trail Guide → Almanac**: territories, horse record, all 28 deeds in a 3-column grid and a 6-card field guide on one screen.
- **Camp simplified**: Continue/Trail hero, 4 endless rides, two town tiles (Trading Post · Almanac), topbar Riders + Settings, and a Trail So Far strip. Roster, Levels, Muster and Pause follow the same grid; job/boss/name/delete dialogs inherit the contained frame.
- **Classic Vector 2D restored** (this pass) and then merged into the single combined 2D view — vector models on the cel landscape. The UI board is the historical phase-1 record: `Previews/UI_UX_Pass/README.md`, `Previews/UI_UX_Pass/ui-pass-board.png`.

### 3-gun belt + per-gun ammo + fixed 4th weapon: Dynamite (18 Dec 2026)
- **Carry up to 3 guns.** `Save.carried` (1–3 owned ids) + active `Save.gun`; old saves migrate to their current gun, fresh saves start `['carbine']`.
- **Per-gun ammo types (fixed):** each gun fires its own round and there is no ammo switching — **Carbine → Rifle Round**, **Revolver → Revolver Round**, **Coach Gun → Buckshot**, **Sharps → Buffalo Round**. Switching guns brings that gun's native round; a battle opens on the gun in hand with its native round.
- **Dynamite is the fixed 4th weapon option:** always available, not a belt slot and not counted in the 3-gun limit; its sticks are limited (upgrade + provision + pickups). Selecting it arms a throw; when the last stick is spent it automatically returns to the gun's round. Switching guns while Dynamite is armed returns to the gun's round.
- **Switch:** **1–3** = belt guns, **4** = Dynamite (fixed); **C** cycles weapons (belt guns + Dynamite); **Z / X / V** also pick belt guns; or click the HUD weapons row (tap it on touch). Touch LOAD opens a 4-option weapon wheel / tap cycles. **Tab no longer cycles** (it does nothing during a fight; number keys, C, Z/X/V and HUD clicks remain).
- **HUD:** gun board shows the current weapon + its `AMMO · <round>` line, and a four-column row — `1 CARBINE · 2 REV · 3 COACH · 4 DYN×N` — with the active option gold. The 3D gun mesh swaps (rifle/revolver/coach/longrifle), damage and cooldown update immediately.
- **Trading Post Armory:** 3 belt slots above the gun rows (click = in hand), **CARRY / DROP** on owned guns, **FULL** at 3; buying a fourth stores it until a slot frees. A **Fixed 4th weapon: Dynamite** line sits under the belt; each gun row names its native round. Last gun protected; dropping the active gun falls back to the first carried.
- **Verified:** 1–3 gun picks, 4 Dynamite, C cycles all four (and skips Dynamite at 0 sticks), Tab does nothing, HUD 4th-slot click; last-stick auto-return and no-stick guard; Coach fires Buckshot (type 1), others native (type 0); damage values Sharps 41.6 · Coach 32 · Carbine 16 · Revolver 9.92; 3D mesh swap; touch LOAD cycle 0→1→2 and tap board→3 (Dynamite). Shop fit 1.00 at 1280×800; 0.828 at 1024×640; no scroll. No page errors or warnings in tests. See `Previews/Build_39_Weapon_Options/README.md`.

### Multi-agent bugcheck & optimization (18 Dec 2026)
Four independent read-only audits ran in parallel — cross-platform/input, gameplay/save/weapons, UI/HUD/visual/accessibility and performance/load/memory. Reports: `Notes/MULTI_AGENT_AUDIT_2026-12-18/` (`CROSS_PLATFORM.md`, `GAMEPLAY_SAVE.md`, `UI_VISUAL.md`, `PERF_OPTIMIZATION.md`, `SUMMARY.md`).
- **Fixed — cross-platform:** legacy 1.28× large-screen zoom no longer clips new menus at ≥1700×950; compact viewports no longer shrink menus to 1.5–2 px — a readable **contained scroll fallback** activates below 1120 px width or 700 px height (document still never scrolls; ≥1280×800 stays 1.00 scale, no scrolling); 1920 HUD belt labels no longer collide (`CARB/REV/COACH/DYN`); touch 4-weapon wheel is now a clamped 2×2 grid with underlying buttons hidden while open; portrait auto-landscape tap opens Pause → Settings instead of dead-ending; gamepad D-pad down now reaches belt gun 3; viewport pinch-zoom enabled; toast `aria-live`, canvas labels.
- **Fixed — gameplay:** `C`/cycle skips Dynamite when out of sticks (no dead-end); tutorial burn step restocks Dynamite so the lesson can always be finished; updated stale controller/help docs.
- **Optimized:** removed unused base/cel model textures (base keeps `tile` + `road`; cel keeps 6 landscape images) = −445 KB; converted the 6 cel PNGs to WebP q85 = −75 KB; removed 12 unreferenced cel-model helpers + helpers = −~14 KB. Final **1618292 B / gzip9 520,232 B** (was 2,070,052 B / 901,253 B gzip); decoded images 30→8, image bytes 528,316→195,007; local image-ready time ~1,069→~600 ms and first rAF ~890→~430 ms (perf report). No leaks found over 20 battles; 2D mean ~56 fps software GL.
- **Verified after fixes:** menu sweep 844×390 to 1920×1080; no document scroll; 3D/2D battles; touch wheel/release; C at 0 sticks; tutorial restock; portrait tap→Pause; no page errors or warnings. Full evidence in the reports.

### Minimap items + continuous scaled waves + C-cycle weapons (18 Dec 2026)
- **Minimap item layer:** the top-right minimap now plots every dropped pickup as well as terrain/actors: **gold pickups** as bright gold coins and **powerups** as coloured diamonds (med green, dynamite powder orange, gust blue, hot-shot orange, reinforced steel, gold/escort gold), alongside yurts, wagons, shrines, wild herds, enemies, allies and the player. Expired/collected pickups are skipped.
- **Wagon Run no longer stops spawning after a fixed number of waves.** Campaign and endless Wagon Runs keep sending riders **until the wagon reaches the end** (campaign) or is lost (endless); `escortWaveCap` is no longer applied. If the road is cleared, the next wave is brought forward (≤ ~1.5 s) so the run never goes empty while the wagon rolls. If the wagon reaches the end, the job still wins immediately (verified).
- **Wagon waves now reflect posse size & level:** wave count = `max(3, round(min(16, 3 + floor(waveCount*0.72) + max(0, allies-2)) * jobScale))`, with enemy stats from `levelStats(currentL())` (endless escort level rises with waves: 10 + wave*4) and existing per-ally HP/DMG scaling. Verified wave-1 count with 2 vs 8 posse: **3 vs 9**; wave 21 still spawns (16 riders, no cap).
- **Other modes:** Range War, Homestead, campaign Station and Wagon Run bring the next wave forward when `enemies.length===0` (≤ ~2 s) instead of waiting out the full timer; existing level/posse HP/DMG/count scaling retained. **Bounty Hunt** guard count now scales with posse and level: `min(24, 13 + max(0, allies-2)*2 + floor(max(0,currentL()-50)/140))` (verified 14 enemies with 2 posse vs 25 with 8).
- **Controls (18 Dec):** **C** now cycles all weapons (belt guns + fixed Dynamite; skips Dynamite when out of sticks); **Tab is no longer a cycle key** and does nothing in a fight; **1–4** still select belt guns 1–3 / Dynamite; Z/X/V remain; gamepad RB cycles weapons (D-pad picks).
- **Verified:** C cycles coach→Dynamite→carbine→revolver→coach and skips Dynamite at 0 sticks; Tab leaves the weapon unchanged and keys keep working; endless escort clear→next wave in 2.2 s; waveCount 20→21 spawns beyond the old 5–8 cap; campaign escort at wave 41 still spawns; hunt/hill/station accelerate after clear; campaign escort reaches the end → VICTORY; minimap gold coins + coloured powerup diamonds visible; no page errors/warnings. Warm-up timers unchanged for non-cleared roads.

### Readability / 100%-zoom scaling pass (18 Dec 2026)
- **No more 7–9px copy:** type scaled up across all menus — body 10–13px, labels ≥9.2px; menu min 10.4, shop 9.2, levels 9.8, muster 9.5, settings 9.4, almanac 9.7–10; buttons/headings raised proportionally. Shop stat lines are single-line with ellipsis (full native tooltips); almanac deed descriptions show at ≥1500×800 and remain in tooltips below that.
- **Proper bounds & margins:** UX board is `min(1720px, 100vw−32px) × min(1020px, 100dvh−28px)` and **centered** (previously left-aligned; 1920×1080 now `[100,30,1720,1020]`, 1366×768 `[16,14,1334,740]`, 1280×800 `[16,14,1248,772]`).
- **Non-scrolling desktop:** 1920×1080, 1728×972, 1536×864, 1440×900, 1366×768 and 1280×800 fit **1.00 with no zoom, no clipping, no document scroll** on all seven primary menus. 1366×650 / 1280×720 use a CSS-zoom fit (0.86–0.96) with natural-height layout (not transform clipping), centered and no scroll. <1060px wide or <600px high keeps the contained scroll fallback.
- **No clipping:** Settings/Almanac rows use `max-content`, shop cards `flex:0 0 auto`, so cards grow instead of cutting text; previously clipped Settings/Almanac are fixed. Settings compacted to fit 1366×768 at 1.00.
- **Verified:** 11 viewport classes × 7 screens — clip count 0 at every size, document scroll false; zoomed click works; 2D battle error-free; no console warnings/errors. Screens: `Previews/Readability_Pass/` (before/after 1366, 1920 menu/shop).

### Centered splash + view-matched outfitter preview (18 Dec 2026)
- **Splash/main title centered:** the splash board, kicker, `THE OUTLAW TRAIL` lockup, tagline, RIDE OUT button and hint are centred horizontally and vertically (previously left-aligned at x≈12–16 because the desktop overlay used flex-start). Title font `clamp(38px, min(8.4vw,15vh), 94px)` keeps the two-line lockup and fits 844×390 without overflow. 1920 title box centred at x=960; 1366 title centred at x≈683.5.
- **Outfitter / Trading Post preview follows the view:** with **2D** selected, the Rider & Outfitter preview draws the **2D vector rider** (same `paintHorse` + rider parts/outfit colours as the 2D game, now with vignette/shadow and a larger tilted composition); with **3D** selected it stays the 3D diorama. Kicker and alt read `2D LIVE PREVIEW` / `3D LIVE PREVIEW` and `2D vector preview…` / `3D preview…`. Swatch previews update the 2D image live; verified 2D/3D data URLs differ and no errors. Screens: `Previews/Splash_And_2DPreview/`.

### Fire Mode toggle: Hold & release vs Hold to fire (18 Dec 2026)
- **Settings → Controls → Fire Mode** now clearly switches **HOLD & RELEASE** ↔ **HOLD TO FIRE** (was labelled “TAP TO FIRE”); the row description updates to the active behavior. Also added a **two-option FIRE MODE toggle in Pause** (next to the VIEW toggle) with the current selection highlighted. **In a fight, press `H` to toggle fire mode instantly** — a toast confirms `HOLD TO FIRE — keep firing while held · H to switch` or `HOLD & RELEASE — settle, then release to fire · H to switch`; `H` is ignored in menus and pause, and toggling persists.
- **Hold & release** (default): hold to settle a truer shot, release to fire. **Hold to fire**: first shot on press (0.62 charge) and keeps firing while held — faster, wilder, weaker; release stops. The existing `tap` auto-fire-on-hold branch (already used by touch) now applies to mouse, Space/click and gamepad RT/A too; labels, Guide, Settings help and the adaptive Tutorial prompt all say **Hold to fire**.
- **Verified:** Settings row, Pause toggle and **H hotkey** all persist the mode; H toggles with toast and is a no-op in menu/pause; HOLD TO FIRE mouse = 3 shots during a 1.6s hold, none after release; Space hold fires repeatedly; HOLD & RELEASE = 0 while holding, 1 on release (charge 1.0); Pause stays paused and fits 1920/1366/1280×800/1366×650 with zero clipping. Screens: `Previews/Fire_Mode_Toggle/`.

### Mobile UX pass v2 — compact & tabbed (19 Dec 2026; replaces oversize v1)
**Feedback on v1 (`5e64d40`): "mobile is too scrolly and big. very unintuitive."** A four-auditor multi-agent UX pass (mobile IA/scroll, touch density/HUD, cross-platform/input, accessibility/perf/copy) + a four-auditor verification round drove v2; reports: `Notes/MOBILE_UX_PASS_2026-12-19/` (reports + `verification/`). Previews: `Previews/Mobile_UX_Pass_v2/`.
- **Tabs instead of 4-page documents (touch/coarse devices only; desktop one-page boards kept):** Trading Post → **Guns · Gunsmith · Bags · Posse · Outfit** (default Guns; five tabs fit one row at 390); Settings → **Display · Controls · Audio · Data**; Almanac → **Deeds · Guide · Record** (28 deeds in 2-col, 3-col ≥520px, tap/Enter expands description; touch-specific guide text); Muster → **Riders · Ride order · Ride out** (2-col trades); Pause → **Ride · Options** with Resume bar on Options. Real ARIA tablists/tabpanels (roving tabindex, arrows, aria-selected/controls), sticky under the topbar; desktop tabs hidden, all panels visible, 5-card Trading Post untouched.
- **Measured scroll (height ÷ client height) — v1 → v2:** at **390×844**: menu **1.23→1.00**, shop **4.15→1.00 on every tab** (689–826px), settings **3.07→1.05/1.10** (Display/Controls), almanac **3.71→1.17** Deeds (1.03 Guide, 1.00 Record), muster **2.02→1.00 every tab**, levels **1.25→1.03**, roster **1.07→1.00**, pause **1.07→fits**. **320×568:** menu 2.31→1.08, shop 7.21→1.33–1.56, settings 5.49→2.04–2.22, almanac 5.98→2.04, muster 3.19→1.06–1.36, levels 1.96→1.64. **844×390:** menu 1.84→**1.00** (341px), shop 6.40→**1.26–2.05**, settings 4.97→1.97–2.20, almanac 4.10→1.93, muster 2.98→1.00–1.40, levels 2.35→1.67, pause 2.24→**1.24**, roster 2.16→1.00. **1024×768 touch:** shop 2.40→1.00–1.07, settings 2.28→1.00–1.16, almanac 1.48→1.00; **1366×768 touch:** shop 1.70→1.00–1.07, settings 2.03→1.00–1.16, roster 1.08→1.00. 568×320 (tiny landscape) improved too: shop 10.7→1.7–1.8, settings 7.2→2.6–2.9, almanac 9.1→2.4, levels 3.1→2.2, menu 2.7→1.0.
- **Density calibrated, not shrunk into illegibility:** display type 24–34px (was 42), compact cards 10/11px padding, item rows 44–58px (were 66–94), 44px tab/controls/targets, swatches 44px horizontal rails (was 6 rows of 46–58px grids), outfit stage 106px (was 190), belt 3-col (2-col ≤360; labels `SLOT 1 · IN HAND`), settings rows 46–63px, 11px touch floor, inputs ≥16px. Focused landmark/label tokens, no tiny 7–10px copy in menus.
- **Scroll retention fixed:** all four re-rendering screens now forward `keepScroll` and the wrapper restores it after re-render (was forced to 0 on every action). Verified: Gunsmith buy scroll 279→279 & tab kept; Aim Lock toggle 60→60; Muster Rider 4 → Sawbones scroll 142→142 and **Rider 4 stays selected** (was reset to Rider 1); territory/difficulty 100→100. Keyboard focus restored; deep swatch preview auto-reveals its apply bar (770–837 in 844).
- **Cross-platform & input parity:** Pause→Settings→Data→Deeds→Back→Settings→Back now returns to **Pause** (was silent Camp); Roster has a **CAMP** back + visible `RIDERS` chip; Esc/B work on Shop/Levels/Muster; gamepad defaults Menu→CONTINUE, Pause→visible Resume, **A in Pause resumes** (was Roster), Muster→RIDE OUT; 5-rider roster auto-fit grid (3/2-col) with 44×44 icons; **hybrid touchscreen laptop Settings no longer zooms** (.790→1.00 at 1366×768; H-1366×650 .668→.865, no TOUCH card); fitUX floor .84, touch-like overflow scrolls instead of shrinking; **820/834 cliff removed**; 1024 touch gets tabs (no 3-col dead zone); 1280–1920 fine desktop still 1 page @1.00, 1366×650 `.862/.865`, one-page Trading Post/no tabs; 1024×768 fine fallback gets a working sticky topbar.
- **Touch HUD/controls:** AIMS-ONLY FIRE/LOAD no longer overlap (aim cluster shifted; centres 60px @844, 55.9px @568; nearest-centre hit test); quick FIRE tap now fires in Hold to Fire and hold repeats; LOAD tap cycles, hold opens wheel, drag-to-centre/outside **cancels** (was cycling), objective/condition hidden behind the wheel, "SWITCH LOAD" heading + cancel hint, tutorial teaches hold+drag; layout editor bar 44px one row @844, pause ghost auto/never blocked, slider labelled + 16px, drag persists; rotate copy now "tap to open Pause — Settings is inside" + SR status. HUD micro-labels left at v1 sizes.
- **Accessibility (a11y auditor 11/12 → fixed):** light sticky topbar now light (`rgb(241,229,207)`, CAMP 8.48:1); light gold controls 4.96:1 (`--on-gold #fff7e6`); headings/main/aria-labelledby + live screen announcements + h1 focus; contextual names on all buy/equip/unequip/train buttons and category-qualified swatches (`Preview Black — Horse Coat`), roster `Play as <name>`, level tiles `Level 2, RAID, 0/3 stars — locked`; aria-pressed on difficulty/territory/chapter/view/fire-mode; locked territories disabled + LOCKED; layout slider named; `touch-action: pan-y pinch-zoom`; safe-area-aware max-height; menu copy de-jargoned ("no tabs"/"one grid" removed), DROP/CARRY → UNEQUIP/EQUIP, touch-aware hints/guide/pause text.
- **Verification:** 4 post-implementation auditor passes: touch density/HUD **PASS** (no P0/P1); cross-platform/input **PASS** (189 cells 0 clip/overlap/offscreen; desktop 1 page @1.00; hybrid no zoom; Esc/B + gamepad + A-in-Pause); mobile IA/scroll **PASS** (390 & 1024 fixed; only 320/landscape residual multi-screen); a11y/perf/copy 11/12 → swatch P1 fixed. My own touch audit: 12 viewports × all tabs/screens, 0 clip/overlap/offscreen, min font 11, targets <40 = 0; 0 errors/warnings. **Residual limits:** tiny 320×568 and short landscape still need ~2 screens in worst tabs (568×320 settings 2.6–2.9; 844×390 settings 2.0–2.2; Outfit 2.0); HUD micro-labels left unchanged; hybrid stays desktop density.
- Local **1,618,292 B / gzip 520,232 B**; 4 inline scripts; live **01f36b2** verified: raw+Pages **1,609,032 chars** — 390 menu 1.00, shop/outfit 1.00, settings Controls 1.10, almanac 1.18; 844 landscape menu 1.00; 1366 desktop 1.00 with 5 cards and no tablist; no errors/warnings. Previews: `Previews/Mobile_UX_Pass_v2/` (before/after board, 390 all tabs, 320, 844 landscape, light, pause, HUD/wheel/AIMS/layout, rotate).

## Highlights
- **Per-gun ammo + fixed Dynamite 4th weapon (18 Dec 2026):** every gun has its own fixed round (Rifle / Revolver / Buckshot / Buffalo); Dynamite is the always-available, fixed 4th weapon — not an ammo type and not counted in the 3-gun belt. Switch with 1–3 (guns), 4 (Dynamite), C (cycles weapons), HUD click/tap or touch wheel. `Previews/Build_39_Weapon_Options/weapon-options-board.png`.
- **Combined 2D + 3-gun belt (18 Dec 2026):** 2D is one view — original vector riders/horses/enemies/wagons/camps/wildlife/shrine/props/pickups, scaled to fit, over the cel landscape (textured grass, road, trees, rocks, bushes, cover). View = **3D / 2D only**. Carry up to **3 guns**. Full notes: `Previews/Build_39_Combined_2D_and_Gunbelt/README.md` (2D/landscape; weapon details now in the newer preview above).
## Highlights
- **Combined 2D + 3-gun belt (18 Dec 2026):** 2D is one view — original vector riders/horses/enemies/wagons/camps/wildlife/shrine/props/pickups, scaled to fit, over the cel landscape (textured grass, road, trees, rocks, bushes, cover). View = **3D / 2D only**. Carry up to **3 guns**; switch with 1–4, C or the HUD gun board. Full notes: `Previews/Build_39_Combined_2D_and_Gunbelt/README.md`.
- **Original 3D riders restored (18 Dec 2026):** the 3D view and Trading Post `LIVE PREVIEW` use the original Build 33 3D models — low-poly riders, gaits, hats, guns, wagons and oxen. The camera-locked stacked-cel rider layer (200-frame atlas, region recolour, `Rider Style` setting, `?stacks=0`) and the stacked-cel Outfitter preview were removed; no stacked-rider atlas is shipped.
- **New/next battle starts on the gun in hand** (gun belt, 18 Dec): each `startBattle` sets the load to that gun's native round; Dynamite is a separate fixed 4th weapon and never carries over armed.
- **Textures are world-sticky:** the 2D ground tile is anchored to world coordinates (`screen = z·world + offset`; tile edges at `ox + k·tile`), and the Wagon Run road strip is anchored to world distance along the road — the camera moving no longer slides the ground texture under the player.
- **Clean file:** 1618292 bytes (~1.54 MB; gzip9 520,232 B), four inline scripts (Three.js r169; 2D base landscape art — tile + road WebP; 2D cel landscape art — 6 WebP images; game). No imported GLTF/GLB model payloads, no GLTFLoader, no RiderRig/sprite-hull strips, no stacked-rider atlas. Unused 2D model/stack art and dead helpers were removed in the 18 Dec 2026 audit trim.
- **Kept — Build 34 physics:** surface-aware traction, acceleration/braking, boulder collisions and acceleration body lean/pitch.
- **Kept — Build 37 pixel-art render:** virtual pixel grid, limited palette and depth-edge outlines.
- **Kept — Build 38/39 UI:** Frontier field-sheet interface, landscape-only menus, full-width landing/roster with no silhouette column, themes, icons, Aim Lock and tabbed Settings.
- **Scope:** The 3D view uses the original Build 33 3D models throughout — riders, wild herds, shrine horse, wagons/oxen, corpse tumble and runaway horses. In the 2D view the same animals/shrine use cel top-down (or stack) art; the eagle stays a shadow silhouette, projectiles and HUD unchanged.

## Build 39 — Build 33 models, original 3D, cel top-down 2D view

Final Build 39 uses the requested Build 33 procedural model set. The 3D view and Outfitter preview use the **original 3D models**; the 2D flat view is a **cel top-down frontier**.

**Restored / kept from Build 33 (3D):** `horseParts`, `hatParts`, `gunGeo`, `weaponKind`, `riderLook`, `riderBodyGeo`, `riderLowerGeo`, `riderUpperGeo`, `makeRider3`, `makeTorch`, `makeHorse3`, `legGeo`; Build 33 single-pivot leg gait/timing; `setGhost`, `riderGone`, `animDead`; `makeShrine3`/`syncShrine`, `syncHerdHorse`; `outfitPreviewLook`/`outfitPreviewModel`/`ensureOutfitPV`/`outfitPreview3D`.

**Removed 18 Dec 2026 (reverted):** the camera-locked stacked-cel gameplay rider layer (200-frame colour + region-mask atlas, live region recolour, 8-heading stacks, `Rider Style` setting, `?stacks=0`, `OutlawGameplayStacks`) and the stacked-cel Outfitter runtime preview (`STACK`/`3D` toggle, `?preview=3d`). The original 3D riders and 3D Outfitter preview are back; no Rider Style setting exists. The old 2D `?flat=...` styles did not return: 2D is now the combined vector-model + cel-landscape view.

**2D view (historical — superseded by combined 2D on 18 Dec 2026):**
> The cel/stack 2D details below are kept for record. Current behavior: View = **3D / 2D combined** — original vector models on the cel landscape; no `?flat` style switching. See the combined-2D section near the top.
- Cel-shaded top-down default (`?flat=cel`), top-down stacks via `?flat=stack`, legacy 2D via `?flat=old`. All sizes in the `ART2D` table × camZoom; 1 HL = horse+rider 58 px @ zoom 1; 1.55× vehicle readability factor; oxen are real Build 33 `oxGeo` in a 123 px wagon+oxen rig. Scale audit: `Previews/2D_View_Refinement/SCALE_AUDIT.md`.
- Terrain: world-sticky 512² biome-tinted grass tile (periodic mottling, blades, flowers); tileable cel road strip (112 px wide, ruts at ±14 px = 28 px wagon wheel gauge, pebbles, grass verge) world-anchored under the rig; stamped camp clearing, ruts/hoofprints, fire and flag.
- Models: cel/stack riders, full wagon 90 px, defence rig 123 px, camp wagons 54 px (0.60× full), wild horses 52, wolves 38, foxes 28, shrine 150 px, boulders, trees, bushes, tall-grass cover, all six prop types, gold coins and powerup crates. See `Previews/2D_View_Refinement/final-board.png`.
- **Main gun default:** every new/next battle resets the ammunition load to Rifle Round; **textures stick to the world** while the camera moves.

**Verified:** 3D campaign + original 3D Outfitter preview; settings without Rider Style; 2D campaign/cel + stack, Wagon Run cel + stack; legacy 2D; no-WebGL boot; main-gun reset across `startBattle` calls; sticky ground/road anchor invariants across camera moves — no page errors or console warnings; all four inline scripts pass `node --check`. Local file: 1618292 bytes.

![Original Build 33 3D riders — campaign battle](screenshots/build39-gameplay.jpg)

![Original Build 33 3D Wagon Run — wagon, ox team and road](screenshots/build39-3d-wagon-run.jpg)

![Build 39 Outfitter — original 3D live preview](screenshots/build39-outfitter.jpg)

![2D view — cel top-down campaign](screenshots/build39-2d-view.jpg)

![2D view — Wagon Run with cel wagon+oxen rig and road](screenshots/build39-2d-wagon-run.jpg)

![2D view — staged showcase of wildlife, shrine, pickups and props](screenshots/build39-2d-showcase.jpg)

![UI/UX pass — camp board](screenshots/build39-ui-camp.jpg)

![UI/UX pass — one Trading Post till, no tabs](screenshots/build39-ui-shop.jpg)

![UI/UX pass — Almanac: ledger + guide in one grid](screenshots/build39-ui-almanac.jpg)

![Combined 2D — vector models on the cel landscape](screenshots/build39-2d-combined.jpg)

![Combined 2D — Wagon Run (vector wagon + ox team on the cel road)](screenshots/build39-2d-combined-wagon-run.jpg)

![Gun belt + fixed 4th Dynamite weapon — Trading Post armory](screenshots/build39-gunbelt-trading-post.jpg)

![2D HUD — per-gun round, three belt guns + fixed 4th Dynamite](screenshots/build39-2d-gunbelt-hud.jpg)

![View is now 3D or 2D combined](screenshots/build39-view-3d-or-2d.jpg)

![2D HUD — Coach Gun with its native Buckshot](screenshots/build39-2d-coach-hud.jpg)

![3D HUD — Dynamite armed as the fixed 4th weapon](screenshots/build39-3d-dynamite-hud.jpg)

> The Build 36–38 sections below document superseded imported-model builds. Those model payloads were removed from the shipped Build 39; the historical archives are retained for reference.

## 2D view art pass (Build 39 addendum)

The flat 2D Canvas view was rebuilt as a cel top-down frontier while the 3D view stays exactly as delivered.

- **Terrain:** 512² biome-tinted grass tile (periodic mottling, blade clusters, flowers) tiled in world space; tileable cel dirt road strip for Wagon Run (112 px wide, 28 px wheel-gauge ruts, pebbles, grass verge, anchored under the wagon); stamped camp clearing, ruts/hoofprints, campfire, flag.
- **Models from Build 33:** cel top-down players/allies/enemies with heading and health bars; full wagon 90 px; defence rig 123 px (wagon + yoke + two real `oxGeo` oxen, 32-slice stack option); camp wagons 54 px (0.60× full, matching `makeCamp3`); wild horses, wolves, foxes, medicine-wagon shrine, boulders, broadleaf/pine, bushes and tall-grass cover; lone-tree/shrub props and redrawn firepit/wheel/bones/ovoo; cel gold coins and powerup crates.
- **Scale & congruence:** 1 HL = horse+rider top-view length = 58 px @ camZoom 1; every item has a documented px size in the `ART2D` table and is multiplied by `camZoom` (0.82 in battle). Uniform 1.55× vehicle readability factor over raw 3D lengths; oxen keep the rig's model scale; camp wagons 0.60× full; rider heading offset exact; cel and stack use the same boxes. Full table: `Previews/2D_View_Refinement/SCALE_AUDIT.md`.
- **Switches:** View is 3D or 2D combined (Settings/Pause). `?flat` flags and `outlaw_2d_style` no longer select a style. 3D uses the restored original Build 33 3D models.
- **Files:** 2D assets are embedded inline; local build 1618292 bytes / four inline scripts. `node --check` passes all scripts; campaign, Wagon Run, showcase, legacy 2D, 3D and no-WebGL boot produce no page errors or console warnings.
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
| **Keyboard & Mouse** | `WASD` / Arrows ride · `Shift` spur · Aim with mouse, hold `Space` or Left-click to fire (Fire Mode: Hold & release / Hold to fire) · `H` toggles fire mode in a fight · `F` / Right-click Cover · `G` Fan Fire · `1–3` belt guns · `4` Dynamite (fixed) · `C` cycles weapons · `-` / `=` or wheel zoom · `Esc` pause |
| **Gamepad** | Left stick rides · Right stick aims · `RT` / `A` fires · `LT` / `B` Cover · `LB` Fan Fire · `RB` cycles weapons · D-pad left/up/down belt guns 1–3, right Dynamite · `X` / `L3` spurs · `Y` looks back · `Start` pauses |
| **Touch** | Left stick rides · Right stick aims, hold to settle and lift to fire (or switch Fire Mode to Hold to fire) · Dedicated `COVER`, `FAN` and load buttons (customizable in Settings) |

**Aim Lock** is on by default for mouse, touch and gamepad; turn it off in Settings → Controls for precise manual aim.

## Play Locally
Open `index.html` in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Three.js r169, the active 3D/2D art and audio assets, Web Audio synthesis and game logic live inside the single HTML file (about 1.54 MB after the 18 Dec 2026 audit trim). No model or texture assets are fetched at runtime; only optional Google Fonts load externally. Saves use local browser storage with JSON export/import. The no-WebGL 2D fallback is built in.

## Credits
- **Three.js r169** — embedded for offline 3D rendering (MIT).
- **Build 33 procedural models + retained 2D landscape art** — original flat-shaded low-poly horse/rider/tack/hat/gun code created for The Outlaw Trail; the remaining cel landscape images are derived from those models. No external sprite sheet or character model is used.
- **Typography** — Rye, Bitter and Barlow Condensed via Google Fonts (SIL Open Font License 1.1).
- **Horse Saddle** icon adapted from [Hugeicons](https://hugeicons.com) (MIT).
- **Historical Builds 36–38 only** — those archived builds imported a ranger/horse from [Quaternius](https://quaternius.com) (CC0 1.0) and a "Cowboy hat"/"Saddle" by **Poly by Google** via [Poly Pizza](https://poly.pizza) (CC BY 3.0). Those packs, their payloads, GLTF loader and derived hair were removed from shipped Build 39; the credits apply only to the retained historical archives.
- **Superseded prototype art** — the sprite-stacking runtime experiment used the MIT-licensed runtime from [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking); RiderRig and Rider Card were original vector art authored for the interim Build 39. Neither is part of the shipped game; sources remain under `../Prototypes/` and `../Previews/` for history.

