# ✨ MagicAbilities - Minecraft Plugin

> **Transform your Minecraft server with 50+ spectacular superpowers!**

This Spigot plugin adds a variety of amazing superpowers through the Spigot API, allowing players to harness elemental forces, mystical abilities, and gravity-defying powers.

---

## 📋 Table of Contents
- [Combo Skills](./combo.md)
- [Team](./team.md)
- [The end update](./UPDATE_07-12-2026_EN.md)
---

# Handbook of Strength

A player guide to MagicAbilities: the basics and 35 powers in alphabetical order. Numbers come from source **v38** (with the latest fixes) and default settings.

## Getting started

### Getting a power
- A new player with no power gets a **random** one on joining.
- **Power books:** hold one and right-click to learn it. Your old power is stored as a book.
- `/magicabilities inventory`: storage for power books, not dropped on death.
- Admin: `/setpower <player|@a> <power|random>` or `/magicabilities givebook <player> <power>`.

### Controls
The **Activation** column in each table uses the default binds. "Slot 3 + Left-click" means select the 3rd hotbar slot, then left-click.

- **Left-click:** click the air or a block. Punching a mob or player directly does not cast.
- **Right-click:** aim at a block, or hold an item. An empty-handed click on air does not cast.
- **Sneak:** the skill fires the moment you start sneaking.
- **Shift + F:** turn your power on or off.

### Commands
| Command | What it does |
|---|---|
| `/binds` | Show which slot holds which skill |
| `/binds change <slot 0–8> <skill 0–8>` | Bind a skill to a slot (counting from 0) |
| `/binds reset` | Restore defaults |
| `/combos [power]` | Suggested combos |
| `/powerset [on\|off]` | Turn your power on or off |
| `/powersetaura [on\|off]` | Turn the back effect on or off |
| `/setpower language <US\|CN\|VN\|RU>` | Change language |
| `/powerteam` | Make a team; by default skills do not hurt teammates |

### Tier II
| Item | Source | Used for |
|---|---|---|
| Resonant Core | Warden (50%) | Sound, Shockwave |
| Heart of Flame | Flame Specter boss in Nether Fortresses | Demon, Fire, Meteor Lord (Phoenix and Demon Lord also use it but are not in this handbook yet) |

The top damage dealer gets the item. Hold it and right-click while using the matching power. The tier is saved even if you switch powers and come back, and adds 2 hearts.

### Reading the numbers
- **Damage:** 2 damage = 1 heart, before armor. "0" means no direct damage. "9–15" means more near the center.
- **PvP:** one skill hit on a player takes at most 70% of max health (after armor), except Gambler.

## Overview

