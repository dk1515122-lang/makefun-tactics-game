# Thornbanner Vale — Turn-Based Tactics

[![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dk1515122-lang/makefun-tactics-game/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dk1515122-lang/makefun-tactics-game/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

Lead a five-hero banner company across a river vale in three turn-based
tactics missions: rout the raiders at **Ember Ford**, seize the **Gate-Fort**,
then defeat **Warlord Varg** in his keep. One self-contained HTML file —
every tree, house, unit glyph and sound is generated in code. No assets,
no network requests, works offline from `file://`.

![Cover — forecast combat at Ember Ford](screenshots/1-cover.jpg)

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts` and
visit http://localhost:8080).

Each turn is a **player phase** then an **enemy phase**. In your phase every
hero may move once and act once, in any order:

1. Click a hero (blue ring) — blue tiles are the move range (terrain costs
   apply), hovering shows the path.
2. Click a blue tile to move, then choose **Attack**, **Heal**, **Wait**,
   or **Undo** the move.
3. Attacking shows red range tiles; hovering a raider opens a **forecast**
   (damage, hit %, crit %, counterattack, splash) — click the target again
   to strike. Acted heroes are greyed out with a DONE mark.
4. **End Turn** (or Space) hands over to the enemy AI, which pathfinds,
   focuses wounded heroes, heals its own, and guards objectives.

Win by the mission objective (rout / seize the Gate-Fort / kill the boss)
before the turn limit; lose if the company falls. Score and an S–D grade
reward fast, clean victories and carry across the campaign.

## Your company

| Hero | Class | Role |
| --- | --- | --- |
| Bram | Knight | Armoured melee anchor (DEF 6) |
| Wren | Archer | Range 2–3, high crit, cannot shoot adjacent |
| Sable | Pyromancer | Range 1–2, flames splash adjacent foes |
| Mira | Cleric | Heals an adjacent ally for 14 HP |
| Kael | Skyrider | MOV 7 flier — crosses rivers and walls |

## Terrain

- **Forest** — move cost 2, DEF +2, +15% avoid
- **Hill** — move cost 2, DEF +1, +10% avoid, ranged units gain +1 range and +10% hit
- **Village / Gate-Fort** — DEF +2/+3, restores 4 HP at phase start
- **River / Old Wall** — impassable (the Skyrider flies over both)
- **Plain** — cost 1, no bonus

Combat uses a seeded RNG for hit/crit rolls; a defender who survives and
has the attacker in range counterattacks. Archers and crossbows cannot
counter at range 1.

## Controls

- **Mouse** — select / move / target; panel buttons for actions
- **Arrows + Enter** — move cursor, confirm
- **Tab** — next ready hero · **Esc** — cancel / undo move
- **Space / E** — end turn · **R** — restart mission · **M** — mute

## Seed

Append `?seed=123` to the URL for a deterministic battle (same seed, same
rolls). Screenshot states: `?shot=cover|battle|boss|victory&seed=1`.

## Screenshots

![Mission 2 — seizing the Gate-Fort](screenshots/2-gate-fort.jpg)
![Mission 3 — Warlord Varg](screenshots/3-boss.jpg)
![Victory screen with score and grade](screenshots/4-victory.jpg)

## Tech

Single-file canvas game (`game/index.html`, inline CSS/JS, zero external
requests). Pure game logic (BFS movement with terrain costs, forecast math,
counterattacks, greedy enemy AI, AI-vs-AI simulation) is separated from
rendering and unit-tested in Node; balance was tuned over 36 simulated
battles. Synthesized WebAudio sound effects, no audio files.
