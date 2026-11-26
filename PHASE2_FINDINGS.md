# Phase 2 Review: *Block Bros: Creeper Kingdom* (team Ding Ding)
**Reviewed by:** RuReSa · **Repo:** SAMURAI-75/DD_The_Exchange · **Scope:** `game.js` (1,819 lines), `index.html`, README, FLAWS.md

**Summary:** an ambitious, feature-rich Mario × Minecraft platformer (3 worlds, 2 bosses, co-op, drag race, Crazy mode, shop, customizer). The core plays well, but we found **5 logic bugs** (one lets you farm unlimited points, one wipes purchased upgrades), **3 design flaws**, and big gaps in **accessibility, replayability and code structure**.

## 🐞 Bugs (verified in code)
| # | Severity | Bug | Where | Repro / effect |
|---|---|---|---|---|
| 1 | 🔴 High | **Infinite score exploit:** points are added *before* the "keep the better shield" check, and the worse shield is never marked taken | `pickup()` ~L624–630 | Pick up a shield, then stand on a worse one: **+50 points every frame (~3,000/s)**. Breaks race scoring and records |
| 2 | 🔴 High | **Mega Heart purchase is lost on death:** `killPlayer` and `respawnPlayer` hard-reset `maxhp = 3` | ~L671, L680 | Buy Mega Heart (10 coins), die once: back to 3 hearts. Paid upgrade wasted |
| 3 | 🟠 Med | **Pause menu "Q = quit" is also P1's Shield key** | ~L1184 | Pause mid-fight while habitually tapping Q: instantly quit to title, losing the current level |
| 4 | 🟠 Med | **You can die after touching the flag:** the world keeps simulating during the 2.2 s "clear" celebration, so mobs and projectiles still hit players; dead players also miss the +500 clear bonus | `levelClear()` L1023, update loop | Touch the flag with a skeleton or creeper nearby: you lose a life during the victory screen |
| 5 | 🟡 Low | **Saved runs drop progress:** `continueRun()` restores coins and sword but not Mega Hearts, power-ups or shields | `continueRun()` ~L453 | Press L to continue: max hearts are back to 3 |

## ⚠️ Design flaws
- **Enderman teleport can erase progress:** it sends you to a random column in the *first half* of the level (`irand(10, w/2)`), so after the checkpoint it throws you back up to ~120 blocks.
- **Same levels every run:** generation is seeded by the level number (`mulberry(n*9973+7)`), so every playthrough is identical. There's no replay value beyond best time.
- **Errors are silently swallowed:** the `try/catch` around `update()`/`render()` logs to the console every frame and the game keeps running in a broken state. Bugs are hidden instead of surfaced.

## 🧩 Missing / needs improvement
- **Keyboard only:** no **gamepad** (Gamepad API) and **no touch controls**, so it's unplayable on phones and tablets, and 2-player needs one shared keyboard.
- **No key remapping:** only a WASD/arrows swap. Conflicting keys (Q, Enter) can't be changed.
- **No volume control:** mute only, and music and SFX can't be set separately.
- **Onboarding:** 9+ controls per player with no tutorial or first-level prompts. New players miss shield, crouch and team boost.
- **Accessibility:** no colour-blind safe palette (green creepers on green hills was already an issue, FLAWS #3), no reduced screen-shake option, and the canvas is not screen-reader friendly.
- **Code structure:** one 1,819-line `game.js` with global state (`G`), magic numbers and no tests. That makes it hard to extend safely.
- **Minecraft identity is thin:** you can't **mine or build** (the core Minecraft verbs), and there's no day/night cycle or crafting. It's "Mario with mob skins" more than a true remix.

## ✅ What works well (credit where due)
Fixed-timestep physics, coyote time and jump buffer, safe respawn pads, split-screen co-op with hysteresis, auto-pause on blur, capped particles and audio voices, procedural art and music, and a thorough FLAWS.md.

## 🔧 Our Phase 2 plan
1. **Fix bugs 1–5** and the enderman flaw (teleport stays near the player and never goes behind the checkpoint).
2. **Add:** gamepad + touch controls, a volume slider, and fresh level layouts per run (seed shown, so runs stay shareable).
3. **Creative upgrades:** **Mob Morph** (possess a mob and use its power), **Mine & Build** blocks, **day/night + thunderstorms** (zombies burn by day; lightning creates charged creepers), **roguelike perks** between levels, and a **tamed wolf** companion.
