# iso-buildings

Seeded isometric generators for fictional but believable buildings. Realistic proportions; the style comes from rendering, materials and detail.

- `houses/index.html`: thirteen house styles in the random pool (colonial, cape, craftsman, ranch, modern, St. Louis, coastal, Tudor, Spanish, Queen Anne, prairie, shotgun, foursquare), each with its own grammar, plus a log cabin on its own lot (not in the random pool, so it never reshuffles an existing seed). The cabin rerolls through footprint, pitch, porch, chimney side, dormer, a lean-to or wing, and log tone, with conifers up to about 14 m. Time-of-day slider with a Play button, a page season control, a per-lot season stepper, per-lot reroll, reroll all. Round 15.
- `civic/index.html`: church, library, school, post office, fire station and town hall. Round 15.

Open either file in a browser. Reroll any lot (it assembles part by part), scrub the time of day, step the season through spring/summer/autumn/winter for the whole page or for one lot, or press Play to time-lapse the day. Each lot keeps its own season across rerolls; weather follows the season (seeded, not a control). Summer is clear on almost every page. Every season is built in — winter drifts, a snowman on a house lot, and readable icicles; autumn leaf piles, pumpkins and blowing leaves; spring blossoms, puddles, flowers and a few birds; summer sprinklers, open windows and subtle dusk fireflies — plus sun, cloud shadows, lit windows, tree sway, chimney smoke and falling snow/rain/leaves, all on a slow shared clock. Civic lots do not get those house props: a bench and a small fountain, a winter grit bin, leaf piles, no snowman, no pumpkins, no rake, no sprinkler. Props are settled on load and in stills. During Play they build up across the day, and the occasional events show: snow sliding off a roof, clumps falling from branches, flurries, leaves blowing. Gutters, downspouts, a meter and, where the lot allows, a ground AC unit sit on the building. The Spanish courtyard gate is a walk-through arch; a civic entrance has a ramp beside it. The log cabin is stacked logs with notched corners, a stone chimney on either side, a porch on log posts, a steep gable with a dormer, an optional lean-to or wing, conifers that can reach about 14 m, a woodpile and a split-rail fence; in winter it carries a heavy roof snow and chimney smoke. At night, window light also reflects on snow and puddles. During Play each lot is a cached bitmap (wobble baked in, glow as sprites); rain, snow, and leaves draw on a canvas; trees and blossoms move by a transform. Roof snow is part of the roof face, so it depth-sorts with that slope and bakes with the lot.

Built on rules from [iso-figure](https://github.com/MrBongoC/ai-iso-skill), [Colorfigures](https://april-zhu.com/colorfigures) and [ISO-GLOW](https://isoglow.dev).

## Rules and decisions

[AGENTS.md](AGENTS.md) is the source of truth for the look, the generation rules, the no-testing policy and the workflow. `CLAUDE.md` points Claude Code at it. In short:

- Realistic proportions, fictional but believable, building and lot only.
- Built on Colorfigures `core.js`, iso-figure depth order and ISO-GLOW night light; extend, never draw ad hoc.
- No test suites, audits or seed sweeps. Design rules (no overlaps, attached chimneys, porch roofs on columns, trees clear of the house) are enforced by construction in the generator. Review is visual: one same-seed day and night shot per page per round.
- Controls are only the time slider (with a Play button for time-lapse), the page season control, a per-lot season stepper, reroll and wobble. No customizers.
- Branches only; no pull requests unless asked.
