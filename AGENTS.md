# AGENTS.md: iso-buildings

Read this before changing anything. It records every decision Dean has made about this project. If a change conflicts with this file, this file wins; ask Dean before changing a rule here.

## What this is
Seeded isometric generators for fictional but believable buildings: `houses/index.html` and `civic/index.html` (separate parallel generators, shared rendering and day/night). Building + lot only. No street, no neighborhood layout.

## Composition lock (round 11+) — non-negotiable
HARD CONSTRAINT for round 11: framing and composition must not change at all. The round is only about adding liveliness and interactivity. Don't shift the layout, change the camera or perspective, or move any house, civic building, road or tree. Everything new has to sit on top of the existing composition: the season toggle, the seasonal props, drifts, the snowman, icicles, snow angels, and the fall and spring props. The carried-over tree item now means fixing the shape and size of the existing trees in place, not moving them or adding new ones.

Verification: round 11 shots must be compared against round 10 shots with the SAME seeds to confirm house, building, road and tree positions match.

## Look (non-negotiable)
- Realistic proportions. No cartoon exaggeration. Style comes from rendering, materials and detail.
- Fictional but believable; never modeled on a real place.
- Human-scale constants everywhere: doors ~2.1 m (civic ~2.2 m), window heads ~2.1 m per floor, stair risers ~18 cm. Size buildings from these, never the reverse.
- Opening depth (window/door reveals) is drawn, not modelled.
- Thin silhouette ink; lighter face strokes. Illustration, not diagram.
- Roof materials must read differently (asphalt, slate, barrel tile, cedar shingle, standing seam), not just by color.

## Engine base rules
- Build on Colorfigures `core.js` primitives, iso-figure projection and depth/draw-order rules, and ISO-GLOW for night light.
- Extend the engines (new primitives, new part types) freely. One-off ad hoc drawing outside them is not allowed.
- ISO-GLOW: glow is crisp geometry (lit shapes, pools, halos), not blur blobs.

## No tests. Rules live in the generator.
- Do NOT add test suites, audits, validators, seed sweeps or overlap checkers. Dean reviews visually.
- Every design rule ("X must not overlap Y", "chimney must attach") is enforced by construction in the generator: footprint reservation, derived dimensions, per-style allowed lists, placement that rejects/resolves before drawing. If something can generate wrong, fix the grammar so it cannot.
- Verification per round = render ONE day shot (~10:00) and ONE night shot (~21:30) per page with the SAME seeds, commit under `houses/rN/` and `civic/rN/`. Nothing more.

## Page controls
- Only: time-of-day slider, per-lot reroll, reroll all, hand-drawn wobble slider. A play button on the time slider is allowed (round 10).
- A season toggle is allowed from round 11 (Dean approved). This supersedes round 10's "weather/season is not a control" for SEASON only; weather stays seeded, not a control.
- No other customizer controls (no style pickers, color pickers, toggles, option panels).

## Structural generation rules (enforced in code)
1. **Depth order:** every part (walls, wings, porches, steps, bays, oriels, turrets, towers, chimneys, dormers, courtyard walls, hedges, shrubs, fences, walks, drives, trees, mailbox) sorts by the far corner of its footprint via iso-figure depth. Towers are not special-cased; split into pieces if needed for correct occlusion. Anything that moves in an animation is re-sorted every frame.
2. **Wall-attached parts** (bays, oriels, sills, hoods): own small box attached to the host wall face, drawn after that face, with brackets/support. Never floating.
3. **Porches/porticoes:** roof beam height derives from column tops. A post under every roof corner; no orphan posts outside the roof; roof covers the full deck. Columns meet the entablature on civic porticoes.
4. **Chimneys:** attached to a wall or rising through the roof, with a base. Height derived from ridge (~0.6–1 m above). Masonry with clay pots. Size fits the house (Tudor big and shouldered, Prairie wide and low).
5. **Towers/turrets:** rise from their own foundation. Tower roof clears the main ridge; main roof notches around the tower, never clips it.
6. **Trees:** at most 1.2x eave height; several species/canopies chosen per style; kept a crown-width from walls, porches, walks; rejected if their iso silhouette overlaps the building outline (no trees growing out of roofs).
7. **Lot elements:** fences, walls, plants from per-style lists. Courtyard/garden walls stay outside the building footprint with clearance and never render in front of building walls they shouldn't. Mailbox at lot edge beside the walk, never in a drive or inside a courtyard.
8. **No trim/ledger lines showing through roofs or overhangs.** No stray roof strokes past eaves.
9. **Same seed day/night:** the time slider never reshuffles layout. All effects (weather, lit windows, animation phase) derive from seed + clock.
10. **One season per page;** ground, foliage, roofs and sky change together (no bare trees on summer grass).

