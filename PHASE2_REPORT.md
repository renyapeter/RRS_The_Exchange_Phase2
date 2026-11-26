# Phase 2 Report: Block Bros: Creeper Kingdom
**Refined by team RuReSa** · original by team Ding Ding (SAMURAI-75/DD_The_Exchange)

Every bug below was **reproduced by running the original `game.js`** (headless test harness) and **re-tested after the fix**. A stress test then ran **1,000,000 frames** (4 parallel workers) across every world × difficulty × solo / co-op / race, with random input and every new feature active, checking invariants every frame (no NaN positions, hearts ≤ max, coins ≥ 0, block bag 0–30, particle cap). Result: **0 errors, 0 invariant violations**.

## 🐞 Bugs found and fixed (16)
| # | Bug | Proof on original code | Fix | After |
|---|---|---|---|---|
| 1 | **Infinite score farm:** points awarded before the "keep the better shield" check, and the rejected shield is never removed | **+3,000 points in 1 s** standing still | Decide on the shield first, then score | +0 |
| 2 | **Mega Heart lost on death:** `killPlayer`/`respawnPlayer` reset `maxhp = 3` | 4 → **3** hearts after one death | Hearts stored per run (`baseHearts()`) | 4 → 4 |
| 3 | **Pause "Q quit" = Player 1's Shield key** | Q while paused → **title screen** | Quit moved to **X** | Stays paused |
| 4 | **Hurt or killed after touching the flag** (world keeps simulating during the clear) | Hearts 3 → 2 under "LEVEL CLEAR" | Invulnerable during `clear` | Safe |
| 5 | **Continue drops Mega Hearts** | 4 → **3** | Hearts, perks, blocks and wolves saved and validated | 4 |
| 6 | **Race exploit:** co-op Team Boost works off your opponent | vy **−1050** in race | Co-op only | Normal jump |
| 7 | **Enderman teleport erases progress** (first half of the level, even past the checkpoint) | col 184 → **15** (cp 115) | 6–30 blocks back, never behind the checkpoint | 184 → ~174 |
| 8 | **Typing a name with "M" toggles mute** | "SAMURAI" → sound off | Mute ignored while typing | Unchanged |
| 9 | **Shield blocks attacks from behind** | Arrow from behind absorbed (100 → 66 %) | Blocks only from the front | Hit from behind hurts |
| 10 | **Blasted "?" block loses its power-up forever** | Regrows as empty "U" | Drops its contents when destroyed | Item spawned |
| 11 | **Stomp clips the player into the ceiling** (fuzz-found; Team Boost too) | Player inside a solid block | Collision check, revert if blocked | Clear |
| 12 | **"Plays" inflated by Continue** | 1 → **2** plays | Continue doesn't record a play | 1 → 1 |
| 13 | **Co-op partner misses the +500 clear bonus** while respawning | +500 vs **+0** | Bonus for every player still in the game | +500 / +500 |
| 14 | **Shield wear re-rolled every frame** (free rerolls on Hard) | Code path | Rolled once per shield | Fixed |
| 15 | **Errors swallowed:** the same error logged 60×/s, game runs broken | Design | Logged once and shown on screen | Visible |
| 16 | **Particle cap leak** (gun muzzle flash and fire trails skip the 700 cap) | Stress test hit 701+ | Hard cap after each update | 0 in 1M frames |

Screenshots of every bug, rendered from the **original** code: **Phase2_Findings_BlockBros.docx**.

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
| 🏆 **17 achievements + toasts** | Xbox / Steam | Pop-up toasts in game. **Press A on the title screen** to see them all (Untouchable, Pogo Master, Good Boy, Shocking!, Undercover Creeper…). Saved in the browser |
| 🌸 **New world: Cherry Grove → Ancient City** | Minecraft 1.20 | A 4th world on the map screen. **Cherry Grove**: pink blossom forest, falling petals, cherry-plank tiles and its own music. Its goal is a **portal** that **teleports you to the Ancient City**: deepslate and sculk, soul lanterns, a darkness effect and eerie music |
| 👂 **Sculk shriekers + the Warden** | Minecraft Deep Dark | 6 sculk sensors: run past them and they **shriek**. 3 shrieks **summon the Warden** (huge, 2-heart hits, **sonic boom through walls**, pulsing darkness). **Hold crouch to sneak past silently**. Beating it gives +1000 points and Echo Shards |
| 🎒 **Minecraft-style inventory** | Minecraft | Press **I / Tab** (gamepad Select): a classic grey 9×3 grid plus hotbar with pixel icons and counts, a player preview and stats. Shows weapons, elytra, shield %, wolf, perks (as enchanted books), coins, keys, blocks and **valuables**: chests now also drop **Diamonds, Emeralds, Gold, Amethyst and Echo Shards** (worth points, saved with your run) |
| 👻 **Ghost replay** | Mario Kart time trials | Solo: your best clear of each level plays as a see-through "BEST" ghost to race against. Saved per level and difficulty |

## 🛡️ Exploits we prevented in our own features (cross-check)
- **Sky towers:** building blocks up to the top of the screen let you walk *over* locked doors and team gates. Building is now limited to the lower 7 rows and banned within 2 tiles of a closed door or gate.
- **Pearl / elytra past doors:** doors and gates are full-height solid columns, so pearls stop at them (tested).
- **Race fairness:** no wolves or bones in races. **Crazy mode:** no chests (it already has guns), so there are no key conflicts.

## 🧪 Testing
- Headless harness (Node + stubbed canvas) that loads the real `game.js` and drives its internals.
- **Before/after proof for bugs 1–13** (table above): each one reproduced on the original `game.js`, then re-tested on our build.
- **Fuzz testing with invariant checks** on the original (stuck-in-wall, NaN, negative lives…) found bug 11.
- **24 feature checks:** chests spawn; combo builds up; pogo bounces; bow fires and empties; TNT explodes; pearl teleports (433 px); trident returns; morph makes you immune and ignored, and explodes; elytra caps fall speed; wolf tames, bites and catches up; death clears weapons; ghost saves and loads; continue restores the wolf; no wolves in race; no chests in Crazy.
- **Stress test:** 1,000,000 frames, all worlds, modes and features, **0 errors**.
- Played in Chrome: title → customizer → level, the new HUD, building and the day cycle.

## Known limitations (left for future work)
No touch controls yet. Single 1,900-line `game.js` (not refactored, to avoid regressions in a 90-min window).
