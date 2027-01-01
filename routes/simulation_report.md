# ForeverQuestPath Simulation & Route Optimization Report

**Primary Target Character:** Level 1 Alliance Gnome Rogue starting in **Dun Morogh** (progression through Level 60, max quest level offset `+2`)
**Dataset Loaded:** 6217 total quests (4287 leveling: 2816 Alliance-eligible, 2575 Horde-eligible), 28 dungeons, 50 zone hubs, 411 travel edges, 10 races, 9 classes.

## 1. Comparative Algorithm Simulation (`balanced` profile)

| Strategy | End Level | Total Time (h) | Travel Share (%) | Avg XP / hr | Quests Done | Dungeons Run | Gold Earned | Bags | Class Upgrades | Prereq / Level Violations |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `naive_greedy` | 52 (50%) | 131.85 | 84.5% | 20,387 | 900 | 0 | 101g 83s 95c | 8 | 46 | 0 / 0 |
| `hub_lookahead` | 60 (100%) | 101.61 | 68.8% | 40,226 | 1211 | 17 | 231g 81s 91c | 5 | 68 | 0 / 0 |
| `beam_optimizer` | 60 (100%) | 98.32 | 67.9% | 41,567 | 1191 | 17 | 218g 31s 78c | 6 | 70 | 0 / 0 |

## 2. Optimization Profile Comparison (`beam_optimizer`)

| Profile | Weights (XP / Travel / Dungeon / Reward / Skin) | End Level | Time (h) | Travel (%) | XP / hr | Dungeons Scheduled | Gold | Bags (Max Slots) | Class Upgrades | LW / Beast Quests |
|---|---|---:|---:|---:|---:|---|---:|---:|---:|---:|
| `balanced` (Balanced) | 42/23/18/7/10 | 60 | 98.32 | 67.9% | 41,567 | hall-of-thanes, the-deadmines, the-stockade, blackfathom-deeps, excavation-site-wetlands, gnomeregan, city-of-dalaran, the-drowned-city, krol-dok-stronghold, uldaman, zul-farrak, maraudon, the-temple-of-atal-hakkar, alcaz-prison, blackrock-depths, blackmaw-hold, dire-maul | 218g 31s 78c | 6 (10s) | 70 | 7 / 146 |
| `skinning_lw` (Skinning & Leatherworking) | 30/18/12/10/30 | 60 | 110.56 | 70.7% | 36,947 | hall-of-thanes, the-deadmines, the-stockade, excavation-site-wetlands, gnomeregan, the-drowned-city, krol-dok-stronghold, uldaman, zul-farrak, maraudon, the-temple-of-atal-hakkar, alcaz-prison, blackrock-depths, stratholme, blackrock-spire | 242g 44s 57c | 7 (14s) | 65 | 8 / 161 |
| `dungeon_focus` (Dungeon Focus) | 28/15/43/9/5 | 60 | 112.77 | 69.3% | 36,279 | hall-of-thanes, wailing-caverns, ruins-of-lordaeron, the-deadmines, blackfathom-deeps, the-stockade, excavation-site-wetlands, gnomeregan, razorfen-kraul, city-of-dalaran, scarlet-monastery, the-drowned-city, krol-dok-stronghold, razorfen-downs, uldaman, zul-farrak, maraudon, the-temple-of-atal-hakkar, alcaz-prison, blackrock-depths, blackmaw-hold, stratholme, blackrock-spire, dire-maul, the-shapers-terrace | 240g 55s 76c | 8 (10s) | 61 | 5 / 144 |
| `treasure_bags` (Gold & Bags) | 22/14/8/46/10 | 60 | 106.90 | 69.7% | 38,213 | hall-of-thanes, the-deadmines, the-stockade, excavation-site-wetlands, gnomeregan, the-drowned-city, krol-dok-stronghold, zul-farrak, uldaman, maraudon, alcaz-prison, blackrock-depths, stratholme, dire-maul, blackmaw-hold | 246g 39s 24c | 9 (10s) | 86 | 6 / 148 |
| `fast_xp` (Fast XP & Low Travel) | 55/35/5/5/0 | 60 | 101.95 | 68.9% | 40,076 | hall-of-thanes, the-deadmines, the-stockade, excavation-site-wetlands, gnomeregan, krol-dok-stronghold, uldaman, maraudon, zul-farrak, alcaz-prison, blackrock-depths, the-temple-of-atal-hakkar, blackrock-spire, scholomance | 218g 89s 33c | 5 (10s) | 68 | 6 / 149 |