## Style grammars (houses)
Each style has its own grammar with component variety (porch type, roof form, dormers, bays, garage placement attached/detached/tuck-under/single/double, chimney, window grouping, wall material, porch columns) within that style's real rules. Two houses of one style can differ.
- **Colonial:** symmetrical, 6/6 windows with shutters, centered paneled door, optional pilaster/pediment surround. Quality reference for the others.
- **Cape:** steep side gable, gable or shed dormers with real windows set back from eave; wings match or deliberately step down in pitch with clean valleys, same foundation level; picket fence.
- **Craftsman:** front-gable default (hip variant), exposed rafter tails, knee braces, tapered columns on brick/stone piers, grouped 3/1 windows, glazed door, dormers with real windows, brick foundation.
- **Ranch:** low long hip/gable, picture window + sliders, clear entry, roof contrasts with shadow.
- **Modern:** tall fixed + ribbon windows, flat/shed roofs.
- **St. Louis red brick:** narrow 2-story, segmental-arch window heads with soldier courses, taller 1st-floor windows, mansard or flat with decorative cornice and brackets, 4–6 step stone stoop with iron rail. No front garage; none or detached rear garage reached from the back. Wrought iron fence.
- **Coastal:** cedar shingle, white trim, steep roof, wide porch. Pilings variant puts EVERY segment on pilings, max 2 stories over pilings (not top-heavy), open-stringer stair with landing landing on a pad, rail posts not above the rail, pitched dormers. Sand-dune ground, dune grass, beach scrub, scrub pine only. Dune fence.
- **Tudor:** steep cross gables, consistent half-timbering on gables over brick/stone ground floor, big shouldered masonry chimney on front/side wall, arched door, supported hoods/bays. No stray roof spikes.
- **Spanish/Mission:** stucco, low barrel tile, raised curved Mission parapet with tile coping on front wall, 2–3 arch arcade porch, continuous ~1.5 m courtyard wall with one arched gate at the walk, courtyard plants in beds. Palm, agave, olive, live oak only.
- **Queen Anne:** full-height round turret from the ground with tall conical/bell roof and finial above main eave, wraparound porch with spindlework/brackets, front-facing gable, fish-scale shingles in gables/upper turret, proper wing or set-back carriage house. Wrought iron fence.
- **Prairie:** low hips, deep overhangs (>=1.2 m) with visible eave shadow, ribbon window bands under eaves, horizontal trim and contrasting base course, wide low central chimney, center block + wings or planter walls/terrace.
- **Shotgun / Southern cottage:** one room wide, very deep, narrow gable end faces the street, porch across the narrow front, tall narrow windows, transom door, porch brackets, small brick chimney through ridge.
- **Bungalow/Foursquare:** boxy 2-story hip, single centered hipped dormer, full-width porch with heavy square columns, 2 windows per floor per side, siding with corner boards.

