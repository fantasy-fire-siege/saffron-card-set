# Saffron — wave twelve: the manifest (Saffron 102–111)

Ten new cards (`own-cards.ts`, the SAFFRON block, the TWELFTH WAVE):
the courts and the harbour — the delivery's cross-faction batch. The
Red Banner drills, the Empire reads, the river people trade and sail,
the shadow court keeps its legion, and the set's first "Land" is a
CITY: the White Lighthouse, the river people's fourth, whose beam
holds the small boats off the bar. No new mechanics.

**The artwork is IN** — ten of the delivery's twelve: the
`arcmage_artworks_set11_manifest.csv` kept provisional guids, and the
cards took them as their own (no ghost rows possible — the wave-seven
lesson, held). TWO rows were WITHDRAWN before the wave, by decision:
**the Crimson Shield Wall** (`03824fad-b2a3-40c1-a2e2-5f5c4d0d4b2e`)
and **the Senator of the Marble Court**
(`dfa53ca6-fc1b-42de-a9ca-57216edeb1c7`) — no cards for them; their
files were never brought in. Brought in and printed per card-print.md;
PRINT_EDITION bumped to 25 (the wave's faces beside wave eleven's).
Each file is `card-assets/new/saffron-set/<guid>.webp` (800 × 600
WEBP, opaque), copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the face printed with
`card:render`. The power table runs after the day's two waves.

| # | Card | GUID (provisional) | Type |
|---|------|------|------|
| 102 | The Drillmaster of the Red Banner | `b177ea9f-1956-429e-9537-7d50a44e2757` | Creature — Human (Red Banner) |
| 103 | The Ceremonial Bronze Shield | `d7c4cd9e-64a2-4cf5-8a92-ef9289dc0cb8` | Relic (Neutral) |
| 104 | The Owl of the Great Library | `3f98299d-dbb1-45ae-8f01-3d959149f5df` | Creature — Bird (Empire) |
| 105 | The Victor's Wreath | `38a176a9-5bf6-46b1-97ad-7cf904e322e1` | Relic (Neutral) |
| 106 | The Trader of the Two Harbours | `1fcceb1f-e18d-46b8-988c-1b79155528db` | Creature — Human (House of Nobles) |
| 107 | The White Lighthouse | `54b5a376-0935-4704-aee7-6d87354f960e` | City (House of Nobles) |
| 108 | The Dolphin Escort of the Noble Fleet | `c1d0e708-649e-484d-9d72-68f697f2df4f` | Creature — Dolphin (House of Nobles) |
| 109 | The Gatekeeper of the Duat | `91d7e3a4-0fd0-4d4b-8938-8119f8a3405a` | Creature — Spirit (Dark Legion) |
| 110 | The Whispering Legion | `0eacee41-9528-40ac-84b2-b87c6d9cc4e8` | Creature — Shadow Soldier (Dark Legion) |
| 111 | The Obsidian Sarcophagus | `d90b446f-9948-4b7f-af61-df03b1d64a63` | Relic (Neutral) |

## The delivery's titles are artwork titles

The CSV named a dynastic place, a Greek library and the Olive set's
own prize. The set's rules hold: no personal names, and no collisions
with a card that exists. The Olive Wreath is an equipment of the OLIVE
set already — the wreath here prints by what it does.

| Delivered title | Prints as | Why |
|---|---|---|
| Crimson Shield Wall | — | withdrawn before the wave: no card |
| Drillmaster of the Red Banner | The Drillmaster of the Red Banner | kept as delivered |
| Ceremonial Bronze Shield | The Ceremonial Bronze Shield | kept as delivered (relics are Neutral; the crimson stays in the picture) |
| Owl of the Athenaeum | The Owl of the Great Library | the library, not the Greek name |
| Senator of the Marble Court | — | withdrawn before the wave: no card |
| Olive Wreath of Victory | The Victor's Wreath | the Olive Wreath is the Olive set's equipment already |
| Noble Trader of the Two Harbors | The Trader of the Two Harbours | British harbour, as the set spells it |
| Lighthouse of Ptolemais | The White Lighthouse | Ptolemais carries a personal name; the beam's colour names it |
| Dolphin Escort of the Noble Fleet | The Dolphin Escort of the Noble Fleet | kept as delivered |
| Gatekeeper of the Duat | The Gatekeeper of the Duat | kept as delivered (the Duat is a place) |
| Legion of Whispering Shadows | The Whispering Legion | kept, shortened |
| The Obsidian Sarcophagus | The Obsidian Sarcophagus | kept as delivered |

## The cards, in full

| # | Card | Faction · Type | Cost | Rarity | Text |
|---|------|----------------|------|--------|------|
| 102 | The Drillmaster of the Red Banner | Red Banner · Creature — Human | 3 | uncommon | 2/3 — Once: Target creature hits the castle now. |
| 103 | The Ceremonial Bronze Shield | Neutral · Relic | 2 | common | Use: Your host gets +0/+2 today. |
| 104 | The Owl of the Great Library | Empire · Creature — Bird | 3 | uncommon | 1/3 — Once: Put one card from your sideboard into your hand. |
| 105 | The Victor's Wreath | Neutral · Relic | 4 | uncommon | Use: Target creature gains deadly today. |
| 106 | The Trader of the Two Harbours | House of Nobles · Creature — Human | 3 | uncommon | 2/3 — Arrival: Gain 2 House of Nobles mana today. |
| 107 | The White Lighthouse | House of Nobles · City | — | uncommon | Wall 7 — Creatures with attack 3 or less deal no damage to your castle. |
| 108 | The Dolphin Escort of the Noble Fleet | House of Nobles · Creature — Dolphin | 3 | uncommon | 2/3 — Arrival: Put a 1/1 Dolphin token onto your board. |
| 109 | The Gatekeeper of the Duat | Dark Legion · Creature — Spirit | 4 | uncommon | 2/4 — Bodyguard. Use: Shield target creature. |
| 110 | The Whispering Legion | Dark Legion · Creature — Shadow Soldier | 5 | rare | 3/3 — Swarm. |
| 111 | The Obsidian Sarcophagus | Neutral · Relic | 2 | common | Sacrifice: Gain 3 Dark Legion mana today. |

## The gate's two lessons this wave

- A creature's ability cannot aim at an enemy creature — the
  Gatekeeper's lantern first dimmed a foe (`Use: Target creature gets
  -2/-0 today.`) and now shields a friend (the Star-Priest's line).
- The solo-siege stand-in pilot in `solo-siege-cards.test.ts` now
  pays what the engine pays: colour (a faction card needs one mana of
  its own) and the taxing cities' first-creature surcharge
  (siegeCastExtra) — the Oasis of the Salt Road caught the old plain
  sum on the empire-vs-gaian deal.

## Still waiting

- **The Blue Lotus Drifter** (`589df03d-73ac-4d53-94dc-a0ce00e960bc`,
  wave eleven's twelfth) — its artwork never arrived; the card waits
  for the picture.