## 3. Multi-Race & Multi-Class Simulation Matrix (`balanced` profile)

| Character | Start -> End | Time (h) | Travel (%) | XP / hr | Quests | Dungeons | Class Upgrades | Violations (Prereq / MinLv / Red / Elig) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `Alliance_Gnome_ROGUE_1` (Alliance Gnome ROGUE) | Lv 1 Dun Morogh -> 60 | 98.32 | 67.9% | 41,567 | 1191 | 17 | 70 | 0 / 0 / 0 / 0 |
| `Alliance_Gnome_ROGUE_24` (Alliance Gnome ROGUE) | Lv 24 Wetlands -> 60 | 89.28 | 69.6% | 42,775 | 1023 | 16 | 57 | 0 / 0 / 0 / 0 |
| `Alliance_Human_PALADIN_1` (Alliance Human PALADIN) | Lv 1 Elwynn Forest -> 60 | 100.87 | 67.7% | 40,615 | 1182 | 20 | 140 | 0 / 0 / 0 / 0 |
| `Alliance_NightElf_HUNTER_1` (Alliance NightElf HUNTER) | Lv 1 Teldrassil -> 60 | 103.51 | 68.7% | 39,510 | 1187 | 18 | 46 | 0 / 0 / 0 / 0 |
| `Horde_Orc_WARRIOR_1` (Horde Orc WARRIOR) | Lv 1 Durotar -> 60 | 105.95 | 67.5% | 38,597 | 1117 | 18 | 154 | 0 / 0 / 0 / 0 |
| `Horde_Scourge_MAGE_1` (Horde Scourge MAGE) | Lv 1 Tirisfal Glades -> 60 | 102.03 | 66.1% | 40,059 | 1107 | 19 | 46 | 0 / 0 / 0 / 0 |
| `Alliance_HighOrderSkyborne_ROGUE_1` (Alliance HighOrderSkyborne ROGUE) | Lv 1 Zephras Isle -> 60 | 104.77 | 68.3% | 39,157 | 1241 | 17 | 75 | 0 / 0 / 0 / 0 |
| `Horde_WindshaperSkyborne_ROGUE_1` (Horde WindshaperSkyborne ROGUE) | Lv 1 Zephras Isle -> 60 | 104.82 | 66.8% | 39,008 | 1116 | 20 | 68 | 0 / 0 / 0 / 0 |

## 4. Precomputed Starter Zones (`1->24`) & Horde Spine (`20->60`)

### Starting Zones (Level 1-24)

| Route Key | Zone | Faction | Representative | End Lv | Time (h) | Steps | Quests | Violations (P/M) |
|---|---|---|---|---:|---:|---:|---:|---:|
| `1` | Dun Morogh (1) | Alliance | Gnome ROGUE | 24 | 14.73 | 682 | 234 | 0/0 |
| `12` | Elwynn Forest (12) | Alliance | Human PALADIN | 24 | 15.40 | 673 | 227 | 0/0 |
| `14` | Durotar (14) | Horde | Orc WARRIOR | 24 | 15.98 | 659 | 204 | 0/0 |
| `85` | Tirisfal Glades (85) | Horde | Scourge MAGE | 24 | 16.46 | 660 | 201 | 0/0 |
| `141` | Teldrassil (141) | Alliance | NightElf HUNTER | 24 | 16.12 | 724 | 239 | 0/0 |
| `215` | Mulgore (215) | Horde | Tauren DRUID | 24 | 17.07 | 683 | 205 | 0/0 |
| `16593_Alliance` | Zephras Isle (16593) | Alliance | HighOrderSkyborne MAGE | 24 | 14.41 | 680 | 229 | 0/0 |
| `16593_Horde` | Zephras Isle (16593) | Horde | WindshaperSkyborne SHAMAN | 24 | 16.12 | 759 | 242 | 0/0 |