## Civic grammars
Variant sets from shared primitives, seeded:
- **Church:** spire or square belfry; tower centered/corner/side (roof notched around centered tower); side aisles; rose, lancet, round-arch, clerestory windows.
- **Library:** Carnegie portico / modern glass wing / reading-room bay; arched windows with keystones or Palladian.
- **School:** 1 or 2 story; L, U or bar plan; gym block; long window bands with transoms.
- **Post office:** flat federal block or small hip-roof branch; loading dock; tall federal windows with lintels.
- **Fire station:** 1–3 bays; hose tower left/right/none; living-quarters wing; small upper windows; glazed bay-door panels; at night lit apparatus floor + red lamp (ISO-GLOW).
- **Town hall:** dome / cupola / clock tower; portico or arcade; arched/Palladian windows.
- Civic doors: bronze or glass doubles.

## Night
Lawns and ground darken with time. Porch lights cast ISO-GLOW pools, eased on through dusk. Window glow varies per room (some dark, warm, dim) on a seeded on/off clock schedule. Subtle sky vs ground tint.

## Liveliness and weather (built, round 10)
Skip (not built, by decision): fireflies, flags, curtains, grass ripple, TV flicker, pulsing lamps, click-to-open doors/windows, lightning, hail, debris.
Motion stays small and slow. Everything runs on one core.js-style `~33 ms setTimeout` loop (these pages have no `ui.animate`; same pattern, NOT `requestAnimationFrame`) so headless shots capture it. All motion derives from a single animation clock `CLOCK` (seconds) + seed; `dt` is wall-clock so speed is fps-independent. Anything that moves is re-sorted in draw order every frame (the scene is fully rebuilt each frame).

**Season + weather (seeded per page).** One `SEASON` (spring|summer|autumn|winter) and one `WEATHER` per page, both hashed from all the lot seeds, so ground, foliage, roofs and sky move together. Weather is drawn only from a **season-legal pool**: winter → clear/overcast/fog/snow; autumn → clear/overcast/fog/rain/leaves; spring+summer → clear/overcast/fog/rain. A single page reroll keeps the page season/weather; "reroll all" may change them. `?season=` and `?weather=` URL params override for screenshots ONLY (not controls; `bare` aliases to `winter`). Clouds/ground/roof/sky tints, shadow softening and sun-warmth scale per weather.

**Performance.** Model + projection frame are cached per seed (`buildCard`); the per-frame hot path (`drawCard`) only re-runs the drawing. Redrawing all cards at once blocks ~100 ms, so ambient frames are STAGGERED a few cards per tick; a card mid-reroll redraws every tick for smoothness.

**Controls.** The ONLY new control is the time-lapse **Play** button beside the time slider: plays the day ~0.55 h/s and stops the instant the slider is touched (pointerdown/input); parks at 23:00, restarts from dawn.

