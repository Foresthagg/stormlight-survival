# Stormlight Survival — handoff for Claude Code (and any AI collaborator)

Owner: Forest (GitHub: Foresthagg). This game is designed by Forest and built iteratively with Muse (their personal AI assistant, "Wiccan"). You are being brought in to help work on it. Forest directs; ask before big design changes.

## What this is
A Stormlight Archive-themed Magic Survival-style roguelike. Single Radiant character; at match start the player swears to one of the 10 Radiant Orders (Windrunners, Skybreakers, Dustbringers, Edgedancers, Truthwatchers, Lightweavers, Elsecallers, Willshapers, Stonewards, Bondsmiths), each with its correct two Surges, signature skill, 3-skill pool, +25% own-Order damage.
- Virtual joystick (touch/mouse) + WASD/arrows; attacks are automatic.
- Level-ups offer 1 of 3 skills from ALL Orders, with Skip (refunds half the level XP) and a Combinations list (16 fusions). Choosing a level-up or opening a skill chest fires a burst that clears nearby enemies; boss chests do not.
- A boss comes every 2:30 and every fourth one is Odium. Normal: Eshonai 2:30, Vyre 5:00, Odium's Champion 7:30, Odium 10:00 (win). Endless goes on through `BOSS_ROWS`, with Odium at every 10 minute mark. Bosses pause the run timer/spawning; on death remaining enemies die, chest + magnet + heart drop, timer stays paused until chest/magnet picked up.
- Shops spawn before big bosses, pause the fight while open, sell artifacts (rarity: common 70 / uncommon 140 / rare 240 / epic 400) + healing/rerolls. Currency is per-map broams, paid by XP spheres.
- 8 maps (Shattered Plains, Urithiru, Kholinar, Thaylen City, Shadesmar, Shinovar, Purelake, Kharbranth), random each run, endless scrolling ground art, no decor collision.
- Home screen: Play / Orders / Items. Records save in localStorage in this static version.

## Code layout
`index.html` is a single self-contained file: React library code first, then the game source after the "GAME SOURCE" banner comments (data / styles / art / maps / App sections). It is unminified. Edit the game sections; keep it a single file (plus the `audio/` folder) with no build step and no external API calls (Google Fonts with fallback is the only external request). The Muse version has a Dev Window (visual styles, performance modes, swarm stress test) — this GitHub version must NOT include dev tools; default style + Auto performance are locked silently.

## Performance rules (hard-won, do not regress)
Forest playtests on a phone; lag is the #1 enemy. Simulated fps is not proof — Forest's device verdict decides.
- Map: world-anchored 512px cached chunks with prefetch; scrolling must be pure blits. NEVER repaint the whole ground tile periodically (that was the main movement-lag bug).
- Hero/elites/bosses/enemies: baked cached sprites, not live vector drawing per frame.
- Enemy cap ~150 active with overflow merging into existing enemies (HP/XP/damage grow).
- Quality governor: steps down fast on sustained slowness, ignores isolated hitches, recovers when headroom returns. Decorative FX cut hard below explicit High.
- Input: joystick/buttons same-frame, no React state in the input path, no tap delay/zoom/scroll interference.
- XP spheres: big, bright, dark-outlined, glowing — playtesters couldn't see small ones.

## Engine notes (Claude pass, Dec 2026) — do not regress
- Enemy sprites: one atlas canvas per look (`enemyAtlas`), with 6 walk phases, facing, hit flash, shadow and faction outline baked in. Keys must not depend on quality or crowd size, or art re-bakes mid-fight. `warmEnemyArt` bakes upcoming looks early.
- Bosses must go through the baked `drawBossFigure`; `drawBossFigureDirect` uses `ctx.filter` and is far too slow per frame.
- Map chunks paint in four 256px quarters. `prefetchMapChunk` paints one quarter per frame ahead of movement. The cache limit scales with the number of visible chunks; a fixed limit made large screens repaint constantly.
- Chunk edges snap to device pixels to avoid hairline seams.
- XP gems are blits from `gemSheet`. The vignette and ink frame are CSS (`.arena-frame`), not a canvas blit.
- Enemies draw in depth order. Bosses, shops and boss rewards get edge pointers when off screen.
- The quality governor waits longer before raising quality again if the last raise failed.
- Normal mode: only the 10:00 finale spawns the final boss (the 4th regular timer used to spawn it a second time).
- `index.html` uses precompiled Tailwind: new utility classes do nothing unless their CSS is added; use inline styles.
- Balance numbers were not changed in that pass (they were in the next one, below).

