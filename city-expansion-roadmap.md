# Wreck & Relax · City expansion roadmap

**Starting point** — V5.8, the briefcase reveal cutscene  
**Current build** — V6.5: 109 buildings in 21 neighborhoods, each also playable as its own fenced level  
**Status** — V6.4 is live on GitHub Pages. V6.5 and V6.6 are built and committed locally, but not pushed yet. V6.3 met every performance target in Chrome. V6.4 and V6.5 still need a Chrome benchmark.

## Direction

Keep the game playable from [the GitHub Pages link](https://eric-birdsall.github.io/the-stash/) in Chrome. Grow Downtown in stages by optimizing the existing engine, activating nearby buildings and streaming neighborhoods. Preserve destruction when the player leaves a district and returns during the same round.

Find the Briefcase remains the flagship mode. Larger maps should give players more interesting places to search while keeping the case reachable within the time limit.

## Downtown baseline

The V5.8 game uses Three.js and Cannon-es. The existing Downtown test recorded these counts in Zen Mode.

| Area | Breakable pieces |
| --- | ---: |
| Suburban House | 2,056 |
| Industrial Warehouse | 643 |
| Office Tower | 1,213 |
| Apartment Complex | 998 |
| Shopping Center | 508 |
| Central Park | 48 |
| **Total** | **5,466** |

Search modes add 15 hiding objects for **5,481 total**. The house accounts for about 38% of the Zen count, so it is a useful first place to investigate.

The engine already uses spatial indexing, instanced rendering, a budget of 280 live debris bodies, 1,400 small fragment slots and 4,096 persistent rubble slots. Track stationary pieces separately from moving bodies. A quiet street and a collapsing tower put very different demands on the same machine.

## Milestones

The multipliers refer to map **area** at roughly today's building density. The piece counts are planning estimates based on Zen Mode. Actual capacity depends on measurements in Chrome.

| Release | Focus | Buildings | Estimated pieces |
| --- | --- | ---: | ---: |
| V5.8 | Current Downtown | 5 | 5,466 |
| V5.9 | Measure and optimize the existing city | 5 | 5,466 |
| V6.0 | Dynamic activation and streaming prototype | 5 | 5,466 |
| V6.1 | Expand Downtown to 2× | 10 | 10,932 |
| V6.2 | Add neighborhoods for 5× | 25 | 27,330 |
| V6.3 | Build out a 10× metropolitan city | 50 | 54,660 |
| V6.4 | Remove map-size limits and grow to 20–30× | 100–150 | 95,000–140,000 |

**Actual results**

| Release | Buildings | Pieces (Zen) | Loaded at spawn | Render CPU per frame | Map load |
| --- | ---: | ---: | ---: | ---: | ---: |
| V5.8 | 5 | 5,466 | 5,466 | — | — |
| V5.9 | 5 | 5,466 | 5,466 | — | 44 ms |
| V6.0 | 5 | 5,466 | 5,466 | — | — |
| V6.1 | 10 | 11,025 | 11,025 | — | 148 ms |
| V6.2 | 26 | 25,557 | 25,048 | 3.4 ms → 0.9 ms after detaching batched pieces | 266–437 ms |
| V6.3 | 54 | 47,509 | about 27,000 | 0.5–1.0 ms | 420–620 ms |
| V6.4 | 109 | 88,060 | 15,000–37,000 while streaming | not yet measured | about 90 ms in Node (Chrome to measure) |

All browser numbers come from the built-in preview browser at 836×805, high quality. V5.9 and V6.0 ran the 32-second Downtown benchmark at 120 FPS. In V5.9 physics averaged 4.31 ms with a 175 ms worst frame. In V6.0 physics fell to 0.34 ms with a 25 ms worst frame and no slow frames, after the debris sleep fix. In V6.2 and V6.3 the preview pane throttled its own animation frames (about 4 frames per second even for an empty loop), so only the CPU timings above are valid. 
**Chrome result, V6.3 (user, 21 December 2026)**

The run was a 229-second Zen session in Downtown on an Apple M5 Pro (18 cores, 16 GB) in Chrome 158, at 1512×827 on high quality.

| Measure | Result | Target |
| --- | ---: | ---: |
| Frame rate | 120 FPS (8.33 ms average) | at least 60 FPS ✅ |
| 95th-percentile frame | 9.3 ms | 20 ms or less ✅ |
| Worst frame | 50 ms, 1 slow frame in 7,809 | no stall over 100 ms ✅ |
| Physics | 0.7 ms (95th percentile 1.8 ms) | — |
| Render CPU | 1.33 ms | — |
| Draw calls / triangles | 378 / 170k | — |
| Debris | peak 180, 147 asleep, 0 moving at the end | cap 280 |
| Loaded pieces / bodies | 19,963 / 2,695 | — |
| Map load | 232 ms | — |
| Districts | 4 active · 8 near · 14 exterior · 34 skyline | — |

The run met every proposed target with a wide margin, so the targets stand as agreed.

**Chrome result, V6.3 Find the Briefcase with heavy demolition (user, 22 December 2026)**

The run was 276 seconds on the same device and settings as above. It reported version 6.3 because the browser served a cached copy after the V6.4 push.

| Measure | Result | Target |
| --- | ---: | ---: |
| Frame rate | 119.6 FPS (8.36 ms average) | at least 60 FPS ✅ |
| 95th-percentile frame | 9.3 ms | 20 ms or less ✅ |
| Worst frame | 117.5 ms, 2 slow frames in 5,966 | no stall over 100 ms ❌ (one stall) |
| Physics | 2.19 ms (95th percentile 6.2 ms) | — |
| Render CPU | 2.27 ms | — |
| Draw calls / triangles | 970 / 270k | — |
| Debris | peaked at the 280 cap; 28 moving and 64 asleep when the report was copied | cap 280 |
| Loaded pieces / bodies | 30,406 / 3,963 | — |
| Map load | 402 ms | — |
| Districts | 6 active · 10 near · 22 exterior · 22 skyline · case pinned | — |

Typical frames stayed fast even at the debris cap. The one stall over 100 ms needs a cause. Likely candidates:
- A synchronous district build when a rocket or charge crosses into an unloaded block (`prepareAlong`, which still builds the whole district at once in V6.4).
- A large collapse reaching the debris cap.
- Garbage collection.

Next steps:
- Repeat the run on V6.4.
- If the stall remains, make `prepareAlong` finish an in-progress build job, and spread collapse work over frames.

### V5.9 · Establish the performance baseline

- [x] Start with the existing FPS display. Add a toggleable diagnostic view for frame time, slow frames, physics time, live and sleeping bodies, draw calls, visible triangles and map load time.
- [x] Record the device, graphics quality, resolution and game version for each test. Compare the same routes and destruction events before and after changes.
- [x] Profile full-map work during explosions, structural updates, projectile checks and rendering. Check how much time goes to distant shadows and the house's small structural pieces.
- [x] Optimize the largest measured bottleneck first. Preserve breakable cover, collision accuracy, hiding spots and collapse behavior.
- [x] Agree on a target frame rate and acceptable worst-case stalls from the Chrome results before adding more buildings.

### V6.0 · Activate buildings and stream districts

- [x] Give each district, building and destructible piece a stable ID. Save damage, removed pieces, opened doors, triggered utilities and settled rubble separately from rendered objects.
- [x] Prototype one boundary between two existing districts. Start with the distance bands below. Use separate activation and deactivation thresholds to avoid repeated loading at a boundary.
- [x] Preload along vehicle and projectile paths. Activate a distant target before impact. Keep active collapses, explosions and spreading fires running until safe to simplify.
- [x] Load and release work in small batches. Restore changed buildings from their saved state and clear that state on a fresh round or rebuild.
- [x] Keep the briefcase location and its cover valid across unloading, player handoffs, detector pulses and the timeout cutscene. Verify the hider's outline stays private.
- [x] Test returning to a damaged district, firing across a boundary, driving quickly between districts and repeating the route to check for memory growth.

| Starting distance | Proposed behavior |
| --- | --- |
| Under 30 m | Full interiors, collision and destruction physics |
| 30–60 m | Simplified physics and rendering |
| 60–120 m | Exterior rendering only |
| Beyond 120 m | Low-detail skyline or unloaded districts |

Treat these distances as tuning values. Keep nearby gameplay responsive even when a distant event temporarily needs full simulation.

### V6.1 · Double Downtown

- [x] Add roughly five buildings and connect them with roads and walkable routes.
- [x] Expand world bounds, minimap, vehicle spawns, search placement and district labels together.
- [ ] *(Built-in browser only so far)* Repeat the V5.9 benchmarks and confirm the new area meets the performance targets before expanding again.

### V6.2 · Grow to five times the area

- [x] Build distinct neighborhoods with recognizable landmarks and varied interiors.
- [x] Prototype search zones. Tell the seeker which neighborhood contains the case while keeping the building and hiding spot secret.
- [ ] *(User)* Playtest travel time, hiding limits, detector range and vehicle access in solo and local competition. Check that every eligible location is reachable.

### V6.3 · Build the metropolitan map

- [x] Reach roughly 50 buildings with a bounded number of fully simulated districts.
- [x] Stress-test high-speed traversal, simultaneous collapses, long-range shots, chain reactions, repeated visits and full resets.
- [x] Verify that a larger city still supports useful search zones, reliable scoring and a clear timeout reveal.

### V6.4 · Scale past the metropolitan map

Per-frame cost depends on the area around the player, not the size of the map. The Chrome run on V6.3 had about 20,000 of 47,500 pieces loaded and 4 districts fully simulated, and used under a fifth of the frame budget. Each item below fixes something that still grows with the whole map. Do them before adding buildings.

- [x] **Precompute piece counts.** Right now `survey()` builds every district once at map load just to count its pieces for the wrecked percentage. Store the count for each district and challenge setting ahead of time. Keep a check in the tests that the stored counts still match the generators. Goal: map load stays under 300 ms however large the map gets.
- [x] **Spread district loading over frames.** One district takes up to about 40 ms to build, all within one frame (this was the 50 ms worst frame in Chrome). Split `generate` and `loadDistrict` into chunks with a per-frame time budget. Look further ahead in the direction of travel when driving. Goal: no streaming frame over 20 ms at vehicle top speed.
- [x] **Make the minimap zoom.** Center a zoomed view on the player, showing nearby building names and the case's neighborhood outline in search modes. Keep the whole-city view for the map screen or a toggle.
- [x] **Scale the rubble limit.** Make the 4,096 persistent rubble slots per neighborhood or per district, or remove the oldest piles only when they are far away. Long demolition sessions on a big map should not delete rubble the player can see.
- [x] **Tune search and travel.** Recheck search start points, Hide & Seek hiding limits, detector range and where vehicles park. Consider vehicle spawns at neighborhood edges so crossing the map stays quick.
- [x] **Grow the map.** Add rows and columns to `stageGrid` (cityStage 4) and fill them from the building kit: about 100–150 buildings in 18–24 neighborhoods. Ideas: an airport apron with hangars, a harbor with cranes and containers, an old town of narrow brick terraces, a power plant, a mall district and a hilltop suburb.
- [ ] **Benchmark against the same targets.** Run the Chrome benchmark and the stress tests again: 60 FPS, 95th percentile at or under 20 ms, no stall over 100 ms outside a load. Also record a run on the Balanced setting or a lower-end device.

**V6.4 results (Node harness)**

- **Piece counts:** they now come from `work/city-counts.json`. Regenerate it with `cd work && sh counts` after changing any building. The `cases64a` test fails if the file is out of date.
- **Map load:** about 90 ms. The map start now builds only districts within 60 m; the rest stream in.
- **Spread-out builds:**
  - A build job adds one storey, one home, or one layer of the house per step, with a budget of 5 ms per frame.
  - The support pass now buckets pieces by height, which cut it from about 17 ms to under 1 ms.
  - Across a full north–south pass, 95% of streaming ticks took 6 ms or less, the worst was 17 ms, and none exceeded 20 ms.
- **Peak memory:** at most about 37,000 of 88,000 pieces were loaded at once.
- **Minimap:** the zoomed view is the default on big maps, and N toggles it. It shows building names, the neighborhood you are in, and a gold outline around the case's neighborhood during a search.
- **Rubble:** 8,192 slots. When they are full, the heap farthest from the player (beyond 60 m) is cleared first.
- **Search starts:**
  - Solo searches and the Hide & Seek seeker start at the corner that covers the clued neighborhood, with vehicles parked there.
  - The hider's placement rule blocks the spots where those vehicles will park.
- **Tests:** `cd work && sh suite64` runs every check in about a minute.

Beyond about 30× the original area, revisit the Web Worker and physics engine options below before growing further.

### V6.5 · Neighborhood levels (user request)

- [x] The five standalone maps are replaced by 21 neighborhood levels plus Downtown, all built from the city. A level fences in the rectangle around its neighborhood's blocks. Neighbors inside that rectangle play under their own names; the rest of the city is skyline beyond striped barriers.
- [x] The case is always hidden in the level's own neighborhood. Spawn and vehicles sit at the neighborhood corner, nudged inside narrow fences. Each level keeps its own best time.
- [x] Map cards draw a plan sketch at once, then render a 3D view per level in the background and cache it in localStorage (about 0.8 MB).
- Note: the old map code (`mapId` 0–4) stays in `game.js` because many older tests use it, but it is no longer in the menu. Remove it with those tests when convenient.
- Tests: `cases65` loads every level and checks its fence, totals, backdrop, vehicle parking and search placement. Run all checks with `cd work && sh suite65`.

### V6.6 · Minimap and big map (user request)

- [x] The minimap follows the player at block scale, about 42 m across. N switches to neighborhood scale, about 130 m across. Streets, building outlines and names are drawn from the city plan by `drawPlan`, which the big map shares.
- [x] Tab opens a full-screen map. Drag or WASD pans, the wheel or +/− zooms (out only as far as the whole level), and C centres on the player. Building names show when zoomed in and neighborhood names when zoomed out.
- [x] Clicking drops a pin, which is clamped to the level. A red beam marks it in the world, the minimap shows its distance, and an arrow on the minimap's edge points to it when it is out of view. Pins clear when the level changes.
- Tests: `cases66`. Run all checks with `cd work && sh suite66`.

### V6.9 · Long-frame fixes (user request)

Chrome on V6.3 had one 117.5 ms frame during a heavy Find the Briefcase round. Timing collapses of the three biggest towers in the harness found:

- Rockets reach only about 58 m and districts unload past 100 m, so rush-loading an unloaded district on impact is rare in practice.
- Switching a frozen district's physics back on costs under 2 ms.
- The first physics step after a big collapse costs up to about 24 ms. Of that, about 16 ms is Cannon's box-against-box contact generation and about 8 ms is the solver. A slow frame then made the next one run up to three substeps.
- Placing a finished building cost 6–10 ms in one frame, mostly `S.remove` searching the scene's child list for each of 2,000 pieces.

Changes:

- [x] `removeMany` removes pieces from the scene in one pass, used by batching and `discard`. Placing a building now has a median of about 2.5 ms.
- [x] Collapses release at most `dropCap` (24) pieces per frame.
- [x] After a physics step over 7 ms, the next step takes one substep instead of up to three.
- [x] `cityTick` skips building work after a frame with more than 8 ms of physics, for at most four frames in a row.
- [x] The diagnostics report has `worstFrame`: physics, streaming, render and browser + idle time, debris count and pieces dropped that frame.
- Harness, worst frames after knocking out a big tower's ground floor: the second-worst frames fell from 22–24 ms to 16–18 ms. The first frame after the knockout is still about 24 ms because of Cannon's contact generation.
- Tests: `cases68`. Run all checks with `cd work && sh suite68`.
- **Chrome result (M5 Pro, high, Find the Briefcase, a neighborhood level, 66.5 s):** 120 FPS, p95 9.2 ms, worst 33.3 ms, 0 slow frames, physics 1.14 ms (p95 1.6), debris at the 280 cap. `worstFrame`: physics 7.7 · streaming 0.1 · render 1.5 · browser + idle 24.0 · 11 debris · 0 dropped. The worst frame was mostly time outside the game's own work, most likely garbage collection or the browser compositing. All three targets met; the 117.5 ms stall did not recur.
- [x] The report's `map` field named every neighborhood level "Downtown". It now gives the neighborhood's name.
- **Chrome result, whole Downtown map (same session continued, 415.5 s, 21,371 frames):** 120 FPS, p95 9.3 ms, worst 33.3 ms, 0 slow frames, physics 0.91 ms (p95 2.1), render 1.91 ms, 880 draw calls, 16,096 pieces loaded, 26 of 120 districts loaded, debris peaked at the 280 cap. The `worstFrame` breakdown was identical to the neighborhood run, so the worst frame came from earlier in the session and nothing on the full map was slower. Targets met on both.

### Cleanup · Old standalone maps removed (user request)

The House, Warehouse, Office, Apartments and Mall maps have been unreachable since V6.5. Their code is now gone:

- [x] `mapId` is removed from `work/game.js`. Every level is the city: Downtown or one fenced neighborhood (`levelZone`).
- [x] Removed the standalone landscape (trees, hills, clouds, the wooden fence, paths, the gray pad and warehouse lane lines), the per-map boundaries and camera limits, the old house/warehouse/office/apartments/mall start branch in `buildMap`, the small-map search props and utilities, the small-map index in `indexMap`, and the per-map location labels (office floors, apartment units, mall shops).
- [x] Kept the `house`, `warehouse`, `office`, `apartments` and `mall` builders: City Center uses them as its first five districts.
- [x] Best-time keys still start with `case-v1-5`, so saved records carry over.
- [x] The diagnostics report's `map` field is `levelZone` or `Downtown`.
- Tests: every old-map test was moved onto City Center, where those buildings stand (the house at the origin, the office at 0,−32, the apartments at 0,32, the warehouse at 36,32 and the mall at 36,−32). The harness (`work/check.py`) now starts in the city and provides `goTo(id)`, which puts the camera at a building's old start point and loads it, and `atHouse()`. Loops over the five old maps now loop over Downtown and a few neighborhood levels. Damage checks use `cityIntact()` instead of `parts.length`.
- Tests now live in `work/tests/` and run with `cd work && sh suite70` (about 75 s, down from about 5 min). Run a single test with `sh one tests/<file>`. The old tests and suites are archived in `work/old-tests/`.
- `game.js` went from 4,498 to 4,422 lines.

### V7.0 · Menu pictures ship with the game (user request)

On a first visit (or after any version change) the menu rendered all 22 level cards in 3D, one every 120 ms, each with a full map rebuild, so the menu stuttered for about 15 seconds.

- [x] The pictures are made ahead of time and shipped as `pages/thumbs/<card>.jpg` (22 files, about 720 KB). The menu shows a plan sketch for a moment, then the shipped picture.
- [x] A card whose picture is missing (for example `outputs/Zen.html` opened from disk) falls back to the old behavior: the plan sketch, then a live render cached in the browser.
- [x] `?render-thumbs` skips the shipped pictures and renders every card live.
- [x] `cd work && sh thumbs` builds the game and regenerates the pictures in Chrome (about 4 s). **Rerun it after changing any building or level, along with `sh counts`.**
- Checked in the preview browser: a first visit loads all 22 pictures and renders none live; with one picture removed, only that card is rendered.
- The test harness (`work/check.py`) now seeds `Math.random`, so every run of `sh suite70` is identical. Unseeded, the tests moved onto City Center failed about one run in two (a gravity-gun grab and a district release check), because random hiding spots and debris landed differently each time.

### V7.1 · Rebrand: The Stash (user request)

Find the Briefcase became the main mode, so the game is now **The Stash**.

- [x] Title, browser tab, menu logo, HUD label and changelog heading say The Stash. Solo mode is **Find the Stash**; Hide & Seek and Zen Mode keep their names.
- [x] The briefcase is now a duffel bag of cash: a slate-blue bag with straps, a gold zipper, handles and three banded wads of bills on top. Its base sits where the briefcase's did, so placement and hit checks are unchanged. The hider's see-through outline matches the new shape, and the menu art is a matching SVG.
- [x] Every player-facing "case"/"briefcase" is now "stash", and the thrown detector is a **tracker**. Round results say "Stash destroyed".
- [x] Unchanged on purpose: the storage keys (`case-v1-…`, `case-kit-v1`, `wreck-…`), so best times, loadouts and settings carry over; internal names like `prize`, `caseOutline` and `round.detector`; old changelog entries.
- Test fix: the loadout test aimed the gravity gun at the house right after starting a solo search, but a solo search starts at the stash's neighborhood and can unload the house. It now calls `atHouse()` first.
- [x] The GitHub repo is now `eric-birdsall/the-stash`, served at https://eric-birdsall.github.io/the-stash/, and the local folder is `Games/the-stash`. GitHub doesn't forward the old Pages address (`/wreck-and-relax/`).

### V7.2 · Zen Mode goals (user request)

- [x] Every level gets three goals, worked out from its own buildings by `goalPlan(zone)` in `work/game.js` (no hand-written list): wreck 15% of the level (2% of the city in Downtown), wreck 30% of its biggest building by piece count (Downtown: Crown Tower, Uptown), and wreck 5% of the level (0.5% in Downtown) within any 60 seconds.
- [x] Targets came from the test harness: six charges wreck only 3–13% of a big building, while twelve tank-sized blasts wreck 36–99% of a landmark and 8–29% of its level.
- [x] The 60-second goal is a rolling window: samples of the wrecked-piece count are kept, and the baseline is the last sample at least a minute old, so it can be retried any time without rebuilding.
- [x] The HUD lists the goals under "% wrecked" with live progress; a gold banner marks each one finished; all three open a star screen (Keep wrecking · Enter, Next level, Maps · M).
- [x] Stars are saved per level in localStorage `stash-stars` (`{"Old Town":[1,1,0]}`), shown on level cards in Zen Mode and in the Zen description in the menu. R rebuilds the level and starts a fresh run, keeping saved stars.
- [x] Goals are off in searches, Hide & Seek, the benchmark, while menu pictures render, and while a building is generated (its builder temporarily swaps in its own pieces and total).
- [x] New test `work/tests/zen72`; the full suite is now `cd work && sh suite72`.

### V7.3 · Settings-first menu (user request)

- [x] The menu is a list of settings rows: map, then (by mode) players, difficulty, vehicles, match rules, loadout or goals. The start button stays in view while the page scrolls.
- [x] The 22 map cards moved into the `mapPicker` dialog, with Downtown as a full-width card first. A card only sets `areaChoice`; `choose(areaChoice)` runs from the start button or Enter. The default is still the last map played (`wreck-level`), or Downtown.
- [x] The 1–9 shortcuts that started a map are gone, and "Maps · M" is now "Menu · M".
- [x] `restartNote` warns when changed settings will end the current search or match.
- [x] Checked in the preview browser in all three modes at 1024×768, 1280×620 and 800×700. The menu isn't part of the test harness, so check it by hand after changing it.

### V7.4 · Vehicle prompt and exit fix (user request)

- [x] The always-on "Yellow dots" hint is gone; "Press E to enter" shows only within reach of a vehicle.
- [x] Leaving a vehicle still checked the old City Center bounds, so E did nothing on 19 of 22 maps. It now uses `cityBox`. New test `work/tests/cars74` enters and leaves every vehicle on every map; the full suite is now `cd work && sh suite74`.

### V7.5 · Shrinking circle in Downtown (user request)

- [x] Solo Downtown searches last 2:30 (`ringLimit`) and start at a street corner 80–120 m from the stash. The neighborhood is no longer named. Neighborhood levels keep the 90-second rules.
- [x] Circles are 120, 50, 30 and 15 m at 0, 30, 70 and 110 s (`ringSizes`, `ringTimes`). Easy is 10 s sooner per shrink, Hard stops at 30 m, Extreme at 50 m. In 40 sampled searches those radii touched about 30, 8, 4 and 1 buildings.
- [x] `makeRings` builds from the smallest circle outwards, so each lies inside the one before and the center gives nothing away.
- [x] Best times use a new key, `stash-circle-v1`; the old Downtown record stays stored but unused.
- [x] `sh suite75` runs every test in two parallel halves (about 30 s); add a new test file to one of its lists.
- [ ] Tune times and sizes after playtesting. Possible next step: an optional circle rule for Hide & Seek.

### V7.6 · Compass (user request)

- [x] `compassFrame` draws half the horizon in the top HUD, in every mode; north is up on the maps. In circle rounds a ring marks the circle's middle, a band its width, and an edge arrow the shorter turn when it is behind. The full band means you are inside.
- [x] It follows the view, also while driving. New test `work/tests/compass76`.

### V7.7 · Grey outside the circle (user request)

- [x] A tint added to the shared fog shader greys everything beyond the circle; `ringZone` holds the circle and strength, and `ringFrame` updates it. Off in every other mode. Materials with `fog:false` and the sky keep their color.
- [x] Removed the round marker from the compass; the gold band and edge arrow stay.

### V7.8 · Purple circle wall (user request)

- [x] The world wall (`ringWall`) is dark purple. The circle on the maps and the compass band stay gold so they read on dark backgrounds.

### V7.9 · Shrink warning (user request)

- [x] `ringWarning` (5 s) starts an alert sound, a countdown banner, a pulsing wall and a flashing map circle. `ringClosing` (4000 ms) is how long a shrink takes; it begins at the times in `ringTimes`.
- [x] The circle and its arrow on the maps are light purple. The compass band stays gold.

### Decisions and notes from the build

- **Targets (met in Chrome on V6.3):** 60 FPS minimum on high, 95th-percentile frame time at or under 20 ms, and no stall over 100 ms except during a map load or rebuild. Confirm or adjust these from Chrome results.
- **V5.9 bottlenecks found:**
  - Debris never went to sleep in V5.8 (261 of 262 bodies were still awake after 15 s). Fixed with a rest detector and damping, plus a forced sleep after 6 s.
  - Full-map scans in tools and blasts were replaced with nearby-cell lookups.
  - Static scenery and decorations were batched, cutting draw objects from about 2,100 to about 600.
  - A spatial-hash broadphase for debris made broadphase checks about twice as fast.
- **Streaming bands:**
  - Full physics under 30 m, render only without shadows from 30 to 60 m, and exterior only from 60 m to the far limit.
  - The far limit is 120 m, cut to 100 m on the metropolitan map. Beyond it a district becomes a skyline block.
  - There is an 8 m margin so districts don't flip back and forth at a band edge, and at most one district loads per frame.
  - Busy districts (a collapse, fire, armed drum or attached charge) and the briefcase's district are never released.
- **Haze:** fog is 0.0085 on the metropolitan map, up from 0.0075, to hide the earlier switch to skyline blocks.
- **Search zones:**
  - Solo and Hide & Seek name only the neighborhood.
  - On the metropolitan map a solo search starts at the street corner that best covers the named neighborhood. The case is then within about 115 m, so 90 seconds stays fair.
- **New building kit:**
  - Framed towers on a 4 m column grid, homes, sheds, a plaza, a bank vault, a stadium, a station, and a construction site with scaffolding and a crane.
  - Every building passes a check that nothing is left unsupported. Every framed building passes a check that it can be climbed.
- **Stress results (Node harness, V6.3):**
  - A full north–south pass at 60 m/s had a worst streaming tick of about 38 ms and kept at most 32k of 47.5k pieces loaded.
  - Three towers collapsed at once: debris peaked at the 280 cap and was all asleep within 10 s.
  - A rocket lobbed 130 m loaded and damaged its target.
  - Four districts' drums chained cleanly.
  - Five return visits showed no memory growth.
  - A reset takes about 300 ms in Node.
  - Timeout reveals work in the outer neighborhoods.
- **Tests:** `cd work && sh suite63` runs every check, V5.8 through V6.3, in about a minute.

## Neighborhood ideas

Residential suburbs, a business district, industrial yards, shopping streets, a school campus, a hospital, a hotel and resort, a construction site, a train station, a sports stadium, a police station and a bank with underground vaults.

## Repeatable playtest checklist

Run each scenario on the same device and graphics settings. Record typical FPS, 95th-percentile frame time, largest stall, peak live debris and any visible or gameplay issues.

| Scenario | What to check |
| --- | --- |
| Spawn, idle and walk through Downtown | Load time and steady rendering cost |
| Drive across the city and return | Streaming stalls, missing collisions and persistent damage |
| Destroy ground-floor office supports | Collapse time, debris limits and slow frames |
| Trigger barrels and fire across a boundary | Chained damage and utility state |
| Fire a rocket at a distant building | Activation before impact and correct damage on return |
| Hide, hand off, scan and recover or time out | Case placement, privacy, detector, scoring and reveal |
| Repeat demolition and rebuild | Memory growth, stale state and reset time |

## Options to revisit if profiling justifies them

Benchmark Web Workers for expensive simulation work and compare Rapier or Jolt with Cannon-es using the same scenarios. Consider a standalone engine such as Godot, Unity or Unreal only if browser delivery becomes a demonstrated constraint.

## Resume here

1. V6.9 is pushed and meets the targets in a heavy Find the Briefcase round on a neighborhood level (worst frame 33.3 ms, mostly browser time). It also meets them on the whole Downtown map. Still to record: a lower-end device or the Balanced setting.
2. Chrome on V6.3 meets the targets on an M5 Pro (see above). Still to do: run the full playtest checklist and record a result from a lower-end device or the Balanced setting. Use Diagnostics (backquote key) and **Benchmark · Downtown**, then **Copy report** to record results here.
3. If Chrome misses the proposed targets, try these first:
   - Lower `bands.far` or `bands.near` in `work/game.js`.
   - Hide interior pieces in the near band as well.
   - If `worstFrame` points at physics, look at cheaper box contacts or fewer solver iterations for debris.
4. Backups of each milestone's sources are in `work/v58`, `v62`, `v63`, `v64` and `page58`, `page62`, `page63`, `page64`. Run all checks with `cd work && sh suite75`, and build with `cd work && sh build`. After changing any building, regenerate the counts with `cd work && sh counts` and the menu pictures with `cd work && sh thumbs`.