**Liveliness.** Lit windows follow a seeded per-window clock schedule (on ~17–20h, off ~21h–after-midnight; ~¼ stay dark; some dim), gated by real darkness. Porch/entry lamps fade in at dusk (eased ISO-GLOW pools, not a hard switch). Cloud shadows drift slowly across the lot (crisp low-opacity polygons, a seeded page wind; reduced under cloud, absent at night). Tree sway is a small per-species rotation about the trunk base (palms/dune loose+quick, conifers/oaks stiff+slow; bare winter trees don't sway). Chimney smoke rises slowly in autumn/winter OR at night, and ONLY where the grammar has a real chimney (houses chimneys; civic `feat.chimney` — civic types without one get none).

**Weather geometry.** Fallen snow is an engine primitive (`snowFace`) laid on each visible, not-too-steep roof slope, shaded by the slope normal with a wavy eave lip + short icicles; shingle coursing/moss are hidden under snow; flat decks, hedges and shrubs get snow caps; ground whitens. On civic, snow caps cover the MAIN roofs (via the shared `face()` hook); smaller civic roofs (spire, dormers, cupola, portico) read snowy via roof tint, not their own cap geometry. Falling snow/rain/leaves are screen-space overlays per card (like the fog veil), seeded + `CLOCK`-driven. Rain adds a wet sheen + seeded puddles; at night each puddle carries a crisp warm ISO-GLOW reflection of the lit windows; roofs read wet via tint. Leaves: recolored canopies, scattered leaves on the ground, a few drifting down. Overcast/fog = greyed/flattened sky, dulled ground, softened shadows, per-card haze veil (fog strongest).

**Animated reroll.** A rerolled lot (per-lot and reroll-all) assembles in phases — foundation → walls → roof → lot items (trees, fences, plants, mailbox) — each easing in (rise + fade) via core's `ease`, ~1.2 s total, with a slight per-card cascade on reroll-all. Draw order stays correct throughout (each part fades/rises on its phase schedule within the normal depth sort). Initial page load and headless shots render FULLY ASSEMBLED (no animation on first load); only a user reroll triggers it.

## Workflow
- Branches only. No pull requests unless Dean explicitly asks. Current working branch: `round-7` (carries rounds 7–9+).
- Builds: Kowalski Minion via Claude CLI on Dean's account by default; Cursor cloud agent only when Dean chooses it.
- Each round: brief, implement as generator rules, render the same-seed day + night shots, commit, report branch, commit SHA, shot paths, anything thin/skipped. Proactive improvement ideas welcome; Dean decides.
- Never print tokens. Push with GITHUB_TOKEN via git http.extraheader.

## Decision log
- 2026-10-19: houses + parallel civic generator; realistic, fictional, no street.
- 2026-10-20: engine base rules mandatory; no tests/audits/sweeps, rules in generator; no customizer controls; same seed day/night; 8 new house styles; variation components per style/type; window and door conventions; tower depth fix; systemic depth order and wall-attached parts; porch beams from columns; tree/chimney/tower/lot rules; liveliness + weather direction.
- 2026-10-20 (round 10, built): liveliness + weather + animated reroll on both pages (see "Liveliness and weather"). Page-seeded SEASON (spring/summer/autumn/winter) and WEATHER from season-legal pools; `?season=`/`?weather=` are screenshot-only overrides, never controls. Single `CLOCK` clock on a ~33 ms setTimeout loop (not rAF); model/frame cached per seed, ambient redraw staggered a few cards/tick, cards mid-reroll redraw every tick. One new control only: a time-lapse Play button beside the time slider (stops on slider touch). Lit windows on a seeded per-window on/off schedule; porch lamps eased on at dusk; drifting cloud shadows (seeded wind, reduced under cloud, none at night); per-species tree sway about the trunk base (bare winter trees still); chimney smoke only in autumn/winter or at night and only where a real chimney exists (civic = `feat.chimney`). Weather geometry: `snowFace` snow caps follow each visible roof slope (civic: MAIN roofs only; smaller roofs read snowy by tint) with eave lip + icicles, snow on decks/hedges/shrubs/ground; falling snow/rain/leaves are per-card screen-space overlays; rain adds wet sheen + puddles that carry a crisp warm ISO-GLOW reflection of lit windows at night; leaves = recolored canopies + scattered + drifting; overcast/fog greyed + dulled + haze veil. Reroll assembly reveals foundation → walls → roof → lot items (rise+fade via core `ease`, ~1.2 s, slight cascade on reroll-all); initial load and headless shots render fully assembled (no first-load animation).
- 2026-10-20 (round 11 lock): added "Composition lock (round 11+)" as a non-negotiable rule — round 11 is liveliness/interactivity only; framing, camera/perspective, and every house, civic building, road and tree stay exactly in place; all new content (season toggle, seasonal props, drifts, snowman, icicles, snow angels, fall/spring props) sits on top of the existing composition; the carried-over tree item means fixing existing trees' shape/size in place, not moving or adding any. Round 11 shots are compared to round 10 shots at the same seeds to confirm positions match. A season toggle is now an allowed control from round 11 (SEASON only; weather stays seeded).
