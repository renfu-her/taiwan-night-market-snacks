# Taiwan Night Market Snacks

English | [繁體中文](README.zh-TW.md)

**臺灣夜市橫向捲軸** — a side-scrolling pixel game set in a Taiwan night market.

Current version: **v0.2.1** (2026-12-14)

Run through the night market, collect randomly generated snacks, fight enemies
with night-market weapons, heal up with bubble tea, and take down three food
bosses: the Chicken Cutlet King, the Sausage King, and the Steak King.

Built with the [pixelcore](https://github.com/xikhar/pixelcore) skill.

Play in the browser: https://renfu-her.github.io/taiwan-night-market-snacks/
Companion game: [Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps)
(the DOOM-style first-person version, playable in the browser at
https://renfu-her.github.io/taiwan-night-market-fps/).

## Demo screenshots

Level 1, Chicken Cutlet Street — boss: Chicken Cutlet King. The HUD shows
hearts, snacks, score, the weapon bar, and the Auto indicator.

![Demo: Level 1 Chicken Cutlet Street](screenshots/demo-level1.png)

Ending screen after defeating all three bosses — total score 13350,
30 snacks collected, with the weapon inventory and Auto still visible.

![Demo: Thanks for Playing ending screen](screenshots/demo-ending.png)

## Current status

v0.2.1 is playable and feature-complete for its current scope:

- Main menu with 1P / 2P selection and a Start button
- Three levels, each with its own boss
- Attacking enemies on the road
- Snacks randomly generated every run (type and position)
- Healing items
- Four selectable night-market weapons with Auto attack (on by default)
- Pause menu (Space): continue, restart, back to main menu, Auto on/off setting
- Ending sequence: "Congratulations!" pops up from the center of the screen,
  then "Winner", then scrolling staff credits
- 800×450 (16:9) presentation, scales down proportionally on mobile
- Synthesized music and sound effects (Web Audio, no audio files)
- Touch controls on mobile

The playable v0.2.1 build lives in this repository as a single self-contained
file, `index.html` (exported from the hosted web artifact in Muse where the
game was developed). To play it, open `index.html` in a browser, or serve
this folder with any static file server, for example:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

No build step and no dependencies are needed.

## Levels and bosses

| Level | Stage | Boss | Stomps / hits to defeat |
| --- | --- | --- | --- |
| 1 | Chicken Cutlet Street（雞排街） | Chicken Cutlet King（大雞排王） | 5 |
| 2 | Sausage Alley（香腸巷） | Sausage King（大香腸王） | 7 |
| 3 | Steak Plaza（牛排廣場） | Steak King（大牛排王） | 9 |

Bosses charge, jump with a ground slam, and fire spread shots. A boss name
and health bar appear at the top center of the screen during the fight.

Each boss looks completely different, not just a recolor: the Chicken Cutlet
King is a wide, flat, golden fried cutlet with crispy breading, pepper-salt
specks, a small bone, and a tilted crown; the Sausage King is a long, curved
red-brown grilled sausage coiled in an S shape, with grill marks, a chef hat,
and a garlic bulb in hand; the Steak King is a thick, deep-red steak with a
cream fat edge, white marbling, a T-bone, a crown, and a fork and steak knife,
the bulkiest of the three. Their collision boxes match their body shapes.

Enemies on the road chase the player, a chili shooter fires projectiles, and
a dasher winds up and charges. Touching an enemy costs one heart (5 hearts
total, shared in 2P) with knockback and brief invincibility.

## How to play

| Action | 1P | 2P |
| --- | --- | --- |
| Move | A / D (arrow keys also work in 1P) | ← / → |
| Jump | W | ↑ |
| Attack | F or J | L |
| Switch weapon | Q | . |
| Toggle weapon Auto | T | / |
| Pause | Space | Space |

Mobile: on-screen buttons move, jump, and attack (controls 1P); tap a weapon
slot in the HUD to select a weapon, and tap the Auto indicator to toggle it.

## Combat: stomping and weapons

Enemies and bosses can be defeated two ways:

1. **Stomping** — jump on top of them.
2. **Weapon attacks** — pick up night-market items and use them as weapons.
   The character visibly holds the selected weapon.

Weapons found in the night market:

| Weapon | Type | Notes |
| --- | --- | --- |
| Tanghulu skewer（糖葫蘆串） | Melee swing | Balanced |
| Grilled sausage skewer（烤香腸串） | Thrust | Longest reach |
| Ring-toss ring（套圈圈） | Thrown projectile | Ranged |
| Grilled corn（烤玉米） | Fast swing | Most uses |

Picked-up weapons go into a weapon inventory instead of replacing the old
one; duplicates stack their remaining uses. The HUD shows every weapon you
carry, highlights the selected one, and shows remaining uses. When a weapon
runs out, the game automatically switches to the next one. With no weapon,
attacking is a bare-handed punch.

### Auto attack

Weapons use **Auto attack by default**: when an enemy or boss enters the
selected weapon's range, the character attacks automatically, respecting the
normal cooldown and use count. With no target in range, nothing is wasted.
Auto never moves or jumps for you — positioning and stomping are still manual.

Auto can be turned off in the settings (main menu or pause menu, per player
in 2P). Turning it off switches to manual attack and is remembered across
levels and restarts within the same run; starting a new game from the main
menu follows the main-menu setting, which defaults to on. The HUD always
shows whether you are in Auto or manual mode.

## Snacks and healing

Each level randomly generates 10 snacks per run — bubble tea, fried chicken
cutlet, tanghulu, sausage, steak, and more — with random types and positions
on reachable ground and platforms.

Healing items are night-market drinks with a pink "+1♥" badge so they are
easy to tell apart from score snacks: bubble tea（珍珠奶茶）, winter melon
tea（冬瓜茶）, and lemon aiyu（檸檬愛玉）. Each level has 3, including one
before the boss fight, and defeated enemies can also drop them. A healing
item restores 1 heart up to the maximum of 5; at full health it gives 150
points instead.

## Ending

Defeating the Steak King in level 3 plays the ending sequence:

1. **Congratulations!** pops up from the center of the screen, with stars and
   fireworks
2. **Winner** appears in the center with a crown
3. Scrolling staff credits — who did what:

   - Game Design / Director — Ren
   - Programming / Pixel Art / Music — 阿晶 (Muse)
   - Level Design — Ren & 阿晶
   - Boss Design — the three Boss Kings
   - Engine / Skill — pixelcore
   - Special Thanks — Taiwan night market food stall vendors
   - Thanks for Playing!

After the credits, the final score and snack count are shown with
"Play again"（再逛一次） and "Back to main menu"（回主選單） options.

## How it was built

This game was built iteratively with the
[pixelcore](https://github.com/xikhar/pixelcore) agent skill
(installed locally at version 0.2.0) for pixel games, side-scrollers, and
pixel animation.

Honest build history:

1. **First prototype (pixelcore engine)** — a single-level night market with
   six stalls and 10 snacks to collect. Packaged as a single HTML file using
   the pixelcore WebGL engine through a `data:` import map, it showed a black
   screen in the preview panel: only the HTML touch controls rendered. Logic
   tests had passed, but the game had not been visually verified — that was
   the real bug in the process.
2. **Rebuild (Canvas 2D)** — the game was rebuilt as a hosted web artifact
   using plain Canvas 2D and inline script, with no WebGL, external modules,
   or import maps. Every change after that was verified with actual
   screenshots (desktop and mobile) plus logic tests.
3. **Presentation** — display changed to 800×450 (16:9), rendered internally
   at that resolution for clarity instead of CSS-upscaling, scaling
   proportionally on smaller screens.
4. **Gameplay recording** — a 15.6-second full-playthrough MP4 (all 10
   snacks, score 1100, music and sound effects) was recorded and posted to
   Instagram and Threads. The pixelcore skill's own `record` function could
   not run in this environment because headless Chrome cannot launch here
   (a browser startup policy restriction), so the video was produced by
   equivalent frame-by-frame rendering matching the game. This limitation is
   still true today: pixelcore's Chrome-based screenshot/recording scripts
   cannot run in this environment, so visuals are verified by opening the
   game in a browser instead.
5. **v0.2.0 expansion** — added step by step at the director's request:
   three levels with bosses, attacking enemies, randomly generated snacks,
   main menu with 1P / 2P, Space pause with continue/restart, the
   Congratulations / Winner / credits ending, healing items, four
   night-market weapons usable alongside stomping, weapon selection with an
   inventory, and Auto attack on by default with a setting to turn it off.
6. **v0.2.1** (2026-12-14) — each boss got a completely distinct appearance
   (wide golden chicken cutlet, coiled red-brown sausage, thick marbled
   steak), verified with close-up screenshots of all three bosses.

Each feature was checked with automated logic tests (for example: stomping
vs. weapon damage on enemies and bosses, healing capped at 5 hearts, Auto
attacking only when a target is in range, Auto-off persisting across levels)
and with screenshots of the menu, gameplay, pause, and ending screens.

## Tech

- Canvas 2D rendering, 800×450 internal resolution
- Plain JavaScript, no build step for the playable artifact
- Web Audio synthesized music and sound effects
- [pixelcore](https://github.com/xikhar/pixelcore) skill for the pixel-game
  workflow (Node ≥ 22 and ffmpeg available; Chrome headless scripts blocked
  in this environment, see above)

## Credits

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Level Design — Ren & 阿晶
- Boss Design — Chicken Cutlet King, Sausage King, Steak King
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
- Special Thanks — Taiwan night market food stall vendors

Thanks for Playing!
