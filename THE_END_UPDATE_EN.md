# "The End" Update: Change Summary

Plugin: **MagicAbilities_fork** (`net.trduc`, version `cjy0328`) · Java 21 · spigot-api 1.21.11

> Compiled from `CHANGELOG.md`, the source code, `config.yml` and `cooldowns.yml` in the `MagicAbilities-fork-theend` zip.
> **Note:** this build has not been compiled or tested in-game. Run `mvn package` and test on a server before using it.

---

## 1. Quick Summary

| Area | Content |
|---|---|
| New boss | Ender Dragon in The End: +100 max health (200 → 300), 3 phases, 10 moves |
| New power | `THE_END` with 6 abilities, not part of the random-power pool |
| Rewards | Damage-based scoring; the top scorer receives the "The End" power book |
| New systems | Power Books and Magic Inventory (persistent storage) |
| New HUD | On-screen cooldown list at the top-left of the screen |
| Language | English by default, clickable language picker on first join |
| New packages | `enderdragon/` (14 files) and `magicinv/` (4 files) |
| Config | `config-version: 6`, `cooldowns.yml` `config-version: 2` |

---

## 2. Ender Dragon Boss (`enderdragon/` package)

Every Ender Dragon in The End (normal respawn fight or `/summon minecraft:ender_dragon`) becomes a boss.
This is **not** the old Boss system that was removed. It is a small, self-contained listener, and each dragon gets its own "brain" (`DragonBrain`).

### 2.1 General mechanics
- **Health:** +100 max health (200 → 300), applied once and tracked in the entity's PDC (`bonus-health`).
- **3 phases by HP:** 100–70% → 70–40% → below 40% (`phase-2-hp`, `phase-3-hp`).
- **Global cooldown between moves:** 7s in phase 1, 5s in phase 2, 3.5s in phase 3.
- **Combos** from phase 2: several moves chained, with a 1.5s gap between steps.
- **Difficulty** (`difficulty`): `normal`, `hard` (default), `nightmare`. Each level adjusts telegraph time, global cooldown, extra projectiles and combo chance.
- **Damage cap:** a single dragon hit never takes more than 40% of a player's max health (`damage-cap-fraction`).
- **Safety:** no scripted move can hold the dragon for more than 30s (`control-timeout-seconds`).
- Every move is **telegraphed**, has a **counter**, and shows an action-bar warning in the player's language.

### 2.2 Dragon move table

| Move | Phase | Cooldown | Description |
|---|---|---|---|
| Breath Sweep | 1+ | 14s | Red lane warning, then a breath swath along the ground. Solid blocks stop it. Phase 3 fires 2 beams. |
| Dive | 1+ | 18s | A tracking laser locks on, the dragon lunges, then is stunned and takes +25% damage during the stun. |
| Dragon-Breath Bullet Rain | 1+ | 16s | Purple circles warn first, then real dragon fireballs rain down and leave short breath puddles. (Replaces the original End Stone rain.) |
| Shulker Volley | 1+ | 20s | Homing shulker bullets that can be shot down. They slow, with no levitation. |
| Crystal Overcharge | 1+ | 28s | A glowing crystal detonates after a countdown unless destroyed. Needs at least one live crystal. |
| Void Well | 2+ | 22s | Pull, then blast. In phase 3 it can create 2 wells when there are 2 or more targets. |
| Mirage | 2+ | 30s | 3 dragons lunge at once; 2 are ghost heads with weak damage. |
| Island Collapse | 3 | 24s | A 10x10 patch of the island vanishes and is restored from a snapshot after 25s or when the fight ends. It never collapses the middle of the island (safe radius 12). |
| Silencing Roar | 3 | 35s | Locks Ender Pearls and Chorus Fruit for 6s using the vanilla item cooldown overlay. |
| Void Annihilation (ultimate) | ≤20% HP | repeats every 60s | The dragon rises, charges for 8s, then fires 3 beam pulses at every living thing in line of sight (players and mobs). |

### 2.3 Notable details
- **Silencing Roar** is designed to feel vanilla and friendly: a warning beforehand, a chat notice, a per-second action-bar countdown and an unlock notice. Players already falling into the void are never locked. It never overlaps Island Collapse.
- **Void Annihilation:** the first cast respawns 4 crystals. Destroying all of them breaks the attack and stuns the dragon longer (`broken-stun-ticks`: 100). Crystals **respawn only once per dragon**; later casts are beams only (they hit players and other entities, and `affect-entities: false` limits them to players). The 8s charge is fixed and is not shortened by difficulty.
- **Dive** relies on `yaw-offset` to face the right way. If the dragon flies backwards, change it from 180 to 0.

### 2.4 New files
`EnderDragonBoss`, `DragonBrain`, `DragonMove`, `DragonConfig`, `DragonRewards`, `Fx`, `SweepMove`, `DiveMove`, `BreathRainMove`, `VoidWellMove`, `ShulkerMove`, `CrystalMove`, `MirageMove`, `CollapseMove`, `SilenceMove`, `UltimateMove`.

---

## 3. Dragon Kill Rewards (`DragonRewards`)

- **Points = damage dealt to the dragon + 30 for the killing blow** (`enderdragon.reward.killer-bonus`).
- The highest scorer receives the **"The End" power book**: into their inventory first, or into the Magic Inventory if the inventory is full or the player is offline.
- A ranking is broadcast to the End world (`top-lines: 5`).
- Damage is tracked in memory. **Restarting the server mid-fight resets the scores.**

---

## 4. New Power: THE_END (`PowerType.THE_END`)