### Horde Spine Profiles (`20->60`)

| Profile | End Lv | Time (h) | Travel (%) | XP / hr | Dungeons | Class Upgrades | Violations (P/M) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `balanced` (Balanced) | 60 | 94.02 | 66.8% | 41,688 | 19 | 142 | 0/0 |
| `skinning_lw` (Skinning & Leatherworking) | 60 | 98.41 | 70.0% | 39,846 | 15 | 141 | 0/0 |
| `dungeon_focus` (Dungeon Focus) | 60 | 96.12 | 66.6% | 40,803 | 23 | 144 | 0/0 |
| `treasure_bags` (Gold & Bags) | 60 | 106.31 | 70.2% | 36,968 | 19 | 167 | 0/0 |
| `fast_xp` (Fast XP & Low Travel) | 60 | 92.97 | 67.1% | 42,188 | 15 | 146 | 0/0 |

## 5. Level 24 Wetlands Regression Benchmark (`Alliance Gnome Rogue`, `24->60`)

| Strategy / Profile | End Lv | Time (h) | Travel (%) | XP / hr | Dungeons | LW / Beast | Violations (P/M) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `naive_greedy` | 59 | 144.70 | 85.7% | 24,918 | 0 | 9/105 | 0/0 |
| `hub_lookahead` | 60 | 89.42 | 68.8% | 42,690 | 16 | 6/121 | 0/0 |
| `beam:balanced` | 60 | 89.28 | 69.6% | 42,775 | 16 | 5/128 | 0/0 |
| `beam:skinning_lw` | 60 | 94.90 | 71.8% | 40,189 | 14 | 7/133 | 0/0 |
| `beam:dungeon_focus` | 60 | 92.82 | 68.5% | 41,093 | 22 | 2/125 | 0/0 |
| `beam:treasure_bags` | 60 | 96.56 | 70.4% | 39,547 | 14 | 4/131 | 0/0 |
| `beam:fast_xp` | 60 | 88.27 | 70.2% | 43,245 | 11 | 5/121 | 0/0 |

## 6. Leveling Milestones (`balanced` route)

| Milestone Level | Elapsed Hours |
|---:|---:|
| Level 5 | 0.49h |
| Level 10 | 2.22h |
| Level 15 | 4.83h |
| Level 20 | 8.79h |
| Level 24 | 14.46h |
| Level 28 | 21.68h |
| Level 30 | 24.92h |
| Level 35 | 34.77h |
| Level 40 | 45.49h |
| Level 45 | 55.49h |
| Level 50 | 70.71h |
| Level 55 | 87.93h |
| Level 60 | 98.32h |

## 7. Opening Steps from Level 1 Dun Morogh (`balanced` route preview, first 40 steps)

