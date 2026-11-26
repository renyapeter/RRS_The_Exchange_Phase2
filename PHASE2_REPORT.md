# Phase 2 Report: Block Bros: Creeper Kingdom
**Refined by team RuReSa** · original by team Ding Ding (SAMURAI-75/DD_The_Exchange)

Every bug below was **reproduced by running the original `game.js`** (headless test harness) and **re-tested after the fix**. A stress test then ran **1,000,000 frames** (4 parallel workers) across every world × difficulty × solo / co-op / race, with random input and every new feature active, checking invariants every frame (no NaN positions, hearts ≤ max, coins ≥ 0, block bag 0–30, particle cap). Result: **0 errors, 0 invariant violations**.

## 🐞 Bugs found and fixed
| # | Bug | Proof (original) | Fix | After |
|---|---|---|---|---|
| 1 | **Infinite score farm:** points awarded *before* the "keep the better shield" check, and the rejected shield is never removed | Standing on a weaker shield gave **+3,000 points in 1 s** | Decide on the shield first, then score | **+0** |
| 2 | **Shield wear re-rolled every frame:** standing on a Hard-mode shield re-rolls its 5–40 % damage until you get a good one | Code path in `pickup()` | Wear is rolled once per shield (`it.hp`) | Fixed |
| 3 | **Mega Heart purchase lost on death:** `killPlayer`/`respawnPlayer` reset `maxhp = 3` | 4 hearts → **3** after one death | Hearts stored per run (`G.bonusHearts`), `baseHearts()` used everywhere | 4 → **4** |
| 4 | **Saved run drops Mega Hearts** (continue with L) | 4 → **3** | Hearts, perks and blocks are saved and restored, with validation | **4** |
| 5 | **Pause "Q quit" = Player 1's Shield key:** pausing mid-fight could quit the run | Q in pause → **title screen** | Quit moved to **X** (menu text updated) | Stays paused |
| 6 | **Hurt or killed after touching the flag:** the world keeps simulating during the clear celebration | Damage applied in `clear` state | Players are invulnerable during `clear` | Safe |
| 7 | **Race exploit:** jumping on your *opponent's* head triggers the co-op Team Boost (9-block jump) | vy = **−1050** in race | Team boost is co-op only | Normal jump |
| 8 | **Enderman teleport erases progress:** random column in the first half of the level, even past the checkpoint | col 184 → **col 97** (behind checkpoint 115) | Teleports 6–30 blocks back, never behind the checkpoint | 184 → 178 |
| 10 | **Particle cap leak:** gun muzzle flash and fireball trails pushed particles without checking the 700 cap | Stress test hit 701+ | Hard cap enforced after each update | 0 violations in 1M frames |
| 9 | **Errors silently swallowed:** `try/catch` logged the same error 60×/s and the game kept running broken | Design | Each distinct error is logged once and shown on screen for 6 s | Visible |

## ✨ Features added
| Feature | Inspired by | How to use |
|---|---|---|
| 🎮 **Gamepad support** (2 pads, menus too) | Every console platformer | Stick/D-pad move · A jump · X sword · B fire · Y build · LB/RB shield · Start pause |
| ⛏️ **Mine & Build** | Minecraft / Terraria | **Crouch + Sword** mines brick/dirt into your bag (max 30). **E / '** places a block: in front of you (wall vs arrows) or under you in mid-air (**bridge over pits**). Crazy mode keeps bombs on that key |
| 🌗 **Day / night cycle** (Overworld) | Minecraft | 100 s cycle with a darkening sky. **At night mobs move 25 % faster**. **At sunrise zombies and skeletons burn in sunlight**, unless they're under a block (you can build them a roof… or not) |
| ⛈️ **Thunderstorms** (50 % of Overworld nights) | Minecraft charged creepers | Lightning strikes on screen, hurts mobs and players, and turns creepers into **Charged Creepers**: 60 % bigger blast, up to 3 hearts, blue sparks |
| 🧬 **Roguelike perks** | Hades / Dead Cells | The shop offers a random perk each visit (20 coins): **Double Jump, Coin Magnet, Swift Boots (+18 %), Lifesteal (+1 heart / 6 kills), Blast Armour (explosions max 1 heart)**. Saved with the run |
| 📊 **Status bar** | — | Day/night/storm, block count, owned perks and the mine/build hint |
| 🎁 **Loot chests + 5 weapons** (4 chests per level, rarity tiers) | Fortnite / Diablo / Minecraft | Touch a chest: **Common Bow** (aimed arrows) · **Uncommon TNT** (throw, big blast) · **Rare Ender Pearl** (throw, teleport where it lands) · **Epic Trident** (pierces, **boomerangs back**) · **Legendary Elytra** (hold jump while falling to **glide**) or **Morph Totem**. Use with the Fire key (G / R-Shift). Lost on death. Off in Crazy mode (it has guns) |
| 🧟 **Mob Morph** | Mario Odyssey "Capture" | Morph Totem: you become a **creeper for 12 s**. Mobs ignore you, you can't be hurt, and **Fire = explode** (5-block blast) |
| 💥 **Combos + game feel** | Devil May Cry / Hades / Celeste | Chain kills within 2.5 s for **x2 / x3 / x5** bonus points, 15 % **critical hits** (double damage, pink CRIT!), tiny **hit-stop** freezes on impacts, **slow-motion** on boss kills and x5 combos |
| 🦘 **Pogo down-slash** | Hollow Knight / Shovel Knight | **Crouch + Sword in mid-air** bounces off mobs and enemy projectiles and refreshes your double jump (on the ground, the same input mines) |
| 🐺 **Tamed wolf** | Minecraft | Skeletons drop **bones** (30 %). Grab one and a wolf follows you, **bites nearby mobs**, waits when you die and teleports back if left behind. Saved with your run. Off in races for fairness |
| 🏆 **14 achievements + toasts** | Xbox / Steam | Pop-up toasts in game. **Press A on the title screen** to see them all (Untouchable, Pogo Master, Good Boy, Shocking!, Undercover Creeper…). Saved in the browser |
| 👻 **Ghost replay** | Mario Kart time trials | Solo: your best clear of each level plays as a see-through "BEST" ghost to race against. Saved per level and difficulty |

## 🛡️ Exploits we prevented in our own features (cross-check)
- **Sky towers:** building blocks up to the top of the screen let you walk *over* locked doors and team gates. Building is now limited to the lower 7 rows and banned within 2 tiles of a closed door or gate.
- **Pearl / elytra past doors:** doors and gates are full-height solid columns, so pearls stop at them (tested).
- **Race fairness:** no wolves or bones in races. **Crazy mode:** no chests (it already has guns), so there are no key conflicts.

## 🧪 Testing
- Headless harness (Node + stubbed canvas) that loads the real `game.js` and drives its internals.
- **Before/after proof for bugs 1, 3–8** (table above).
- **24 feature checks:** chests spawn; combo builds up; pogo bounces; bow fires and empties; TNT explodes; pearl teleports (433 px); trident returns; morph makes you immune and ignored, and explodes; elytra caps fall speed; wolf tames, bites and catches up; death clears weapons; ghost saves and loads; continue restores the wolf; no wolves in race; no chests in Crazy.
- **Stress test:** 1,000,000 frames, all worlds, modes and features, **0 errors**.
- Played in Chrome: title → customizer → level, the new HUD, building and the day cycle.

## Known limitations (left for future work)
No touch controls yet. Single 1,900-line `game.js` (not refactored, to avoid regressions in a 90-min window).