Appended to the **end** of the enum, so stored saves are unaffected. Not part of the random-power pool. Code: `TheEndPower` and `TheEndProjectiles`.

| Slot | Ability | Cooldown | Description |
|---|---|---|---|
| 0 | Dragon-Breath Rain | 22s | Rain of 16 dragon-breath fireballs on a radius-6 circle, max aim range 30 blocks, 4 damage each. |
| 1 | Void Well | 18s | Pull within radius 8, then a blast of radius 4.5 for 10 damage. |
| 2 | Breath Sweep | 8s | Sweep 18 long and 5 wide for 6 damage, leaving a lingering zone (2 damage). |
| 3 | Lunge (Dive) | 12s | Dash 14 blocks, 9 path damage, 6 slam damage in radius 4 on landing. |
| 4 | Shulker Bullets | 14s | 4 bullets, 5 damage each, slow for 80 ticks. |
| 5 | Mirage | 30s | 3 illusion dragons rush in, 10 damage. Each target is hit once per cast no matter how many ghosts touch it. |

Cooldowns live under `theend:` in `cooldowns.yml`, and balance numbers under `theend:` in `config.yml`. Balance rule: longer cooldown means bigger radius and damage.

---

## 5. Power Books and Magic Inventory (`magicinv/` package)

### Power Book
- Hold the book and **right-click to learn the power**.
- The current power is replaced and stored as a book in the Magic Inventory, or in your inventory if the vault is full. If both are full, nothing changes.

### Magic Inventory
- A 54-slot double chest stored **persistently** in `magicinventory.db` by UUID, and it **never drops on death**.
- Command: `/magicabilities inventory`
  Aliases: `magicablities`, `mabilities`, `mainv`
- Admin command: `/magicabilities givebook <player> <power>`

New files: `MagicInventoryManager`, `MagicInventoryStorage`, `PowerBook`, `MagicAbilitiesCommand`.

---

## 6. Cooldown HUD (`misc/CooldownHud`, `MagicHudConfig`)

- Every ability cast with a left-click shows a line with its name and the seconds left, counting down to 0.
- At 0 the line disappears and the lines below move up.
- **Default style `SCREEN`:** one `TextDisplay` per line, visible only to the owner and re-positioned every tick in front of the player's eyes so it sits at the top-left of the screen. No resource pack is needed. It trails about 1 tick when turning fast.
- **Style `BOSSBAR`:** the vanilla boss-bar version at the top centre.
- Works for all powers. The name comes from `getAbilityName(slot)`; `ExecutionEvents` wraps the click and `PowerUtils.addCd*` reports the cooldown.
- Config `cooldown-hud.*`: `enabled`, `style`, `min-seconds` (1.5), `max-bars` (6), and the `screen.*` group for position, text size, FOV and background.
- **Limitation:** cooldowns added after the click itself (for example after a charge-up) are not shown.

---

## 7. Language

- **English by default.**
- On first join, new players see a clickable chat line **`[EN] [VN] [CN] [RU]`** (hover shows the language name, click runs `/setpower language <code>`). Ignoring it keeps English.
- Shown **once** (PDC flag `language_prompted`) and only to players who have never played on the server. `/setpower language` with no argument shows it again.
- `EN` is accepted as an alias of `US`. Toggle with `language-prompt.enabled`.
- About 30 new lang keys (`powerbook`, `magicinv`, `theend`, `enderdragon.reward`) plus 25 `enderdragon` keys, in all four languages (US, VN, CN, RU).
- `LanguageManager` falls back to the bundled lang file for keys missing from an older on-disk lang file.

New file: `LanguagePrompt`.

---

## 8. Config Changes and Upgrading

| File | Version | Added |
|---|---|---|
| `config.yml` | `config-version: 6` | `enderdragon:`, `theend:`, `cooldown-hud:`, `language-prompt:` |
| `cooldowns.yml` | `config-version: 2` | `theend.*` (rain, well, sweep, dive, shulker, mirage) |

`ConfigMigrator` adds the new keys to older config files automatically, so there is no need to delete your config when upgrading.

---

## 9. Things to Check When Testing (per CHANGELOG)

1. `ItemDisplay#setTeleportDuration` (HUD and Mirage illusions).
2. Dragon facing while it lunges: tune `enderdragon.yaw-offset`.
3. Orientation and look of the ghost dragon heads in Mirage.
4. Shulker bullets not being eaten by a cancelled `ProjectileHitEvent`.
5. Damage on dragon parts being counted only once.
6. Reward scores being reset if the server restarts mid-fight.

---

## 10. Background: Earlier Updates (not part of The End update)

- **Old Boss system removed:** the `Boss/` package, `/powerboss`, the fortress spawner, `Comictest.java`, and two unused dependencies (`commons-io`, `skullcreator`). Intrinsic Books no longer drop from bosses; they now come from `/intrinsic give` or the 3-of-a-kind upgrade recipe.
- **Optimizations:** `CooldownApi` rewritten (stores an absolute expiry, fixing long cooldowns being evicted early), `getPlayerTeam()` cached in `DbManager`, `debug` defaults to `false`, `pom.xml` fixed (`<release>21</release>`, correct shade relocation package).
- **Still pending:** some powers start tasks but are not `Removeable` (Alcoholizm, Eternity, Ice, Potato, Shogun, TwilightMirage, Unstable, Warp). Eight powers run idle/HUD tasks every tick. The Intrinsic upgrade recipe uses `ExactChoice` with US-localized lore, so books created in another language will not match.