| # | Action | Zone | Coords | Step | Lv | XP | Gold | Why |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | `ACCEPT` | Dun Morogh | (29.9, 71.2) | Accept: Dwarven Outfitters | 1 | 0 | - | Grouped in 2-quest local loop; +80 quest XP; Skinnable beasts (74/100) |
| 2 | `ACCEPT` | Dun Morogh | (22.6, 71.4) | Accept: The Boar Hunter | 1 | 0 | - | Grouped in 2-quest local loop; +250 quest XP; Skinnable beasts (76/100) |
| 3 | `COMPLETE` | Dun Morogh | (23.3, 78.7) | Complete: Dwarven Outfitters | 1 | 200 | - | Batched clear (~200 mob XP) |
| 4 | `COMPLETE` | Dun Morogh | (32.3, 71.7) | Complete: The Boar Hunter | 2 | 264 | - | Batched clear (~264 mob XP) |
| 5 | `TURN_IN` | Dun Morogh | (29.9, 71.2) | Turn In: Dwarven Outfitters | 2 | 80 | - | Grouped in 2-quest local loop; +80 quest XP; Skinnable beasts (74/100) |
| 6 | `ACCEPT` | Dun Morogh | (29.9, 71.2) | Accept: Coldridge Valley Mail Delivery | 2 | 0 | - | Immediate local follow-up unlocked at turn-in NPC |
| 7 | `ACCEPT` | Dun Morogh | (29.9, 71.2) | Accept: Encrypted Memorandum | 2 | 0 | - | Immediate local follow-up unlocked at turn-in NPC |
| 8 | `TURN_IN` | Dun Morogh | (28.4, 67.5) | Turn In: Encrypted Memorandum | 2 | 40 | - | Grouped in 3-quest local loop; +40 quest XP |
| 9 | `TURN_IN` | Dun Morogh | (22.6, 71.4) | Turn In: The Boar Hunter | 2 | 250 | - | Grouped in 2-quest local loop; +250 quest XP; Skinnable beasts (76/100) |
| 10 | `TURN_IN` | Dun Morogh | (22.6, 71.4) | Turn In: Coldridge Valley Mail Delivery | 2 | 190 | - | Grouped in 2-quest local loop; +190 quest XP |
| 11 | `ACCEPT` | Dun Morogh | (22.6, 71.4) | Accept: Coldridge Valley Mail Delivery | 2 | 0 | - | Immediate local follow-up unlocked at turn-in NPC |
| 12 | `TURN_IN` | Dun Morogh | (25.1, 75.7) | Turn In: Coldridge Valley Mail Delivery | 2 | 270 | 0g 00s 07c | Grouped in 2-quest local loop; +270 quest XP |
| 13 | `ACCEPT` | Dun Morogh | (25.1, 75.7) | Accept: The Troll Cave | 2 | 0 | - | Grouped in 2-quest local loop; +360 quest XP |
| 14 | `ACCEPT` | Dun Morogh | (29.7, 71.2) | Accept: A New Threat | 2 | 0 | - | Grouped in 2-quest local loop; +170 quest XP |
| 15 | `COMPLETE` | Dun Morogh | (32.0, 74.1) | Complete: A New Threat | 3 | 220 | - | Batched clear (~220 mob XP) |
| 16 | `COMPLETE` | Dun Morogh | (20.8, 75.9) | Complete: The Troll Cave | 3 | 272 | - | Batched clear (~272 mob XP) |
| 17 | `TURN_IN` | Dun Morogh | (25.1, 75.7) | Turn In: The Troll Cave | 3 | 360 | - | Grouped in 2-quest local loop; +360 quest XP |
| 18 | `TURN_IN` | Dun Morogh | (29.7, 71.2) | Turn In: A New Threat | 3 | 170 | - | Grouped in 2-quest local loop; +170 quest XP |
| 19 | `ACCEPT` | Dun Morogh | (33.9, 72.2) | Accept: Supplies to Tannok | 3 | 0 | - | Carry delivery to Dun Morogh (zero detour) |
| 20 | `ACCEPT` | Dun Morogh | (28.6, 67.6) | Accept: A Refugee's Quandary | 3 | 0 | - | Grouped in 2-quest local loop; +250 quest XP |
| 21 | `ACCEPT` | Dun Morogh | (25.1, 75.7) | Accept: The Stolen Journal | 3 | 0 | - | Grouped in 2-quest local loop; +550 quest XP |
| 22 | `COMPLETE` | Dun Morogh | (23.3, 78.5) | Complete: A Refugee's Quandary | 3 | 240 | - | Batched clear (~240 mob XP) |
| 23 | `COMPLETE` | Dun Morogh | (30.5, 80.2) | Complete: The Stolen Journal | 4 | 308 | - | Batched clear (~308 mob XP) |
| 24 | `TURN_IN` | Dun Morogh | (25.1, 75.7) | Turn In: The Stolen Journal | 4 | 550 | - | Grouped in 2-quest local loop; +550 quest XP |
| 25 | `ACCEPT` | Dun Morogh | (25.1, 75.7) | Accept: Senir's Observations | 4 | 0 | - | Immediate local follow-up unlocked at turn-in NPC |
| 26 | `TURN_IN` | Dun Morogh | (28.6, 67.6) | Turn In: A Refugee's Quandary | 4 | 250 | - | Grouped in 2-quest local loop; +250 quest XP |
| 27 | `TURN_IN` | Dun Morogh | (33.5, 71.8) | Turn In: Senir's Observations | 4 | 340 | - | Grouped in 2-quest local loop; +340 quest XP |
| 28 | `ACCEPT` | Dun Morogh | (33.5, 71.8) | Accept: Senir's Observations | 4 | 0 | - | Carry delivery to next hub/zone |
| 29 | `ACCEPT` | Dun Morogh | (33.5, 71.8) | Accept: The Adventurer | 4 | 0 | - | Carry delivery to next hub/zone |
| 30 | `ACCEPT` | Dun Morogh | (28.7, 67.5) | Accept: Grund and Gozwin | 4 | 0 | - | Grouped in 2-quest local loop; +410 quest XP; 6-slot bag |
| 31 | `ACCEPT` | Dun Morogh | (25.0, 76.0) | Accept: Scalding Mornbrew Delivery | 4 | 0 | - | Grouped in 2-quest local loop; +230 quest XP |
| 32 | `TURN_IN` | Dun Morogh | (28.8, 66.4) | Turn In: Scalding Mornbrew Delivery | 4 | 230 | - | Grouped in 2-quest local loop; +230 quest XP |
| 33 | `ACCEPT` | Dun Morogh | (28.8, 66.4) | Accept: Bring Back the Mug | 4 | 0 | - | Immediate local follow-up unlocked at turn-in NPC |
| 34 | `TURN_IN` | Dun Morogh | (25.0, 76.0) | Turn In: Bring Back the Mug | 4 | 450 | - | Grouped in 2-quest local loop; +450 quest XP |
| 35 | `COMPLETE` | Dun Morogh | (27.3, 62.9) | Complete: Grund and Gozwin | 5 | 328 | - | Clear area (~328 mob XP) |
| 36 | `TURN_IN` | Dun Morogh | (28.7, 67.5) | Turn In: Grund and Gozwin | 5 | 410 | - | Grouped in 2-quest local loop; +410 quest XP; 6-slot bag |
| 37 | `TRAVEL` | Dun Morogh | (45.3, 51.9) | Travel to Dun Morogh | 5 | 0 | - | Head to Dun Morogh hub for 6-quest loop |
| 38 | `ACCEPT` | Dun Morogh | (45.3, 51.9) | Accept: Flintfire's Shipment | 5 | 0 | - | Grouped in 6-quest local loop; +625 quest XP |
| 39 | `ACCEPT` | Dun Morogh | (46.0, 51.7) | Accept: Tools for Steelgrill | 5 | 0 | - | Grouped in 6-quest local loop; +110 quest XP |
| 40 | `ACCEPT` | Dun Morogh | (46.8, 52.4) | Accept: Beer Basted Boar Ribs | 5 | 0 | - | Grouped in 6-quest local loop; +625 quest XP; Skinnable beasts (62/100) |

