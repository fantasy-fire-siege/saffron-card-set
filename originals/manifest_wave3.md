# Saffron — wave three: the manifest (Saffron 13–22)

The ten artworks of `saffron_artworks_vol2_manifest.csv` as cards
(packages/db/src/data/own-cards.ts, the SAFFRON block, the THIRD WAVE).
Each file is `card-assets/new/saffron-set/<guid>.webp`, brought in per
card-print.md "Bringing in the artwork": copied to
`card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, printed with `card:render`.

**Model:** `zai/glm-image` — one prompt per call, one image per call.
**Delivered:** 800 × 600 WEBP, opaque, named exactly as given.

| # | Card | GUID | CSV name (if renamed) | Notes |
|---|------|------|----------------------|-------|
| 13 | The Bringer of the Day | `458728ce-3bcf-48a4-894f-9434275178a3` | was "The Bringer of the Dawn" | Empire pharaoh blessing the sunrise from the temple terrace. "Dawn" is the night claimant's title-word (card-sets.md 0.65) — the day king brings the DAY. |
| 14 | The Bringer of the Dusk | `0699bf78-698a-4df4-8152-c35a7d027538` | — | Dark Legion pharaoh lowering the last light above the descending stairway. A faint signature sits in the bottom right corner; the face's art window crops it. || 15 | Bennu the Dawn Heron | `0a40d4ac-c548-4cde-878e-24f3368e3f7b` | — | The Bennu landing on a river stone at first light — a creature's descriptive name, not a court's title, so "Dawn" stays. |
| 16 | The Serpopard Twins | `0ea450fa-e72d-49d5-9ec0-149406c890b4` | — | Two leopard-bodied serpopards leaving the wadi. |
| 17 | The Scarab of Khepri | `b409f584-a247-4a21-afc3-c68ab08d01f9` | — | The faience scarab rolling the sun-disc up the ramp. The CSV said "creature/relic"; the set's rule (divinities only as claims and relics) made it a RELIC. |
| 18 | The Star-Priest of Iunu | `95d1ef53-2b2d-49a4-bfd1-db2dce20cbe1` | — | The priest comparing the star chart with the night sky. A faint signature bottom right, cropped by the art window. |
| 19 | The Lotus Barge | `8228f30e-2898-441b-8c64-8313ac41c8eb` | — | The ceremonial barge drifting through blooming lotus. |
| 20 | The Great Pylon of the Rising Sun | `a11569e7-b564-4d3e-9292-ef80a2c6a893` | — | The monumental pylon with flag masts, procession and doorway guards — the Empire's third city. |
| 21 | The Labyrinth of the Twelve Gates | `9d4d687a-6131-4705-8414-919e92fce891` | — | The limestone labyrinth, one court glowing at dusk — the shadow court's third city. |
| 22 | The Weighing of the Heart | `69ff78e8-10e9-4ea9-af51-6f2a16ee6107` | — | The planted balance, the glowing heart against the feather, the jackal-headed judge. |

All ten are brought in and printed. No REGENs were asked for.

## The cards, in full

| # | Card | Faction · Type | Cost / Wall | Rarity | Body | Text |
|---|------|----------------|-------------|--------|------|------|
| 13 | The Bringer of the Day | Empire · Creature — Pharaoh | 5 | rare | 4/5 | Arrival: Your host gets +1/+1 today. |
| 14 | The Bringer of the Dusk | Dark Legion · Creature — Pharaoh | 5 | rare | 4/5 | Arrival: The enemy castle's bonus is disabled today. |
| 15 | Bennu the Dawn Heron | Gaian · Creature — Bird | 4 | rare | 3/3 | Flying. · Fallen: Put a 1/1 Bird token onto your board. |
| 16 | The Serpopard Twins | Gaian · Creature — Serpopard | 4 | uncommon | 2/3 | Swarm. · Arrival: Put a token copy of me onto your board. |
| 17 | The Scarab of Khepri | Neutral · Relic | 3 | uncommon | — | Use: Target creature gains flying today. |
| 18 | The Star-Priest of Iunu | Empire · Creature — Human | 3 | uncommon | 1/3 | Use: Shield target creature. |
| 19 | The Lotus Barge | House of Nobles · Event | 3 | uncommon | — | Creatures deal no damage to your castle today. |
| 20 | The Great Pylon of the Rising Sun | Empire · City | wall 6 | uncommon | — | Creatures with attack 2 or less deal no damage to your castle. |
| 21 | The Labyrinth of the Twelve Gates | Dark Legion · City | wall 7 | uncommon | — | Your castle takes no damage on Wednesday. |
| 22 | The Weighing of the Heart | Dark Legion · Event | 2 | uncommon | — | Destroy target creature with a +1/+1 counter. |

## The decisions, for the record

- **No PACT on the pharaohs.** The first design gave each king the
  other's colour in his cost (the joint peace, in the price). The set
  stands alone and no Saffron card asks for a second colour
  (card-sets.test.ts) — the peace stays out of the price, and the pair
  keeps its court's mana only.
- **The Pylon's bonus.** "Each dusk your castle gains 1 defence" was
  taken within the faction — Arcmage's Ost'Gilliam, an Empire city,
  already carries it. The palisade-2 line was free in the Empire and
  fits the gate with its doorway guards.
- **The two pharaohs are not gods.** Their flavour says what the lore
  says (card-sets.md): nobody can name a miracle — the day king stands
  where the sun rises and the court writes it down.
- **The Dusk arrival is the suppress, not a dim.** The first design
  ("Attackers get -1/-1 today") was a DEFENDER's line: creatures are
  never defending (siege.md rule 1 — only the attacker has a board),
  so it would have dimmed the pharaoh's own host. He arrives as the
  suppress instead — the besieged city's one light goes out for the
  day, the same reading the Ember of the Day Furnace gives the
  mechanic ("smother their city's little sun with it").
