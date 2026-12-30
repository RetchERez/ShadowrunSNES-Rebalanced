# Shadowrun: Rebalanced

By RetchERezzed

> A balance patch for Shadowrun on SNES that reduces grind and smooths progression while preserving the original game.

**[Download the latest version](https://github.com/RetchERez/ShadowrunSNES-Rebalanced/releases/latest)**

Version 1.0

A full-game balance patch for Shadowrun (SNES) aimed at reducing grind
and smoothing progression across a complete playthrough. Karma gain is
faster, common enemies pay out more, selected shop prices are lower,
key spell costs are reduced, Powerball is stronger, and runner hire
costs are cheaper while elite runners remain premium hires.

Rebalanced does not rewrite vanilla dialogue. When a displayed balance
value changes, only the numerical amount is changed. The original
runner dialogue, shop wording, spell names, and other vanilla prose are
preserved.

## Target ROM

Name: Shadowrun (USA)  
Format: Clean, unheadered SNES ROM  
Size: 1,048,576 bytes  
CRC32: 3F34DFF0

## Installation

1. Back up the original ROM and any save files
2. Open Floating IPS or another standard IPS patcher
3. Choose Apply Patch
4. Select Shadowrun_Rebalanced_v1_0.ips
5. Select a clean, unheadered USA Shadowrun ROM
6. Save the patched ROM as a new file

## Verify The Patch

Clean ROM CRC32: 3F34DFF0  
Rebalanced v1.0 CRC32: 4C0AC2E8

## Changes

## Karma

1. Karma per 8 EXP becomes 1 Karma per 4 EXP

## Enemy Nuyen Drops

10 becomes 20  
20 becomes 40  
30 becomes 60  
40 becomes 80  
50 becomes 100  
60 becomes 120  
70 becomes 140  
80 becomes 160  
90 becomes 180  
100 becomes 200  
150 becomes 200  
170 becomes 200  
180 becomes 200  
200 remains 200

## Shop Prices

Grenade: 100 becomes 75  
Colt L36: 500 becomes 300  
Fichetti Security 500: 2,000 becomes 1,500  
Ares Viper: 4,000 becomes 3,000  
Mesh Jacket: 5,000 becomes 3,500  
Ruger WarHawk: 9,000 becomes 6,500  
Defiance T-250: 15,000 becomes 10,000

The grenade seller's spoken quote and the affected shop descriptions
show the new amounts. Vanilla wording is otherwise unchanged.

## Spells: Cost And Damage

Heal base MP cost: 4 becomes 3  
Freeze base MP cost: 4 becomes 3  
Summon Spirit MP cost: unchanged  
Powerball base MP cost: 4 becomes 3  
Powerball damage per level: 6 becomes 10  
Powerball maximum at level 6: 36 becomes 60

The spell menu's displayed MP costs for Heal, Freeze, and Powerball are
updated at every spell level to match the reduced cost.

RUNNER HIRE COSTS (Low / Medium / High)

Kitsune: 2,400 / 2,700 / 3,000 becomes 2,000 / 2,250 / 2,500  
Norbert: 1,500 / 1,800 / 2,000 becomes 1,250 / 1,500 / 1,700  
Spatter: 1,500 / 1,800 / 2,000 becomes 1,250 / 1,500 / 1,700  
Anders: 800 / 900 / 1,000 becomes 650 / 750 / 850  
Jetboy: 800 / 900 / 1,000 becomes 500 / 700 / 850  
Frogtongue: 1,000 / 1,200 / 1,500 becomes 800 / 1,000 / 1,250  
Steelflight: 4,000 / 4,500 / 5,000 becomes 3,250 / 3,750 / 4,250  
Akimi: 8,000 / 9,000 / 10,000 becomes 6,500 / 7,500 / 8,500  
Jangadance: 800 / 1,200 / 1,500 becomes 650 / 950 / 1,250  
Hamfist: 300 / 400 / 500 becomes 250 / 350 / 400  
Orifice: 300 / 400 / 500 becomes 250 / 350 / 400  
Dances with Clams: 1,000 / 1,700 / 2,000 becomes 900 / 1,400 / 1,700

All numerical runner hire quotes that correspond to these prices are
updated, including the initial numeric quotes for Akimi, Kitsune,
Norbert, and Spatter. No runner sentence is shortened or rewritten to
make a price fit.

## Dialogue And Menu Text

Only balance-related numbers are changed. Rebalanced preserves the
original wording around those numbers. Updated visible text includes:

* The grenade seller's price quote
* Affected shop item descriptions
* Heal, Freeze, and Powerball menu costs
* Runner hire and negotiation price quotes
* Enemy nuyen amount messages

## Using With Shadowrun: Expanded Dialogue 1.1

The same Shadowrun_Rebalanced_v1_0.ips works with Option A, B, or C.  
No combined ZIP or option-specific Rebalanced patch is required.

1. Begin with a clean, unheadered USA ROM with CRC32 3F34DFF0
2. Apply one Expanded Dialogue 1.1 option
3. Apply Shadowrun_Rebalanced_v1_0.ips
4. Do not apply more than one dialogue option

Compatibility with the supplied Expanded Dialogue v1.1 patches was
verified by applying both projects in both orders and comparing the
exact outputs. The patches have no overlapping IPS writes. Applying
them in either order produces the same final ROM.

Final CRC32 values with both projects installed:

Option A: Full Expansion: 25865234  
Option B: Response Expanded: 9830F327  
Option C: Ask About Expanded: A8ED7340

## Compatibility

This patch targets the clean, unheadered USA ROM with CRC32 3F34DFF0.  
It is compatible with the supplied Shadowrun: Expanded Dialogue v1.1
options as described above. Compatibility with other ROM hacks is not
guaranteed.

## Credits

Balance direction, release packaging, and documentation by
RetchERezzed

## Special Thanks

Tony Hedstrom for Shadowrun SNES ROM Editor v1.3  
https://codehut.gshi.org/

Data Crystal contributors for Shadowrun SNES ROM identification and
ROM mapping  
https://datacrystal.tcrf.net/wiki/Shadowrun_(SNES)

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