## Second Claude pass (Dec 2026): bugs, balance, look
Effects
- Glows, projectiles, orbit orbs, shockwaves, kill puffs and enemy shots are baked sprites (`fxSprite` and friends, just above `drawGame`). Add new effects there and blit them. Do not go back to per-frame vector drawing.
- Enemy shots have a dark centre and coloured rim; player shots are white-hot. Keep that split, it is how you read danger.
- `drawMapLight` uses one small repeating tile per map. Painting gradients per chunk doubled chunk cost.
- Anything drawn as a line across a map must sample world coordinates (see `lineX`), or it breaks at chunk seams.
- The menus are one dark storm theme on every device (there is no light mode now).
- Check layouts with Cinzel loaded. It is much wider than the fallback font and used to clip Order names on phones.

Skills
- Orbit skills hit what they touch, with a re-hit time per enemy. Recharge bonuses spin the ring faster.
- Extra bolts pick separate targets and lead walking enemies. Novas and beams only fire when something is in reach. Beams aim down the fullest line. Rain spreads over different targets.
- Chains gain a link per level, and spare links re-hit the last target at half power. Chain and beam damage was raised because both were far behind every other kind.

Spawns and difficulty
- `spawnPoint` places enemies just past the real screen edge (min 350px). `spawnPace` gives a 24s push / steady / lull rhythm that averages about 1. Some batches arrive as a pack. Stragglers rejoin ahead of the player.
- Early enemy health is slightly lower than before (minutes 0 to 5). Do not re-harden it without asking Forest.
- Bosses from the third on have 1.9x health, and the final Odium has 30000 base (was 8200). He used to die in about 3 to 11 seconds of a simulated run.
- These numbers come from a simple autopilot playing full runs, not from people. Forest's and Danny's playtests outrank them.

## Third Claude pass (Dec 2026): Hexmoor art style and playtest notes
This section wins where it differs from the ones above (ink frame, `cel`/`hybrid` styles, Cinzel and faction outlines are gone).