## 8. Scheduled Dungeon Windows (`dungeon_focus` vs `balanced`)

### Profile `balanced`
- **Step 265 — Dungeon Run: The Hall of Thanes** at Level 14 in Ironforge (27.7, 47.9): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 13-18 window (+5,422 kill XP + boss drops)
- **Step 405 — Dungeon Run: The Deadmines** at Level 18 in Westfall (42.5, 71.7): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 18-23 window (+6,788 kill XP + boss drops)
- **Step 698 — Dungeon Run: The Stockade** at Level 24 in Stormwind City (49.3, 68.4): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 22-30 window (+8,336 kill XP + boss drops)
- **Step 860 — Dungeon Run: Blackfathom Deeps** at Level 27 in Ashenvale (14.6, 15.3): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 24-32 window (+7,841 kill XP + boss drops)
- **Step 996 — Dungeon Run: Excavation Site: Wetlands** at Level 29 in Wetlands (47.8, 56.2): 5 quest(s), Batched 5 dungeon quest(s) in optimal Lv 24-29 window (+8,406 kill XP + boss drops)
- **Step 1064 — Dungeon Run: Gnomeregan** at Level 30 in Dun Morogh (24.5, 39.8): 6 quest(s), Batched 6 dungeon quest(s) in optimal Lv 29-38 window (+9,779 kill XP + boss drops)
- **Step 1179 — Dungeon Run: City of Dalaran** at Level 32 in Alterac Mountains (8.5, 59.3): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 28-33 window (+6,958 kill XP + boss drops)
- **Step 1638 — Dungeon Run: The Drowned City** at Level 38 in Stranglethorn Vale (21.3, 27.8): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 30-40 window (+8,995 kill XP + boss drops)
- **Step 1750 — Dungeon Run: Krol'dok Stronghold** at Level 40 in Riverglades (39.5, 39.1): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 37-45 window (+11,183 kill XP + boss drops)
- **Step 2142 — Dungeon Run: Uldaman** at Level 45 in Badlands (43.5, 13.7): 8 quest(s), Batched 8 dungeon quest(s) in optimal Lv 42-52 window (+13,481 kill XP + boss drops)
- **Step 2255 — Dungeon Run: Zul'Farrak** at Level 46 in Tanaris (38.7, 20.1): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 44-54 window (+12,416 kill XP + boss drops)
- **Step 2393 — Dungeon Run: Maraudon** at Level 47 in Desolace (29.2, 62.6): 6 quest(s), Batched 6 dungeon quest(s) in optimal Lv 46-55 window (+15,109 kill XP + boss drops)
- **Step 2804 — Dungeon Run: The Temple of Atal'Hakkar** at Level 51 in Swamp of Sorrows (70.0, 53.7): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 50-60 window (+12,348 kill XP + boss drops)
- **Step 2826 — Dungeon Run: Alcaz Prison** at Level 51 in Dustwallow Marsh (75.3, 14.1): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 48-53 window (+12,820 kill XP + boss drops)
- **Step 3244 — Dungeon Run: Blackrock Depths** at Level 55 in Searing Gorge (34.8, 85.3): 8 quest(s), Batched 8 dungeon quest(s) in optimal Lv 52-60 window (+17,900 kill XP + boss drops)
- **Step 3533 — Dungeon Run: Blackmaw Hold** at Level 58 in Azshara (38.4, 32.6): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 55-60 window (+14,184 kill XP + boss drops)
- **Step 3619 — Dungeon Run: Dire Maul** at Level 59 in Feralas (59.0, 41.8): 10 quest(s), Batched 10 dungeon quest(s) in optimal Lv 58-60 window (+24,210 kill XP + boss drops)