| Power | Skills | Tier II |
|---|---|---|
| [Air](#1-air) | 8 | No |
| [Assassin](#2-assassin) | 7 | No |
| [Blood](#3-blood) | 5 | No |
| [Cosmic](#4-cosmic) | 6 | No |
| [Crystal](#5-crystal) | 5 | No |
| [Cultivator](#6-cultivator) | 6 | 6 realms (XP) |
| [Curseweaver](#7-curseweaver) | 4 | No |
| [Death](#8-death) | 6 | No |
| [Demon](#9-demon) | 6 | **Yes** (Heart of Flame) |
| [Earth](#10-earth) | 5 | No |
| [Fire](#11-fire) | 7 | **Yes** (Heart of Flame) |
| [Gambler](#12-gambler) | 6 | No |
| [Gravity](#13-gravity) | 6 | No |
| [HuaShan](#14-huashan) | 11 | Skills unlock by XP |
| [Ice](#15-ice) | 7 | No |
| [Ice Dragon](#16-ice-dragon) | 6 | No |
| [Lightning](#17-lightning) | 6 | No |
| [Magnetic](#18-magnetic) | 6 | No |
| [Meteor Lord](#19-meteor-lord) | 6 | **Yes** (Heart of Flame) |
| [Nature](#20-nature) | 5 | No |
| [Poison](#21-poison) | 8 | No |
| [Puppeteer](#22-puppeteer) | 8 | No |
| [Shockwave](#23-shockwave) | 7 | **Yes** (Resonant Core) |
| [Shogun](#24-shogun) | 3 | No |
| [Snowparting Blade](#25-snowparting-blade) | 4 | No |
| [Sound](#26-sound) | 6 | **Yes** (Resonant Core) |
| [Spike](#27-spike) | 5 | No |
| [The End](#28-the-end) | 6 | No |
| [Thunder God](#29-thunder-god) | 5 | No |
| [Twilight Mirage](#30-twilight-mirage) | 5 | No |
| [Vampire](#31-vampire) | 8 | No |
| [Water](#32-water) | 7 | No |
| [Wind](#33-wind) | 6 | No |
| [Wither](#34-wither) | 6 | No |
| [Wood Dragon](#35-wood-dragon) | 6 | No |

---

## 1. Air

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Pressure Shot | Compressed air shot, radius-3 burst, light launch | 11 direct / 7 when it hits a block | 2.5s |
| Slot 2 + Left-click | Air Slash Chain | 3 air slashes in a row, each knocks back harder | 7 / 10 / 13 (about 23 on one target) | 9s |
| Slot 3 + Left-click | Vacuum Sphere | Vacuum orb 5 blocks ahead, pulls 2s then bursts | Pull 1.5 per tick; burst 8.5–22 | 16s |
| Slot 4 + Left-click | Jet Stream | Launch yourself where you look, ram enemies, Slowness III | 12 | 10s |
| Slot 5 + Left-click | Air Barrage | 5 air shots in a fan | 7 each (usually about 7 on one target) | 12s |
| Slot 6 + **Right-click** | Compression Field | 4s: Resistance II, keeps pushing enemies within 2 blocks | 3 per tick | 20s |
| Slot 7 + **Sneak** | Supersonic Step | 3 blinks in a row, 5 blocks each | 5 per blink, within 2 blocks | 8s |
| Slot 8 + Left-click | ATMOSPHERIC COLLAPSE (ultimate, costs 22 XP points) | Pulls enemies within 12 blocks for 2.5s then explodes: launch, blindness, slow | Pull 1.5 per tick; blast 10–35 | 120s |

- **Passive:** Speed II; no fall damage; 2 extra mid-air jumps (press jump while airborne; needs a 1.21.2+ client); 30% chance when hit to blow the attacker away (3s cooldown).
- **Special form:** Compression Field.
- **Level up:** none.

## 2. Assassin

Built around **death marks**: up to 3 on a target, each lasting 8s.

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Shadow Dash | Dash 7 blocks, cutting and marking enemies on the way | 6 | 6s |
| Slot 2 + Left-click | Shadow Hook | Aim at an enemy (16 blocks): appear behind it and mark it. Aim at a block: pull yourself there | 5 | 8s |
| Slot 3 + Left-click | Smoke Bomb | Radius-4 smoke: enemies blinded and slowed 3s; you turn invisible for 4s with Speed II | 0 | 16s |
| Slot 4 + Left-click | Death Mark | Puts all 3 marks on a target (20 blocks) and makes it glow | 0 | 14s |
| Slot 5 + Left-click | Execute | Finisher within 4.5 blocks that spends the marks; a kill resets Dash and Hook | 8 + 3 per mark, +6 if the target is at ≤30% HP (max 23) | 9s |
| Slot 6 + Left-click | Shadow Counter | 2s stance: the next hit is cancelled and you appear behind the attacker | 8 | 18s |
| **Sneak** (any slot) | Nightfall (ultimate, costs 30 XP points) | Marks every enemy within 10 blocks, you vanish, 1s later all are cut | 10 + 3 per mark (13–19) | 70s |

- **Passive:** normal hits add 1 mark; ×1.25 from behind, ×1.75 from stealth; no fall damage.
- **Special form:** stealth.
- **Level up:** none.

## 3. Blood

| Activation | Skill | Description | HP cost | Damage | Cooldown |
|---|---|---|---|---|---|
| Slot 1 + Left-click | Bleeding Scythe | 5 blood blades in a fan, range about 28 blocks | 2 | 5 per blade (simultaneous hits count once) | 3s |
| Slot 2 + Left-click | Blood Puppet | Lifts a target (12 blocks) and throws it, preferably into another nearby target | 3 | 7, +5 to the target hit by it | 10s |
| Slot 3 + Left-click | Sanguine Burst | Detonates the blood of the target you look at (14 blocks), splashes 4 blocks | 5 | 10, splash 5 | 12s |
| Slot 4 + Left-click | Crimson Veil | Blood rain 5 blocks around you for 5s, blinds 2s | 4 | 2 per second (10 total) | 20s |
| Slot 5 + Left-click | Blood Sacrifice | Hits every target within 20 blocks. Needs more than 3 HP | 50% of current HP (max 10) | HP paid × 4.5, min 7, max 45 | 16s |

- **Passive:** lifesteal of 6% of damage dealt. Every 3 HP lost adds +1 damage; resets after 5s without losing more HP.
- **Special form:** the more HP you lose, the harder you hit.
- **Level up:** none.

## 4. Cosmic

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Comet Strike | Lightly homing comet, flies 28 blocks, explodes (radius 2.6), knocks back and makes glow | 12 | 10s |
| Slot 2 + **Sneak** | Starfall Step | Teleport up to 8 blocks where you look, Speed II 2s | 0 | 9s |
| Slot 3 + Left-click | Nebula Veil | Nebula at aim point (up to 12 blocks), radius 4, 4.5s: blindness + Slowness II | 0 | 15s |
| Slot 4 + Left-click | Pulsar Beam | 22-block beam for 1.6s, pierces, slows | 2.5 per tick (about 7.5 real, see notes) | 12s |
| Slot 5 + Left-click | Constellation Guard | Absorption II + Resistance I for 10s | 0 | 24s |
| Slot 6 + Left-click | Supernova | Stand still and charge 3s, explode (radius 11), launches. Nearby players are warned | About 8–29.5 (more near the center) | 80s |

- **Passive:** none.
- **Special form / level up:** none.

## 5. Crystal

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Crystal Shell | No damage for 4s, then bursts back 80% of what it absorbed within 5 blocks | 80% of absorbed damage | 22s |
| Slot 2 + Left-click | Amethyst Spire | Spire rises under a target (16 blocks), launches, slows | 9 | 8s |
| Slot 3 + Left-click | Fracture Field | Radius-6 shard field for 5s, Slowness III | 2 per second (10 total) | 18s |
| Slot 4 + Left-click | Crystal Prison | Cages a target for 3s, then shatters | 8, splash 4 | 14s |
| Slot 5 + Left-click | Resonance Shatter | 1.5s charge, piercing crystal wave | 12 + 3 per active shard (max 27) | 10s |

- **Passive:** permanent Resistance I; 30% chance to reflect 15% of a hit.
- **Special form:** "shards": Shell, Spire and Prison give 1, Field gives 2, each making Resonance Shatter stronger.
- **Level up:** none.

## 6. Cultivator

Your realm rises with your total XP. Each new realm unlocks a skill, adds 2 max HP and strengthens Sword Qi.

| Activation | Skill | Description | Realm (XP) | XP cost | Damage | Cooldown |
|---|---|---|---|---|---|---|
| Slot 1 + Left-click | Sword Qi | 3 sword waves (hold **Sneak**: 5) | Floor 1 (0 XP) | 3 (Sneak: 6) | 8–18 each, by realm | 2.5s |
| Slot 2 + Left-click | Seal Technique | Seals the nearest target within 6 blocks for 3s: Slowness IV, fatigue, glowing | Floor 2 (10) | 5 | 10 | 10s |
| Slot 3 + Left-click | Spirit Pressure | Radius 4–6 pressure wave: knockback, blindness | Floor 3 (20) | 6 | 7–18 | 9s |
| Slot 4 + Left-click | Breath Recovery | Stand still 3s: heal 6 HP, Absorption II, +10 XP. Moving or being hit interrupts | Floor 4 (30) | 0 | 0 | 22s (interrupted: 11s) |
| Slot 5 + Left-click | Thunder Sword Formation | 5 flying swords for 5s, strike enemies within 7 blocks | Floor 5 (40) | 8 | 14 per strike | 20s |
| Slot 6 + Left-click | 天道裁決 (Heavenly Judgment) | 2.5s charge (invulnerable), fires a verdict at a target (35 blocks), Wither III | Floor 6 (50) | 15 | 45% of current HP (mobs max 30) | 75s |

- **Hold Sneak and stay still for 10s:** meditate and gain 2 XP.
- **Passive:** poison immunity.
- **Special form:** sealed targets take 20% more from Sword Qi, flying swords and the verdict.
- **Level up:** 6 realms, reached by collecting XP (10 / 20 / 30 / 40 / 50). Up to +10 HP.

## 7. Curseweaver

| Activation | Skill | Description | Damage | Cooldown | Inside Domain |
|---|---|---|---|---|---|
| Slot 1 + Left-click | Cleave | Two red slashes in a row, about 50 blocks, burns 3s | 11 × 2 = 22 | 5s | 1s |
| Slot 2 + Left-click | Black Flash | Bursts 40 black lightning arcs in random directions around you, burns 1s | 18 per tick (usually 1–2 hit) | 8s | 2s |
| Slot 3 + Left-click | Domain Expansion: Cursed Petals | Opens after 3s, lasts 20s, radius 50. You: Strength III, Resistance II, Speed I. Enemies: Glowing, Weakness II, Slowness II. Normal mobs freeze | 0 | 720s | — |
| Slot 4 + Left-click | Crimson Dawn | Pulls enemies within about 10 blocks to you, heals 2 HP per target | 2 | 10s | 5s |

- **Passive:** none.
- **Special form:** while the Domain is open the other three skills recharge much faster (last column).
- **Level up:** none.

## 8. Death

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Soul Rend | Tears the soul of the nearest target within 8 blocks, Wither II 3s | 22 | 8s |
| Slot 2 + Left-click | Death Scythe | Throws a scythe about 50 blocks, pierces, slows | 28 | 12s |
| Slot 3 + Left-click | Void Step | Instant 8-block horizontal dash | 0 | 6s |
| Slot 4 + Left-click | Necrotic Grasp | Hits everything within 10 blocks and slows; heals 3 HP per target (max 35% HP) | 10 | 18s |
| Slot 5 + Left-click | Dark Shroud | 8-block wave of darkness, blindness and slowness | 20 | 14s |
| Slot 6 + Left-click | Domain Expansion: Realm of Death | Opens after 3s, lasts 20s, radius 30. You: Resistance II, Strength II, Speed I. Enemies: Wither, Glowing; players also get Hunger V and Mining Fatigue II | Wither only | 600s |

- **Passive:** none.
- **Special form / level up:** none.

## 9. Demon

### Tier I

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Soul Bolt | Soul projectile, about 32 blocks, Wither 2s | 12 | 4s |
| Slot 2 + Left-click | Hellfire Rain | 5 fire pillars around the aim point (up to 28 blocks), burns 3s, blinds 1s | 14 per pillar | 22s |
| Slot 3 + Left-click | Shadow Cleave | 3.5-block slash around you, knockback, blindness 1s | 6–14 (more up close) | 8s |
| Slot 4 + Left-click | Soul Drain | Drains for 2.5s within 3.5 blocks, heals 1.5 HP per target per tick. Interrupted if you are hit | 3 per tick (about 15 real) | 18s (interrupted: 9s) |
| Slot 5 + Left-click | Demon Charge | Dash, ramming on the way, then explode (radius 3) | Ram 8, blast 6–14 (if both hit, the larger counts) | 12s |
| Slot 6 + Left-click | Void Grasp | Pulls the nearest target within 7 blocks in front of you, Slowness III | 12 | 14s |

**Passive**
- Immune to fire and lava damage.
- **Shadow Counter:** when hit, deals 5 damage within 2.5 blocks and briefly blinds (6s cooldown).

### Tier II (Demon II)

**How to level up:** kill the **Flame Specter** boss (each Nether Fortress has a 40% chance of being guarded by one). The top damage dealer gets the **Heart of Flame**; hold it and **right-click** while using Demon.

| Skill | Activation | What changes | Damage | Cooldown |
|---|---|---|---|---|
| Soul Bolt II | Slot 1 + Left-click | 5 homing comets that explode | About 10.4 each (often hit together, so they rarely stack fully) | 3.2s |
| Hellfire Rain II | Slot 2 + Left-click | 14 pillars over a wide area, range 30 | About 14.3 per pillar | 17.6s |
| Shadow Cleave II | Slot 3 + Left-click | More damage | About 7.8–18.2 | 6.4s |
| Soul Drain II | Slot 4 + Left-click | More damage | 3.9 per tick | 14.4s |
| Demon Charge II | Slot 5 + Left-click | More damage | Ram 10.4, blast 7.8–18.2 | 9.6s |
| Void Grasp II | Slot 6 + Left-click | A 12-block gravity well for 2.25s, then explodes (radius 6.5) | Blast about 17–26 | 11.2s |

- Shadow Counter II: 6.5 damage, 4.8s cooldown.
- Max health +4 (2 hearts).
- The fire of Soul Hunt, Hellfire and the well burns through Fire Resistance.

**Note:** **Demon Lord** users are completely unaffected by Demon skills.

## 10. Earth

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Earth Impact | 7-block shock, knockback | 7 | 6s |
| Slot 2 + Left-click | Stone Fortress | 6s stone armor: Resistance II, Absorption III, extra 20% damage reduction | 0 | 20s |
| Slot 3 + Left-click | Boulder Throw | Throws a boulder about 48 blocks, hits 1 target | 11 | 8s |
| Slot 4 + Left-click | Earth Surge | Ride a wave of earth, tossing enemies on the way | 10 | 10s |
| Slot 5 + **Sneak** | Tectonic Slam | Leap high and slam down, radius 6 | 8 + 1.5 × (height difference + 2); 11 on flat ground, max 28 | 18s |

- **Passive:** permanent Strength I and Slowness I; 25% chance to reflect 3 damage when hit.
- **Special form:** Stone Fortress.
- **Level up:** none.

## 11. Fire

### Tier I

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Fire Blast | Fireball, radius-2.5 burst, burns 5s | 10 (hitting a block: 8) | 2s |
| Slot 2 + Left-click | Inferno Barrage | 7 fireballs in a fan | 6.5 each (hitting a block: 5.2) | 6s |
| Slot 3 + Left-click | Flame Surge | Charge forward, leave a fire trail, burst at the end | Trail 4, burst 7 | 8s |
| Slot 4 + Left-click | Divine Flame | 3.5s charge, then a large fire orb, burns 8s | 14.5–32 | 50s |
| Slot 5 + Left-click | Meteor Strike | 5 meteors around the aim point (30 blocks) | 12 each | 40s |
| Slot 6 + **Right-click** | Ember Shield | 4s fire ring around you, radius 2 | 2 per 0.25s (about half lands) | 22s |
| Slot 7 + **Sneak** | Combustion Dash | Launch forward, ram and burn enemies | 7 | 10s |

**Passive:** fire immunity; when hit, burns the attacker for 3 damage and raises a short 1.5s fire shield (4s cooldown).

### Tier II (Fire II)

**How to level up:** kill the **Flame Specter** boss, get the **Heart of Flame**, and **right-click** it while using Fire.

| Skill | Activation | Change | Damage | Cooldown |
|---|---|---|---|---|
| Fire Blast II | Slot 1 + Left-click | 0.5s charge, a 34-block piercing sun beam that ends in a blast | Beam 19.6, blast about 10–16 | 1.6s |
| Inferno Barrage II | Slot 2 + Left-click | 9 homing fire comets | About 10 each | 4.8s |
| Flame Surge II | Slot 3 + Left-click | 10 fire pillars erupting in a line ahead | About 12.6 per pillar | 6.4s |
| Divine Flame II | Slot 4 + Left-click | A small sun drags enemies in for 2.5s then collapses | Blast about 20–31, ring 7.7 | 40s |
| Meteor Strike II | Slot 5 + Left-click | 1 giant meteor and 11 small ones | Giant about 22–34; small about 8–13 | 32s |
| Ember Shield II | Slot 6 + **Right-click** | 6s shield plus 3 suns that shoot for 8s then burst | Shield 2.8; 7 per shot; burst about 18–28 | 17.6s |
| Combustion Dash II | Slot 7 + **Sneak** | Adds a burning trail along the dash | 9.8; trail 5.6 per 0.5s | 8s |

- The passive counter rises to 6; +4 max HP (2 hearts).
- Tier II flames get through Fire Resistance (2 damage per second).

## 12. Gambler

Right-clicking chests, doors and the like still opens them unless you are sneaking.

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + **Right-click** (empty hand: left-click) | Death Card | Throws a card about 32 blocks; effect depends on suit (below) | 11 | 1.5s |
| Slot 2 + **Right-click** (empty hand: left-click) | Dice of Fate | Throws a die that explodes (radius 4). Rolling 1 costs 3 HP and does not explode | 4 + 4 × roll = 12–28 | 7s |
| Slot 3 + **Right-click** (empty hand: left-click) | Triple Draw | Draw 3 cards (below) | Triple: 34, radius 6 | 12s |
| Slot 4 + **Right-click** (empty hand: left-click) | Roulette | Locks the target you look at (30 blocks), spins 2s | 18–36 | 14s |
| Slot 5 + **Right-click** (empty hand: left-click) | All In | Pay 6 HP; your next damaging hit is ×2.5 (within 15s) | 0 | 18s |
| Slot 6 + **Right-click** (empty hand: left-click) | Jackpot 777 | 65% hits 777 (radius 10), 35% small prize (radius 6) | 60 / 25 | 60s |

**Death Card suits**

| Suit | Effect |
|---|---|
| ♠ Spades | Extra bleed, 2 × 3 ticks |
| ♥ Hearts | Heals you 4 HP |
| ♦ Diamonds | Stun (Slowness VI + Weakness II) 1.5s |
| ♣ Clubs | Poison II 4s |

**Triple Draw results**

| Result | Chance | Reward |
|---|---|---|
| Three of a kind | 10% | 34-damage explosion |
| Straight | 15% | +50% damage and Speed II for 8s |
| Pair | 35% | +30% damage for 8s |
| Nothing | 40% | None |

**Roulette results** (20% each): Push 18 (knockback), Burn 22 (fire), Freeze 22 (freeze, slow), Launch 26 (throws up), Big Hit 36.

- **Special form:** after 3 unlucky results in a row, the next one is guaranteed good (die 6, triple, Big Hit or 777). All In stacks with the Triple Draw bonus, up to ×3.75.
- **Passive:** none. Buffs are lost on death.
- **Level up:** none.

## 13. Gravity

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Gravitational Force | Pulls everything within 8 blocks to you | 7 | 8s |
| Slot 2 + Left-click | Repulsive Force | Blasts away everything within 6 blocks | 9 | 6s |
| Slot 3 + Left-click | Crushing | Slams targets within 5 blocks into the ground, Slowness IV + Mining Fatigue III 3s | 11 | 12s |
| Slot 4 + Left-click | Gravitational Region | Radius-5 gravity zone for 4s, pins and slows | 4 per 0.5s (up to about 32) | 30s |
| Slot 5 + Left-click | Reverse Gravity | Fly 5s, Speed II, Jump IV. Lost if you are hit | 0 | 22s |
| Slot 6 + Left-click | Space Collapse | Pulls for 1.5s within 12 blocks then explodes, blinds and slows | (15 + 20% of target's current HP) × distance factor + 1 | 70s |

Space Collapse at the center: a 20 HP target takes about 20; a 500 HP target about 116.

- **Passive:** no fall damage; knocks back whoever hits you.
- **Special form:** reversed gravity (Reverse Gravity).
- **Level up:** none.

## 14. HuaShan

Each hotbar slot has 2 skills: a normal left-click and **Sneak + left-click**. New slots unlock at a total XP amount (XP is not spent).

| Activation | Skill | Description | Unlock (XP) | Damage | Cooldown |
|---|---|---|---|---|---|
| Slot 1 + Left-click | Tam Tai Sword | 3 sword rays, 6 blocks | 0 | 7 | 4s |
| Slot 1 + **Sneak** + left-click | Six Harmonies Sword | 4s of 35% damage reduction, Haste II | 0 | 0 | 14s |
| Slot 2 + Left-click | 24 Plum Blossom | Dash forward with 5 cuts | 30 | 6 per cut (max 30) | 11s |
| Slot 2 + **Sneak** + left-click | Plum Blossom Step | Quick dash | 30 | 0 | 7s |
| Slot 3 + Left-click | Heaven-Shaking Sword | Cuts a target within 5 blocks, 1.2s stun | 50 | 11 | 13s |
| Slot 3 + **Sneak** + left-click | Falling Blossom Sword | Enemies within 4 blocks deal 40% less to you for 5s | 50 | 0 | 16s |
| Slot 4 + Left-click | Plum Blossom Seal | A seal flies 22 blocks, pierces | 70 | 16 (players: 24) | 18s |
| Slot 4 + **Sneak** + left-click | Vo Hang Sword | Appear behind the nearest target (7 blocks) and stab | 70 | 22 | 20s |
| Slot 5 + Left-click | 72 Plum Blossom | 9 random blossom bursts around you | 90 | 7 per burst | 28s |
| Slot 5 + **Sneak** + left-click | Hundred Flowers Sword | 7 strikes split randomly among enemies within 6 blocks | 90 | 6.5 per strike (one target: 45.5) | 26s |
| Slot 6 + Left-click | Sword Intent | 1.8s charge, enemies within 6 blocks are blinded, slowed and nauseated for 4s | 100 | 5 per second (20 total) | 65s |

- **Passive:** +2 max HP; out of combat, regain 1 HP every 3s.
- **Special form:** holding Sneak gives the second skill.
- **Level up:** unlocks by XP (30 / 50 / 70 / 90 / 100), titles from Outer Disciple to Perfect Sword Intent.

## 15. Ice

| Activation | Skill | Description | Damage (normal / frozen target) | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Ice Bolt | One ice shot, about 40 blocks | 13 / 9 | 1.2s |
| Slot 2 + Left-click | Ice Machine Gun | 6 shots, 0.5s apart | 7.8 / 5.4 each | 8s |
| Slot 3 + Left-click | Ice Spikes | Spikes rise about 10 blocks away | 14.3 / 9.9 | 2.5s |
| Slot 4 + Left-click | Ice Star | 5-block ice burst around you | 18.2 / 12.6 | 14s |
| Slot 5 + Left-click | Multi Ice Bolt | 5 shots in a fan | 10.4 / 7.2 each | 5s |
| Slot 6 + Left-click | Ice Slashes | A series of ice slashes ahead, about 10 blocks | 20.8 / 14.4 | 16s |
| Slot 9 + Left-click (hold **Sneak** + left-click to melt) | Phase Change | Freezes water and lava; hold Sneak to melt | 0 | 7s |

- **Passive:** attackers get frozen (5s cooldown); walk on water and lava; cannot be frozen; fire goes out quickly; no fall damage on ice or snow.
- **Biome forms:** cold biomes ×1.8 damage, hot biomes ×0.3. **The power does not work in the Nether.**
- **Level up:** none.

## 16. Ice Dragon

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | 龍吼 Dragon Roar | 7-block roar ahead, knockback, stun | 4–10 | 15s |
| Slot 2 + Left-click | 冰斬 Ice Slash | Long-range ice blade, roots 2s | 14 | 5s |
| Slot 3 + Left-click | 寒甲 Frost Armor | 8s: Resistance I, Absorption II, counters melee; shatters at the end | Counter 3, shatter 6 | 20s |
| Slot 4 + Left-click | 氷河衝 Glacier Rush | Charge, ends with a radius-3.5 ice burst | Ram 12, burst 6–16 | 12s |
| Slot 5 + Left-click | 雪雨 Snow Rain | 5s blizzard at the aim point (20 blocks), blinds, slows | 3 per second (15 total) | 20s |
| Slot 6 + Left-click | 天寒 Heaven's Cold | 5s charge, giant ice pillar at the aim point (30 blocks), radius 8 | 12–45 | 55s |

- **Passive:** +4 armor points, freeze immunity; **Dragon Might** as on Wood Dragon (enemies within 6 blocks get Slowness I, lose 10% max HP and take 11% more; not on the two dragon powers).
- **Special form:** Frost Armor.
- **Level up:** none.

## 17. Lightning

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + melee hit on a target | Thunder Strike | A bolt hits the target (radius 3), then chains to up to 2 more | Bolt 6.5; each chain 9.5 | 8s |
| Slot 2 + Left-click | Lightning Shot | Zigzag bolt, about 10 blocks | 11.5 | 12.5s |
| Slot 2 + **Sneak** + left-click | Lightning Shot (long) | Same, about 21 blocks | 11.5 | 5s |
| Slot 3 + Left-click | Plasma Field | 4s electric field of radius 3 around you, grants Speed | 3.5 per 0.5s, random arcs 6.5 | 22s |
| Slot 4 + Left-click | Volt Dash | Teleport up to 40 blocks where you look | 0 | 14s |
| Slot 5 + Left-click | Thunderclap | Knockback and heavy slow within 4 blocks, 6 bolts around you | 6.5 per bolt | 18s |
| Slot 6 + Left-click | Ball Lightning | Slow orb for 4s, zaps enemies within 4 blocks, then explodes | Zap 5.5; explosion 6.5 per bolt | 28s |

- **Passive:** immune to lightning and fire; enemies next to you are sometimes zapped for 3.5; when hit, that damage is cut by 25% and 9.5 is returned (8s cooldown).
- **Countered by:** **Thunder God** users take no damage from Lightning skills.
- **Special form:** hold Sneak for Lightning Shot.
- **Level up:** none.

## 18. Magnetic

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Magnetic Pull | Pulls all targets within 10 blocks | 0 | 8s |
| Slot 2 + Left-click | Repulsion Wave | 8-block push wave | 6 | 10s |
| Slot 3 + Left-click | Iron Grip | Drags the target you look at (16 blocks) close and holds it 2s | 4 | 7s |
| Slot 4 + Left-click (click again to turn off) | Polarity Swap | 1st use: 8-block pull field. 2nd use: turn off with a knockback blast | On 0, off 5 | 2s |
| Slot 5 + Left-click | Scrap Storm | Shoots up to 3 targets within 8 blocks; strips 1 player's held item for 3s | 8 | 12s |
| Slot 6 + Left-click | Magnetic Cage | Traps 1 target orbiting you for 5s, then throws it | About 18 total | 20s |

- **Passive:** Speed I; 20% chance when hit to pull the attacker in and briefly slow.
- **Special form:** Polarity Swap has on/off states.
- **Level up:** none.

## 19. Meteor Lord

### Tier I

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Meteor Shot | Straight meteor, explodes (radius 2.5), burns 2s | 16 center / 8 edge (explodes at max range: 8 / 4) | 3s |
| Slot 2 + Left-click | Meteor Rain | 5 meteors in a 9×9 area at the aim point (30 blocks) | 18 / 9 each | 20s |
| Slot 3 + Left-click | Impact Slam | Leap, then strike the aim point (12 blocks), radius 3.5 | 28 / 16 | 9s |
| Slot 4 + Left-click | Gravity Pull | Pulls enemies within 6 blocks to you, Slowness II 2s | 10 | 14s |
| Slot 5 + Left-click | Meteor Armor | 6s meteor armor: Resistance I, burns and damages enemies within 1.8 blocks | 6 per 0.5s (up to about 72) | 25s |
| Slot 6 + Left-click | Extinction Event | 5s charge, then 12 big meteors over a 22×22 area (35 blocks), burns 5s | 22 / 11 each | 60s |

**Passive**
- Immune to fire and lava.
- Falls do no damage and cause a shockwave instead: 1.5 × fall damage (max 18), radius up to 3.
- Enemies right next to you (1.5 blocks) burn and take 1 damage every 6s.

### Tier II (Meteor Lord II)

**How to level up:** kill the **Flame Specter** boss (each Nether Fortress has a 40% chance of being guarded by one). The top damage dealer gets the **Heart of Flame**; hold it and **right-click** while using Meteor Lord.

| Skill | Activation | What changes | Damage | Cooldown |
|---|---|---|---|---|
| Meteor Shot II | Slot 1 + Left-click | 2 homing comets | About 14–21 each | 2.4s |
| Meteor Rain II | Slot 2 + Left-click | 18 meteors within radius 11, each with a shock ring | About 10.5–16.2, ring 4.9 | 16s |
| Impact Slam II | Slot 3 + Left-click | Stronger and wider (radius 4.4) | 37.8 / 21.6 | 7.2s |
| Gravity Pull II | Slot 4 + Left-click | Black hole at the aim point (20 blocks): pulls in a 16-block radius for 3s, then explodes | Blast about 23–35, ring 8.8 | 11.2s |
| Meteor Armor II | Slot 5 + Left-click | Adds 4 orbiting fireballs for 8s that shoot enemies within 14 blocks, then a radius-7 nova | Armor 8.1; orb 8.1 per shot; nova about 21–32 | 20s |
| Extinction Event II | Slot 6 + Left-click | 18 meteors, plus one giant meteor and a 6s field of fire | 29.7 / 14.9 each; giant about 39–61; field 6.75 per 0.5s | 48s |

- Passive damage is also ×1.35.
- Tier II flames burn through Fire Resistance (2 damage per second).
- Max health +4 (2 hearts).

## 20. Nature

| Activation | Skill | Description | Damage (normal / nature biome) | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Thorn Volley | 5 thorns in a fan, Poison II 4s, Wither 2s | 7 / 10 per thorn | 4s |
| Slot 1 + **Sneak** | Grow tree | Grows a random tree right in front of you | 0 | 15s |
| Slot 2 + Left-click | Entangle | Roots every enemy within 5 blocks for 3.5s, poisons | 3.5 × 6 ticks = 21 | 18s |
| Slot 3 + Left-click | Spore Burst | Spore that bursts (radius 5): poison, blindness, slow | 4–16 (more near the center) | 14s |
| Slot 4 + Left-click | Root Lance | Roots stab 16 blocks ahead, launch, Slowness IV, poison | 20 / 26 | 16s |
| Slot 5 + **Sneak** | Verdant Heal | Heals over 2s, then removes poison, wither and slowness. 12 HP, or 24 in a nature biome | 0 | 30s |

- **Passive:** attackers get Poison II, Slowness II and take 3 damage (5s cooldown). Walking on grass sometimes sprouts tall grass.
- **Biome form:** in forests, jungles, plains, taiga and savanna, Thorn Volley, Root Lance and Verdant Heal are stronger, and you get Strength I and regain 1 HP every 4s.
- **Level up:** none.

## 21. Poison

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Venom Bolt | Venom shot, Poison II 5s | 9 | 2.5s |
| Slot 2 + Left-click | Toxic Slash | Dash and slash, knockback, poison | 8 | 8s |
| Slot 3 + Left-click | Poison Cloud | Cloud in front of you, radius 2.6, 6s | 1.5 per tick (about 12 if the target stays inside) | 16s |
| Slot 4 + Left-click | Venom Strike | Straight strike, about 20 blocks: Poison IV, Slowness III, Weakness II, 2 venom stacks | 14 | 10s |
| Slot 5 + Left-click | Toxic Barrage | 5 venom shots in a fan | 4.95 each | 12s |
| Slot 6 + **Right-click** | Acid Armor | 4s: Resistance I, enemies within 1.8 blocks are corroded | 4 per 0.5s (about 32); 3 back when hit | 22s |
| Slot 7 + **Sneak** | Shadow Venom | Teleport behind a target (18 blocks): Poison V, weakness, slow, 3 stacks | 12 | 8s |
| Slot 8 + Left-click | TOXIC DELUGE (ultimate, costs 22 XP points) | About 6s of toxic rain, ends with a radius-20 blast | 4 per drop; finale 6–20 + Venom Burst 18 | 120s |

- **Passive, venom stacks:** skills and normal hits add stacks to the target; at 5 stacks a **Venom Burst** deals 18 damage and Poison V. Each stack fades after 8s.
- **Special form:** Acid Armor.
- **Level up:** none.

## 22. Puppeteer

Most skills need you to **attach a string** to a target first (max 3 strings; they break beyond 20 blocks).

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | String Shot | Strings the target you look at (18 blocks) | 1.5 | 3s |
| Slot 2 + Left-click | Yank | Yanks all puppets toward you | 2.5 | 8s |
| Slot 3 + Left-click | Marionette Swap | Swap places with the nearest puppet | 0 | 12s |
| Slot 4 + Left-click | Puppet March | Records your path for 3s, then makes puppets follow it and ram other enemies | 3.5 per ram | 18s |
| Slot 5 + Left-click | Cut String | Snaps the nearest puppet's string, knockback | 4 + 0.5 × distance yanked (max 18) | 6s |
| Slot 6 + **Right-click** | String Web | Radius-3 web for 10s that strings mobs walking in (not players) | 1.5 | 16s |
| Slot 7 + **Sneak** | Cut Loose | Releases all puppets: they are blinded and slowed; you get Speed II | 0 | 14s |
| Slot 8 + Left-click | DANSE MACABRE (ultimate, costs 30 XP points) | 5s: mob puppets fight each other, player puppets are slowed and nauseated, then all are pulled together | Players: 1 per 0.75s + 9 at the end | 110s |

- **Passive:** 25% less damage from a target you have strung.
- **Special form:** the strung state (your back effect changes).
- **Level up:** none.

## 23. Shockwave

### Tier I

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Shockwave Pulse | 7-block shock ring | 8 | 5s |
| Slot 2 + Left-click | Seismic Slam | Leap and dive, radius 5, Slowness IV | 10–20 | 14s |
| Slot 3 + Left-click | Concussion Blast | Exploding shot, radius 3.5, nausea, slow | 9–15 | 3s |
| Slot 4 + Left-click | Sonic Rift | Straight fissure about 24 blocks, Slowness III | 14 | 10s |
| Slot 5 + Left-click | Shockwave Barrage | 5 exploding shots in a fan | 5–7.8 each | 18s |
| Slot 6 + **Right-click** | Force Barrier | 4s shield, Resistance II, pushes enemies | 3 per tick (about 21 real) | 22s |
| Slot 7 + **Sneak** | Aftershock Dash | Fast dash, Slowness V, nausea | 9 | 9s |

- **Passive:** when hit, pushes enemies within 3.5 blocks and deals 2 damage (4s cooldown).

### Tier II (Shockwave II)

**How to level up:** same as Sound. Get a **Resonant Core** from the Warden (50% by default) and **right-click** it while using Shockwave.

| Skill | Activation | What changes | Damage | Cooldown |
|---|---|---|---|---|
| Shockwave Pulse II | Slot 1 + Left-click | Two wider rings in a row | 11.2 then 7.8 | 4s |
| Seismic Slam II | Slot 2 + Left-click | Radius 6.5, plus a seismic line forward | 10–28, line 12.6 | 11.2s |
| Concussion Blast II | Slot 3 + Left-click | Big blast with 3 small ones | Main 13–21, small up to about 12 | 2.4s |
| Sonic Rift II | Slot 4 + Left-click | Leaves a 4s pull zone at the end | 19.6 | 8s |
| Shockwave Barrage II | Slot 5 + Left-click | Adds a final shock ring | 5–11 each, ring 14 | 14.4s |
| Force Barrier II | Slot 6 + **Right-click** | Absorbs 45% damage and releases it at the end | 4.2 per tick; release ring 7–28 | 17.6s |
| Aftershock Dash II | Slot 7 + **Sneak** | About 0.4s invulnerability, leaves a wave | 12.6, wave 5.6 | 7.2s |

- **Resonance Charge:** each counter gives 1 charge (max 3), each adding +20% damage to your next attack skill.
- Counter: 2.8 damage, 3.2s cooldown. Max health +4 (2 hearts).

## 24. Shogun

2 of its 3 abilities need a **sword in hand**.

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + **Sneak** | Double Jump | Leap where you look | 0 | 3s |
| Hold a sword + **Right-click** (any slot) | Dash | Charge forward, cutting everything on the way | 20 | 10s |
| Automatic while holding a sword | Block | 50% to block a hit from an entity, small counter in front | 4 | none |

- **Passive:** Speed I, Jump Boost II, no fall damage.
- **Special form / level up:** none.

## 25. Snowparting Blade

Every skill costs **XP**; every hit you land gives 1 XP back. A sidebar shows cooldowns and XP.

| Activation | Skill | Description | XP | Damage | Cooldown |
|---|---|---|---|---|---|
| Slot 1 + Left-click | Frost Slash | 3 ice blades in a row, about 46 blocks | 3 | 8 / 10 / 13 (about 13 on one target) | 2s |
| Slot 2 + Left-click | Blizzard Step | Teleport 10 blocks, leaves 4 ice crystals for 3s | 6 | 3 per crystal, slows | 8s |
| Slot 3 + Left-click | Shatter Drive | Dash, then a radius-3.5 ice burst, roots 2s | 9 | 14 on the way, blast 6–18 | 14s |
| Slot 4 + Left-click | Arctic Severance | 5 swords spin 2s, fly to the aim point (25 blocks) and burst (radius 5) | 12 | 20 in flight; blast 12.5–35 on targets the swords did not touch | 35s |

- **Passive:** +1 XP per hit.
- **Special form:** XP as a resource.
- **Level up:** none. XP is only spent on skills.

## 26. Sound

### Tier I

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Sonic Burst | Sound cone about 8 blocks, knockback | 18 | 7s |
| Slot 2 + Left-click | Resonance Strike | Hits the nearest target within 10 blocks | 18 (36 if marked by Dissonance) | 10s |
| Slot 3 + Left-click | Dissonance | 10 blocks: nausea, slow, fatigue; marks for 10s | 0 | 18s |
| Slot 4 + Left-click | Sonic Veil | Speed II + Resistance II for 8s | 0 | 20s |
| Slot 5 + Left-click | Wail | 15 blocks: Wither 3s, slow, drives enemies away | Wither only | 16s |
| Slot 6 + Left-click | Domain Expansion: Resonant Hall | Opens after 3s, lasts 20s, radius 25. You: Strength II, Haste II, Speed I. Enemies: nausea, slow, fatigue, glowing | 0 | 600s |

- **Passive:** none.

### Tier II (Sound II)

**How to level up:** kill a **Warden** (50% by default to drop a **Resonant Core**, given to the top damage dealer), then **right-click** it while using Sound.

| Skill | Activation | What changes | Damage | Cooldown |
|---|---|---|---|---|
| Sonic Burst II | Slot 1 + Left-click | 0.6s charge, then a piercing 25-block beam that marks | 25.2 | 5.6s |
| Resonance Strike II | Slot 2 + Left-click | Marked targets spread it to up to 3 other marked targets | 25.2 (marked: 50.4, spread: 37.8) | 8s |
| Dissonance II | Slot 3 + Left-click | Becomes a radius-13 sound field for 8s | 0 | 14.4s |
| Sonic Veil II | Slot 4 + Left-click | Also reflects 35% of damage for 8s | Based on damage taken | 16s |
| Wail II | Slot 5 + Left-click | Two waves, radius 19.5, Wither II | Wither only | 12.8s |
| Resonant Hall II | Slot 6 + Left-click | Radius 32.5, marks everyone, pulses every 2s, buffs allies | 3.75–9 per pulse (by number of marked enemies) | 480s |

- New passive: detects enemy players making noise (running, swimming, jumping) within 20 blocks.
- Max health +4 (2 hearts).

## 27. Spike

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Tendril Strike | 6 tendrils stab a target within 6 blocks, slight pull | 3 per tendril (18 total) | 4s |
| Slot 2 + Left-click | Tendril Burst | Spikes burst out, hitting every enemy within 5.5 blocks and knocking them away | 7 | 10s |
| Slot 3 + Left-click | Tendril Grasp | Grabs a target (14 blocks) and drags it in | 5 | 9s |
| Slot 4 + Left-click | Tendril Wall | 7-spike wall in front of you, about 5s, Slowness III | 4 per 0.5s | 16s |
| Slot 5 + Left-click | Tendril Storm (ultimate) | Keeps stabbing a target within 6 blocks for 2.4s | 2.5 per stab (up to 40) | 45s |

- **Passive:** none.
- **Special form / level up:** none.

## 28. The End

**How to get it:** fight the **Ender Dragon** boss and get the top score (damage dealt, +30 for the killing blow) to receive The End book. This power is not in the random pool.

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Dragon Breath Rain | 20 orbs fall within 6.5 blocks (range 30) over 3s | 7 each | 20s |
| Slot 2 + Left-click | Void Well | Pulls for 2s (radius 9), then explodes (radius 5.5) | 9–15 | 16s |
| Slot 3 + Left-click | Breath Sweep | 100° sweep, 20 blocks long, leaves a pool for 3s | 10, pool 2 per 0.5s | 10s |
| Slot 4 + Left-click | Lunge | Lunge 16 blocks, then slam | 13 on the way, slam 10 | 11s |
| Slot 5 + Left-click | Shulker Bullets | 5 homing bullets at targets ahead (25 blocks), Slowness II | 8.5 each, all stack (42.5) | 14s |
| Slot 6 + Left-click | Mirage | 3 phantom dragon heads charge 22 blocks | 17 (once per target) | 21s |

- **Passive:** none.
- **Level up:** none.

## 29. Thunder God

Thunder God's lightning is only the flash and thunder: **no fire, no damage to teammates**. Each bolt hits enemies within radius 3. **Takes no damage from Lightning skills.**

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Triple Strike | 3 bolts at the aim point (24 blocks), slows | 9 per bolt (27 total) | 5s |
| Slot 2 + Left-click | Heaven's Wrath | 2s charge, 7 bolts over a 9×9 area (20 blocks) | 14 per bolt | 18s |
| Slot 3 + Left-click | Thunder Cage | 4s electric cage on the nearest enemy (8 blocks); leaving it gets a bolt and a drag back | 9 per 0.75s (54 total); +12 on escape | 20s |
| Slot 4 + Left-click | Storm Step | Dash 8 blocks, leaving 5 lightning traps for 3s | 12 per trap | 10s |
| Slot 5 + Left-click | Divine Judgment | 3s charge, a great bolt at the aim point (30 blocks) plus 10 around it; launches and blinds | Center 20–40; other bolts 14 | 50s |

- **Passive:** lightning immunity; enemies next to you are shocked for 6 every 20s; if you die with an enemy nearby, 10 bolts are called down (14 each).
- **Special form / level up:** none.

## 30. Twilight Mirage

Much stronger at **night**.

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Shriek Transition | Teleport up to 20 blocks, hits enemies on the way, Wither | 10 (night 22) | 20s |
| Slot 2 + Left-click | Twilight Leap | Knocks back those around you, leap up, slow fall; Speed II in the dark | 0 | 3s |
| Slot 3 + Left-click | Magic Missile | Magic bolt, 20 blocks, Wither | 14 (night 22); splash 10 (night 16) | 4s |
| Slot 3 + **Sneak** + left-click | Magic Missile x3 | 3 bolts in a fan | Same as above | 8s |
| Slot 4 + Left-click | Healing Mirage | Radius-3 zone for 6s, only you and your /powerteam: Regeneration II (night III, plus Speed) | 0 | 30s |
| Slot 5 + Left-click | Phantom Eclipse | 3 phantoms (4 at night) orbit 5s and dive at enemies within 6 blocks | 12 (night 18) per hit | 22s |

**Passive**
- 25% dodge; normal hits have a 33% chance of Wither for 15s; +25% damage to Wardens; Wither immunity.
- No fall damage where it is not too bright.
- **Near death (180s cooldown):** a fatal hit is cancelled, you are left on 4 HP (6 at night) and teleported to a random player. Dying while it recharges has a 10% chance to summon a Warden.
- Weaknesses: slowed in very bright places; in clear daytime, water hurts you.

- **Special form:** night form.
- **Level up:** none.

## 31. Vampire

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Blood Lance | Straight blood spear, drains 60% | 12 | 2.5s |
| Slot 2 + Left-click | Crimson Dash | Charge forward, drains 50% | 11 | 8s |
| Slot 3 + Left-click | Blood Nova | Blood ring out to 7 blocks, knockback, drains 40% | 10 | 12s |
| Slot 4 + Left-click | Death Grip | Drags the nearest target (14 blocks) to you, slows it; heals 6 | 14 | 10s |
| Slot 5 + Left-click | Bat Swarm | 8 bats fly out in a circle and blind; each hit heals 3 | 7 per bat | 14s |
| Slot 6 + **Right-click** | Mist Form | 3s invisible, Speed III, Resistance V (practically invulnerable); bursts at the end | 8 | 20s |
| Slot 7 + **Sneak** | Shadow Leap | Appear behind the target you look at (18 blocks), drains 50% | 14 (night 20) | 7s |
| Slot 8 + Left-click | BLOOD MOON (ultimate, costs 20 XP points) | 10s of Strength III, Speed III, 80% lifesteal, pulls enemies every 2s; then a 7-block blast | 6 per pulse; blast 8–28 | 120s |

- **Passive:** 8% lifesteal (15% at night); every 3 HP lost adds 1 damage to your hits (6s); when hit at ≤8 HP, stabs the nearest enemy for 10 and heals 8 (60s cooldown).
- **Day / night:** at night Speed II, Strength and night vision; in daylight under open sky, Weakness.
- **Special form:** Mist Form, Blood Moon.
- **Level up:** none.

## 32. Water

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Tidal Bolt | Water shot about 75 blocks, slows | 11 | 2.5s |
| Slot 2 + Left-click | Whirlpool | Whirlpool at the aim point (20 blocks), radius 4, 4s, pulls and slows | 3 per second (up to 12) | 16s |
| Slot 3 + Left-click | Wave Crash | 5-block half-circle wave ahead, strong push | 5–13 (more up close) | 9s |
| Slot 4 + Left-click | Aqua Dash | Dash up to 12 blocks, leaves 5 slowing puddles for 3s | 2 per tick (about 12 if the target stays in a puddle) | 8s |
| Slot 5 + Left-click | Tsunami | A wall of water travels about 21 blocks, sweeping enemies | 18 | 35s |
| Slot 6 + Left-click | Bubble Prison | Traps the nearest target within 7 blocks about 3s, Slowness VI + Weakness II | 8 | 18s |
| Slot 7 + Left-click | Hydro Form | 4s as water: Speed III, no damage from entities, touching enemies blinds and slows; ends with a knockback burst | 2 per tick (about 14 real) + 5 at the end | 28s |

- **Passive:** **Aqua Counter** reflects 6 damage with knockback (11s cooldown); cannot drown; puts out fire. In water: Speed II, Haste III, water breathing.
- **Special form:** Hydro Form.
- **Level up:** none.

## 33. Wind

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Gale Slash | Long-range wind blade, pierces and flings | 14 | 3s |
| Slot 2 + Left-click | Cyclone | 3s whirlwind around you that pulls enemies in, then throws them up | 12 | 18s |
| Slot 3 + Left-click | Wind Burst | Knockback and slow within 5 blocks | 6 | 8s |
| Slot 4 + Left-click | Gale Step | Blink 7 blocks, leaving wind trails for 3s | 3 per tick (about 0.5s) | 10s |
| Slot 5 + Left-click | Tempest | Storm at the aim point (20 blocks) for 6s: spins, blinds, slows | 4 per 0.75s (max 32) | 25s |
| Slot 6 + **Right-click** | Sky Leap | Very high jump, then glide down | 0 | 14s |

- **Passive:** Speed II, no fall damage.
- **Special form / level up:** none.

## 34. Wither

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | Wither Bolt | Withering shot, Wither II 3s | 14 | 3s |
| Slot 1 + **Sneak** + left-click | Wither Bolt x3 | 3 shots in a row | 14 each (usually about 14 on one target) | 6.6s |
| Slot 2 + Left-click | Skull Barrage | 5 skulls in a fan | 10 each | 12s |
| Slot 3 + Left-click | Death Mark | Marks the nearest target (6 blocks), explodes 3s later (max 2 marks) | 20, splash 10 | 14s |
| Slot 4 + Left-click | Soul Shatter | 4-block burst around you | 7–16 | 8s |
| Slot 5 + Left-click | Wither Storm | Withering whirlwind at the aim point (20 blocks) for 4s, fires spikes | 3 per tick, spikes 8 | 25s |
| Slot 6 + Left-click | Dark Resurrection | Only at 8 HP or less: heal 8, armor, 5-block blast | 8–25 | 90s |

- **Passive:** Wither immunity, water breathing, +2 HP on a kill, enemies next to you get Wither and 1 damage every 30s.
- **Special form:** Dark Resurrection fires by itself when you are hit at 2 HP or less.
- **Level up:** none.

## 35. Wood Dragon

| Activation | Skill | Description | Damage | Cooldown |
|---|---|---|---|---|
| Slot 1 + Left-click | 龍吼 Dragon Roar | Fan-shaped roar, 8 blocks, roots 2s, poison | 10 | 15s |
| Slot 2 + Left-click | 木劍舞 Wood Sword Dance | 3 wooden blades in a row | 12 per blade (usually about 12 on one target) | 6s |
| Slot 3 + Left-click | 天羅地網 Heaven Net | Radius-6 net at the aim point (20 blocks), roots about 3s, glowing | 4 × 3 = 12 | 20s |
| Slot 4 + Left-click | 狂林衝 Wild Forest Rush | Charge, growing trees on the way, ends with a radius-3.5 burst | Ram 11, burst 5–15 | 14s |
| Slot 5 + Left-click | 生命林 Life Forest | Radius-5 living forest for 5s: Regeneration II + Resistance I | 0 | 25s |
| Slot 6 + Left-click | 根王憤怒 Root King's Wrath | Root wave spreads 11 blocks, lifts enemies about 3s, then slams them | 30 | 60s |

**Passive**
- Poison immunity, +4 armor points.
- **Dragon Might:** enemies within 6 blocks get Slowness I, lose 10% max health and take 11% more damage from you. Does not affect Ice Dragon or Wood Dragon users.
- Standing on grass, moss or dirt: regain 1 HP every 4s.

- **Level up:** none.

---

## Notes from reading the code

These come from the code and have not been tested in game.

1. **Real damage is lower than the code numbers** for fast multi-hit skills. Minecraft gives a target about 0.5s of damage immunity after a hit. Pulsar Beam ticks every 0.2s, so it lands about 7.5 instead of 20. Soul Drain, Hydro Form, Plasma Field, Ember Shield and the Gale Step trail are affected too (Soul Drain still heals on every tick).
2. **Scrap Storm can destroy items.** After 3s the stripped item is put back into the main hand, overwriting whatever is held then. If the victim logs out before that, the item is lost.
3. **Frost Slash** has the same immunity issue: three blades on one target land about 13, not 31.
4. **Earth and Shockwave users can take fall damage** from their own slams; neither power blocks it.
5. **Life Forest buffs enemies too.** Every living thing inside gets the healing and damage reduction.
6. **Verdant Heal** says 6/12 HP in the code, but the loop runs twice as long, so it heals 12/24.
7. **Lightning Shot cooldowns are reversed:** the normal (short) shot takes 12.5s, the Sneak (long) one only 5s. Not fixed yet.
7. **Jump locking may backfire (needs testing).** Dragon Roar and Heaven Net use Jump Boost level 128 and Entangle uses -10 to stop jumping. On 1.21, level 128 may launch victims very high, and -10 may become Jump Boost I.
8. **Tendril Burst** only hits enemies near the 4.5-block ring, not ones next to you.
9. **Air's mid-air jumps may not work (needs testing)**, because the game does not normally register a jump press in the air.
10. **Thunder God's lightning is real:** it also hits teammates and can start fires.