Look (matches Forest's other game, Cursewake, which was called Hexmoor until Dec 25, 2026)
- Flat chunky shapes with no outlines: one body colour, a darker bottom band, a soft highlight, big cream eyes. Bosses wear gold crowns. The Radiant is a chunky knight in pale steel Shardplate (Forest asked for knights, not hooded figures), with plume, cape, tabard, eyes and Shardblade in the Order's colour.
- Creatures are drawn by `drawCreature` from `ENEMY_ART` and `BOSS_ART` (a body shape plus colours and extras), then baked into the atlases. To add an enemy, add an entry there.
- Every skill and combination has its own shape, in play and as an icon (Forest asked for this: none may look like a recolour of another). The art lives in the "spell art" section: `FX_NOVAS`, `FX_STRIKES` (rain), `FX_CHAINS`, `FX_BEAMS`, `FX_AURAS`, `FX_ORBS`, and `FX_HEADS` + `FX_TAILS` for projectiles. A new skill needs one entry in the table for its kind; `drawSpellIcon` builds the icon from the same art. All of it is baked and blitted.
- Ground is `GROUND` (palette per map) painted once by `groundFor` into a seamless tile, plus `LANDMARKS` per map. Both only run when a chunk is painted.
- Fonts: Grenze Gotisch 700 for headings, Alegreya Sans for everything else. Grenze Gotisch is unreadable in capitals: pass names through `properCase`.
- Panels are dark green (#1d2e27) with a coloured border; main buttons are cream; gold means a combination or a reward.

Rules from Forest's Hexmoor playtest notes
- Combinations need BOTH skills at level 5. The two become one skill and both can be learned again. Level 1 of a combination deals about 1.2x of both maxed parts together against a swarm, and it grows 15% per level (normal skills grow 38%).
- Skills that pair with one you own are offered more often. Without that, most runs never saw a combination.
- Elites drop a skill chest (blue trim, 1 of 3 skills, can be skipped). Only bosses drop artifact chests; shops still sell artifacts.
- The pause screen shows every stat, the skills and the combinations. The full combination list opens on its own.

Mobs and Odium (Forest, Dec 2026)
- Mobs are Stormlight foes only, in six `FACTIONS`: Parshendi, corrupted Parshendi (black skin, violet shell, red light), voidspren, the Fused, the Unmade, Odium's own (gold light). Each boss def names its faction. The human and beast mobs are gone; Sadeas, Mraize and the others remain as Endless bosses.
- Endless Odium gets stronger each fight (`rank`): more health, 15% more damage per fight, bigger, one more attack from `ODIUM_DEF.extra`, and tougher summons from `ODIUM_HOSTS`. His first fight is the same in both modes.
- The `singer` body in figures draws every Parshendi and Fused: change colours, `crest`, `arms`, `robe`, `plate`, `gem`.

## Fourth Claude pass (Dec 2026, v4): what Cursewake gained, reworked for Stormlight
Forest asked to bring over the Cursewake updates that fit. This section wins where it differs from the ones above.

In a run
- Bosses are fought in a ring of standing stones (`g.arena`) that goes away when the boss dies.
- `LEADS`: after making a combination the player picks which of its two surges leads. Each of the ten surges has one effect (`leadHit`). `leadsFor` lists a combination's two.
- `GLYPHS`: level-up cards (from level 6) that change one skill. A combination keeps the glyphs of both halves.
- `BARGAINS`: a fourth card in boss chests, stronger than an artifact but with a cost for the whole run. A shop can break the latest one.
- Rerolls: one free per run, then broams (`payRoll`). `SPREN` are short pickups at the end of sphere trails. A chrysalis holds an artifact and wakes a swarm.
- Three artifact families came in: Wit's Gifts, The Oathpact, Voidlight Relics.
- Movement eases in and the camera looks a little ahead (`g.vx`, `g.camX`).

Between runs
- `OATHS`: each Order has a talent, and speaks Ideals by beating 1, 2 and 4 bosses in one run.
- `TOWER`: gemhearts (`payOut`) buy small permanent upgrades, refundable at any time. Upgrades stay small so that a first run is still fair.
- The Everstorm (`g.storm`, 0 to 3) spreads in Endless after each Odium. The Everstorm mode starts at 2 and opens after a Normal win.
- Saved in localStorage: `stormlight-survival-oaths`, `stormlight-survival-map`, `stormlight-survival-music`. Keep these keys, or convert old saves.

Music
- `audio/` holds the tunes: `moon-*` on the maps, `fire-*` for big bosses, 1 to 4 by storm stage. They are fetched when needed and dropped after. This folder is the one exception to the single-file rule; without it the game still runs, silently. See `audio/CREDITS.txt`.

Left out on purpose: Cursewake's spell splits at level 5 (30 skills would need 60 shapes that all look different), levels 6 to 8, level gates on combinations, and maps that unlock one by one.

Checks: a simple autopilot (60 Normal runs per version) lived a little longer than in v3.3, with an empty Tower. Drawing time was the same within the noise on a computer. Phone speed is not measured.

## Workflow
- Work on a branch, open a PR, describe what changed and how you verified it. Muse reviews and ports approved changes into the playable Muse version; Forest tests there before anything goes live publicly.
- Update this file when you learn something durable (design decisions, perf findings, balance changes).
- Balance ground truth comes from Forest and Danny (Forest's brother, playtester). Early game was too hard (couldn't use the 4:30 shop, not enough damage) — enemy scaling was softened early, blending back by 10:00. Don't re-harden early game without asking.

## Known open items
- Real-device lag verdict after the map-chunk fix: pending Forest's test.
- Campaign mode is designed in notes only — do not build until Forest asks. The Tower is a small upgrade shop from Cursewake, not that mode.