### Profile `dungeon_focus`
- **Step 206 — Dungeon Run: The Hall of Thanes** at Level 13 in Ironforge (27.7, 47.9): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 13-18 window (+5,664 kill XP + boss drops)
- **Step 339 — Dungeon Run: Wailing Caverns** at Level 17 in The Barrens (46.0, 35.8): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 15-25 window (+6,419 kill XP + boss drops)
- **Step 436 — Dungeon Run: Ruins of Lordaeron** at Level 20 in Undercity (72.5, 11.4): 1 quest(s), Batched 1 dungeon quest(s) in optimal Lv 15-20 window (+4,053 kill XP + boss drops)
- **Step 452 — Dungeon Run: The Deadmines** at Level 20 in Westfall (42.5, 71.7): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 18-23 window (+5,690 kill XP + boss drops)
- **Step 705 — Dungeon Run: Blackfathom Deeps** at Level 25 in Ashenvale (14.6, 15.3): 5 quest(s), Batched 5 dungeon quest(s) in optimal Lv 24-32 window (+9,537 kill XP + boss drops)
- **Step 717 — Dungeon Run: The Stockade** at Level 25 in Stormwind City (49.3, 68.4): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 22-30 window (+7,948 kill XP + boss drops)
- **Step 740 — Dungeon Run: Excavation Site: Wetlands** at Level 26 in Wetlands (47.8, 56.2): 1 quest(s), Batched 1 dungeon quest(s) in optimal Lv 24-29 window (+6,390 kill XP + boss drops)
- **Step 934 — Dungeon Run: Gnomeregan** at Level 29 in Dun Morogh (24.5, 39.8): 6 quest(s), Batched 6 dungeon quest(s) in optimal Lv 29-38 window (+9,843 kill XP + boss drops)
- **Step 1007 — Dungeon Run: Razorfen Kraul** at Level 30 in The Barrens (42.3, 90.2): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 30-40 window (+8,944 kill XP + boss drops)
- **Step 1122 — Dungeon Run: City of Dalaran** at Level 32 in Alterac Mountains (8.5, 59.3): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 28-33 window (+6,958 kill XP + boss drops)
- **Step 1467 — Dungeon Run: Scarlet Monastery** at Level 36 in Tirisfal Glades (85.0, 32.0): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 28-45 window (+8,508 kill XP + boss drops)
- **Step 1598 — Dungeon Run: The Drowned City** at Level 38 in Stranglethorn Vale (21.3, 27.8): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 30-40 window (+8,995 kill XP + boss drops)
- **Step 1715 — Dungeon Run: Krol'dok Stronghold** at Level 39 in Riverglades (39.5, 39.1): 1 quest(s), Batched 1 dungeon quest(s) in optimal Lv 37-45 window (+9,771 kill XP + boss drops)
- **Step 1764 — Dungeon Run: Razorfen Downs** at Level 40 in The Barrens (49.3, 93.8): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 40-50 window (+13,023 kill XP + boss drops)
- **Step 1949 — Dungeon Run: Uldaman** at Level 42 in Badlands (43.5, 13.7): 6 quest(s), Batched 6 dungeon quest(s) in optimal Lv 42-52 window (+13,850 kill XP + boss drops)
- **Step 2145 — Dungeon Run: Zul'Farrak** at Level 45 in Tanaris (38.7, 20.1): 5 quest(s), Batched 5 dungeon quest(s) in optimal Lv 44-54 window (+13,069 kill XP + boss drops)
- **Step 2230 — Dungeon Run: Maraudon** at Level 46 in Desolace (29.2, 62.6): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 46-55 window (+13,664 kill XP + boss drops)
- **Step 2694 — Dungeon Run: The Temple of Atal'Hakkar** at Level 50 in Swamp of Sorrows (70.0, 53.7): 2 quest(s), Batched 2 dungeon quest(s) in optimal Lv 50-60 window (+14,927 kill XP + boss drops)
- **Step 2801 — Dungeon Run: Alcaz Prison** at Level 51 in Dustwallow Marsh (75.3, 14.1): 4 quest(s), Batched 4 dungeon quest(s) in optimal Lv 48-53 window (+13,945 kill XP + boss drops)
- **Step 2985 — Dungeon Run: Blackrock Depths** at Level 52 in Searing Gorge (34.8, 85.3): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 52-60 window (+14,357 kill XP + boss drops)
- **Step 3336 — Dungeon Run: Blackmaw Hold** at Level 55 in Azshara (38.4, 32.6): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 55-60 window (+14,814 kill XP + boss drops)
- **Step 3624 — Dungeon Run: Stratholme** at Level 58 in Eastern Plaguelands (26.6, 8.9): 6 quest(s), Batched 6 dungeon quest(s) in optimal Lv 58-60 window (+18,323 kill XP + boss drops)
- **Step 3664 — Dungeon Run: Blackrock Spire** at Level 59 in Burning Steppes (29.0, 38.0): 10 quest(s), Batched 10 dungeon quest(s) in optimal Lv 55-60 window (+24,780 kill XP + boss drops)
- **Step 3692 — Dungeon Run: Dire Maul** at Level 59 in Feralas (59.0, 41.8): 10 quest(s), Batched 10 dungeon quest(s) in optimal Lv 58-60 window (+23,266 kill XP + boss drops)
- **Step 3711 — Dungeon Run: The Shaper's Terrace** at Level 60 in Un'Goro Crater (50.0, 12.0): 3 quest(s), Batched 3 dungeon quest(s) in optimal Lv 58-60 window (+13,870 kill XP + boss drops)
