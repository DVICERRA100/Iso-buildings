# AGENTS.md: iso-buildings

Read this before changing anything. It records every decision Dean has made about this project. If a change conflicts with this file, this file wins; ask Dean before changing a rule here.

## What this is
Seeded isometric generators for fictional but believable buildings: `houses/index.html` and `civic/index.html` (separate parallel generators, shared rendering and day/night). Building + lot only. No street, no neighborhood layout.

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
- No customizer controls (no style pickers, color pickers, toggles, option panels).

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
Lawns and ground darken with time. Porch lights cast ISO-GLOW pools. Window glow varies per room (some dark, warm, dim), seeded. Subtle sky vs ground tint.

## Liveliness and weather (agreed round 10 direction)
Keep: time-lapse play (stops on touch), windows lighting through the evening on a seeded schedule, porch lights fading on at dusk, drifting cloud shadows, gentle species-specific tree sway, chimney smoke in cold/night, animated reroll (parts assemble with core.js easing).
Weather is seeded with the season, not a control: fallen snow (roofs, ground, hedges, icicles), falling snow, rain (streaks, wet sheen, puddles reflecting window light at night), fall leaves (colored canopies, scattered and drifting), overcast/fog.
Skip: fireflies, flags, curtains, grass ripple, TV flicker, pulsing lamps, click-to-open doors/windows, lightning, hail, debris.
Motion stays small and slow. Animations run on core.js's timer (`ui.animate`) so headless shots capture them.

## Workflow
- Branches only. No pull requests unless Dean explicitly asks. Current working branch: `round-7` (carries rounds 7–9+).
- Builds: Kowalski Minion via Claude CLI on Dean's account by default; Cursor cloud agent only when Dean chooses it.
- Each round: brief, implement as generator rules, render the same-seed day + night shots, commit, report branch, commit SHA, shot paths, anything thin/skipped. Proactive improvement ideas welcome; Dean decides.
- Never print tokens. Push with GITHUB_TOKEN via git http.extraheader.

## Decision log
- 2026-10-19: houses + parallel civic generator; realistic, fictional, no street.
- 2026-10-20: engine base rules mandatory; no tests/audits/sweeps, rules in generator; no customizer controls; same seed day/night; 8 new house styles; variation components per style/type; window and door conventions; tower depth fix; systemic depth order and wall-attached parts; porch beams from columns; tree/chimney/tower/lot rules; liveliness + weather direction.
