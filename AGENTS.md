# Stormlight Survival — handoff for Claude Code (and any AI collaborator)

Owner: Forest (GitHub: Foresthagg). This game is designed by Forest and built iteratively with Muse (their personal AI assistant, "Wiccan"). You are being brought in to help work on it. Forest directs; ask before big design changes.

## What this is
A Stormlight Archive-themed Magic Survival-style roguelike. Single Radiant character; at match start the player swears to one of the 10 Radiant Orders (Windrunners, Skybreakers, Dustbringers, Edgedancers, Truthwatchers, Lightweavers, Elsecallers, Willshapers, Stonewards, Bondsmiths), each with its correct two Surges, signature skill, 3-skill pool, +25% own-Order damage.
- Virtual joystick (touch/mouse) + WASD/arrows; attacks are automatic.
- Level-ups offer 1 of 3 skills from ALL Orders, with Skip (refunds half the level XP) and a Combinations list (16 fusions). Choosing a skill or opening an artifact chest fires a burst that clears nearby enemies.
- Normal: Everstorm arc — mini-boss 2:30, big boss 5:00, mini-boss 7:30, Odium 10:00 (win). Endless: 8 rotating arcs, harder each cycle. Bosses pause the run timer/spawning; on death remaining enemies die, chest + magnet + heart drop, timer stays paused until chest/magnet picked up.
- Shops spawn before big bosses, pause the fight while open, sell artifacts (rarity: common 70 / uncommon 140 / rare 240 / epic 400) + healing/rerolls. Currency is per-map broams, paid by XP spheres.
- 8 maps (Shattered Plains, Urithiru, Kholinar, Thaylen City, Shadesmar, Shinovar, Purelake, Kharbranth), random each run, endless scrolling ground art, no decor collision.
- Home screen: Play / Orders / Items. Records save in localStorage in this static version.

## Code layout
`index.html` is a single self-contained file: React library code first, then the game source after the "GAME SOURCE" banner comments (data / styles / art / maps / App sections). It is unminified. Edit the game sections; keep it a single file with no build step and no external API calls (Google Fonts with fallback is the only external request). The Muse version has a Dev Window (visual styles, performance modes, swarm stress test) — this GitHub version must NOT include dev tools; default style + Auto performance are locked silently.

## Performance rules (hard-won, do not regress)
Forest playtests on a phone; lag is the #1 enemy. Simulated fps is not proof — Forest's device verdict decides.
- Map: world-anchored 512px cached chunks with prefetch; scrolling must be pure blits. NEVER repaint the whole ground tile periodically (that was the main movement-lag bug).
- Hero/elites/bosses/enemies: baked cached sprites, not live vector drawing per frame.
- Enemy cap ~150 active with overflow merging into existing enemies (HP/XP/damage grow).
- Quality governor: steps down fast on sustained slowness, ignores isolated hitches, recovers when headroom returns. Decorative FX cut hard below explicit High.
- Input: joystick/buttons same-frame, no React state in the input path, no tap delay/zoom/scroll interference.
- XP spheres: big, bright, dark-outlined, glowing — playtesters couldn't see small ones.

## Workflow
- Work on a branch, open a PR, describe what changed and how you verified it. Muse reviews and ports approved changes into the playable Muse version; Forest tests there before anything goes live publicly.
- Update this file when you learn something durable (design decisions, perf findings, balance changes).
- Balance ground truth comes from Forest and Danny (Forest's brother, playtester). Early game was too hard (couldn't use the 4:30 shop, not enough damage) — enemy scaling was softened early, blending back by 10:00. Don't re-harden early game without asking.

## Known open items
- Real-device lag verdict after the map-chunk fix: pending Forest's test.
- Campaign mode is designed in notes only (unlocks, meta-currency, upgrades) — do not build until Forest asks.
