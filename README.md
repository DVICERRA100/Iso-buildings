# iso-buildings

Seeded isometric generators for fictional but believable buildings. Realistic proportions; the style comes from rendering, materials and detail.

- `houses/index.html`: thirteen house styles (colonial, cape, craftsman, ranch, modern, St. Louis, coastal, Tudor, Spanish, Queen Anne, prairie, shotgun, foursquare), each with its own grammar. Time-of-day slider with a Play button, a season control, per-lot reroll, reroll all. Round 11.
- `civic/index.html`: church, library, school, post office, fire station and town hall. Round 11.

Open either file in a browser. Reroll any lot (it assembles part by part), scrub the time of day, step the season through spring/summer/autumn/winter, or press Play to time-lapse the day. Each lot keeps its own season across rerolls; weather follows the season (seeded, not a control). Every season is built in — winter drifts, a snowman, snow angels and readable icicles; autumn leaf piles, a rake, pumpkins and blowing leaves; spring blossoms, puddles, flowers and a few birds; summer sprinklers, open windows and subtle dusk fireflies — plus sun, cloud shadows, lit windows, tree sway, chimney smoke and falling snow/rain/leaves, all on a slow shared clock. Props are settled on load and grow in after a reroll.

Built on rules from [iso-figure](https://github.com/MrBongoC/ai-iso-skill), [Colorfigures](https://april-zhu.com/colorfigures) and [ISO-GLOW](https://isoglow.dev).

## Rules and decisions

[AGENTS.md](AGENTS.md) is the source of truth for the look, the generation rules, the no-testing policy and the workflow. `CLAUDE.md` points Claude Code at it. In short:

- Realistic proportions, fictional but believable, building and lot only.
- Built on Colorfigures `core.js`, iso-figure depth order and ISO-GLOW night light; extend, never draw ad hoc.
- No test suites, audits or seed sweeps. Design rules (no overlaps, attached chimneys, porch roofs on columns, trees clear of the house) are enforced by construction in the generator. Review is visual: one same-seed day and night shot per page per round.
- Controls are only the time slider (with a Play button for time-lapse), the season control, reroll and wobble. No customizers.
- Branches only; no pull requests unless asked.
