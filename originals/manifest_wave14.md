# Saffron — wave fourteen: the manifest (Saffron 142–153)

Twelve new cards (`own-cards.ts`, the SAFFRON block, the FOURTEENTH
WAVE): the answer wave — eleven EVENTS and one CURSE, all removal, all
defender kit. The set's first BLASTS (a 2-damage sweep for the Empire,
a 3-damage sweep for the nomads), its first EDICT, its first CURSE, the
counterspell ladder (a creature, a spell, a whole card — one mana apart
at the top), the plain destroy, and a one-mana bounce. No creatures, no
relics — the defender fields none of those, and every card here is cast
from behind a wall.

**The artwork is IN** — all twelve of the
`arcmage_artworks_set13_manifest.csv` rows arrived and are brought in.
The provisional guids are the cards' own (no ghost rows — the
wave-seven lesson, held). Brought in and printed per card-print.md;
PRINT_EDITION bumped to 32. Each file is
`card-assets/new/saffron-set/<guid>.webp` (800 × 600 WEBP, opaque),
copied to `card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the face printed with
`card:render`. The power table runs after the batch.

| # | Card | GUID (provisional) | Type |
|---|------|------|------|
| 142 | Weighed and Wanting | `013cfb7e-8125-4d06-94b0-1a30db6a1428` | Event (Empire) |
| 143 | Refused by the Day | `932a8c94-dde1-40b6-9523-0aed8fea3350` | Event (Empire) |
| 144 | The Unspoken Name | `e9eb5c83-069d-4a3a-a598-e479b0534872` | Event (House of Nobles) |
| 145 | Denied by the Scribes | `f9c29a2d-be62-41e4-bcb1-8361c9224394` | Event (House of Nobles) |
| 146 | Written in Water | `5963ad45-01f5-420a-a448-53a2e53d74f5` | Event (House of Nobles) |
| 147 | Rolled Back by the Flood | `e2ccd095-c6d0-469a-b1bf-80479c0d68d8` | Event (House of Nobles) |
| 148 | The Second Burial | `b9a965e2-1ec9-4388-88a6-fd022fb253bb` | Event (Dark Legion) |
| 149 | Snuffed Ka-Flame | `76f5f814-37c4-4319-ac67-73c74f7ce8ba` | Event (Dark Legion) |
| 150 | The Asp's Verdict | `a1fcad22-e0e3-4e68-a16a-256e03db5ddc` | Event (Dark Legion) |
| 151 | Cracked to the Core | `67826d62-b1a1-4df5-a862-37976dbd864e` | Enchantment (Dark Legion) |
| 152 | Searing Verdict of Ra | `e13edea4-41b6-4e69-b8d7-943bcf8911a3` | Event (Red Banner) |
| 153 | Kiln's Reply | `d9a08959-4adb-481d-a7d5-7bb6f4911c12` | Event (Red Banner) |

## The delivery's realms were colours, its notes were effect briefs

The manifest's realm column carried colours (White, Blue, Black, Red)
and its notes named the effect per colour — *White removal, Blue
counterspell, Blue bounce, Black artifact removal, Red burn*. The
colours filed by the set's mapping: **White → the Empire** (the day
court's order), **Blue → the river people**, **Black → the shadow
court**, **Red → the nomads**. The "Black artifact removal" brief has
no target in the game's vocabulary yet — relics cannot be aimed at —
so the jar cracks whoever it is cast at instead: the set's first CURSE.

**One card came back out the same day (0.90):** **Rolled Back by the
Flood** — the artwork was not liked, and a bounce priced at 1 is
badly balanceable. The card is gone (the counts below predate the
removal); its artwork rests in the delivery folder. **And Snuffed
Ka-Flame was reworked before its first boot**: the edict became
`Destroy target creature if your opponent controls a relic.`
(card-script.md 0.70 — a defender never holds relics, so the
condition reads the RAID: the raid's relics are a liability).

| Delivered title | Prints as | Why |
|---|---|---|
| Weighed and Wanting | Weighed and Wanting | kept as delivered; the scales find the wanting |
| Refused by the Dawn | Refused by the Day | an EMPIRE card may not claim the night claimant's word |
| The Unspoken Name | The Unspoken Name | kept as delivered — the counterspell ladder's bottom |
| Denied by the Scribes | Denied by the Scribes | kept as delivered |
| Written in Water | Written in Water | kept as delivered |
| ~~Rolled Back by the Nile~~ | — | REMOVED 0.90 — the artwork was not liked, and a 1-mana bounce is badly balanceable |
| The Second Burial | The Second Burial | kept as delivered — the reburial that takes anyone |
| Snuffed Ka-Flame | Snuffed Ka-Flame | kept as delivered — reworked to the relic-conditioned destroy |
| The Asp's Verdict | The Asp's Verdict | kept as delivered — the bite and the withering |
| Cracked to the Core | Cracked to the Core | kept as delivered — the set's first CURSE |
| Searing Verdict of Ra | Searing Verdict of Ra | a SPELL may keep a god's name, as the Barque does |
| Kiln's Reply | Kiln's Reply | kept as delivered |

## The cards, in full

| # | Card | Faction · Type | Cost | Rarity | Text |
|---|------|----------------|------|--------|------|
| 142 | Weighed and Wanting | Empire · Event | 3 | uncommon | Target creature gets -3/-3 today. |
| 143 | Refused by the Day | Empire · Event | 4 | uncommon | Deal 2 damage to every creature. |
| 144 | The Unspoken Name | House of Nobles · Event | 2 | uncommon | Neutralise the next creature your opponent casts. |
| 145 | Denied by the Scribes | House of Nobles · Event | 2 | uncommon | Neutralise the next spell your opponent casts. |
| 146 | Written in Water | House of Nobles · Event | 3 | uncommon | Neutralise the next card your opponent casts. |
| ~~147~~ | ~~Rolled Back by the Flood~~ | ~~House of Nobles · Event~~ | — | — | REMOVED 0.90 — the artwork was not liked, and a 1-mana bounce is badly balanceable; the numbering skips it |
| 148 | The Second Burial | Dark Legion · Event | 5 | uncommon | Destroy target creature. |
| 149 | Snuffed Ka-Flame | Dark Legion · Event | 2 | common | Destroy target creature if your opponent controls a relic. |
| 150 | The Asp's Verdict | Dark Legion · Event | 4 | uncommon | Deal 2 damage to target creature. It gets -2/-2 today. |
| 151 | Cracked to the Core | Dark Legion · Enchantment | 3 | uncommon | Enchanted creature gets -3/-3. |
| 152 | Searing Verdict of Ra | Red Banner · Event | 4 | uncommon | Deal 4 damage to target creature. |
| 153 | Kiln's Reply | Red Banner · Event | 5 | uncommon | Deal 3 damage to every creature. |

## Still waiting

- **The Blue Lotus Drifter** (`589df03d-73ac-4d53-94dc-a0ce00e960bc`,
  wave eleven's twelfth) — its artwork never arrived; the card waits
  for the picture.
