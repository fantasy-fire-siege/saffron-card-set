# Saffron — wave four: the manifest (Saffron 23–32)

The ten artworks of `saffron_artworks_vol3_manifest.csv` as cards
(packages/db/src/data/own-cards.ts, the SAFFRON block, the FOURTH
WAVE) — and one replacement. Row 23 of the CSV carries the SAME guid
as wave three's card 13: the day pharaoh's artwork was REPLACED (the
winged pharaoh hovering above the temple), the card renamed and
reworked in place. The other nine are new cards. Each file is
`card-assets/new/saffron-set/<guid>.webp`, brought in per
card-print.md "Bringing in the artwork": copied to
`card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, printed with `card:render`.

**Model:** `zai/glm-image` — one prompt per call, one image per call.
**Delivered:** 800 × 600 WEBP, opaque, named exactly as given.

| # | Card | GUID | vs the CSV | Notes |
|---|------|------|------------|-------|
| 13→23 | The Pharaoh Ascendant | `458728ce-3bcf-48a4-894f-9434275178a3` | REPLACEMENT art + rename | Was wave three's "The Bringer of the Day". Now winged and hovering: gained Flying, paid 4/5 → 4/4 — and carries AFTERLIFE, like his rival. PRINT_EDITION 15 → 16 for the replaced face. |
| 24 | The Sphinx of the Twin Horizons | `16cb0bdb-3ab0-4b46-99b6-a2afb220ed07` | — | Colossal sphinx resting on its platform, the rising sun between its paws. |
| 25 | The Devourer of Hearts | `d1b807fa-6e3c-4d2d-9d5e-9a00f885aa5b` | was "Ammit the Devourer" | Crocodile-headed devourer beside the golden scales. |
| 26 | The World Serpent | `27de51dd-8209-40a4-83d8-619e7c2b90bc` | was "Apep the World Serpent" | The serpent coiled on the black river under the rain of light-spears. |
| 27 | Champion of the Desert | `f0357718-0074-480d-b4ed-8015bc1a10b6` | was "Sekhmet the Flame of War" | **Renamed on instruction**: she is not a goddess — the Red Banner's champion in the desert. Now carries AFTERLIFE (0.71), like the kings. |
| 28 | The Crowned Crocodile | `5089f955-679f-44a4-9b40-f5c33889944e` | was "Sobek of the Great River" | Not a god: the crocodile whom the river towns crown. House of Nobles — "the Great River" is theirs. |
| 29 | The Star Scribe | `33d836e4-23f5-4922-941f-9f9aeec9fd48` | was "Thoth the Star Scribe" | Not a god: the scribe who has written tonight's spells down already. |
| 30 | The Ba-Bird of the West | `f7f49a77-542a-49cd-86bb-c7dbcc4d139a` | — | Human-headed soul-bird over the dusk necropolis (v3: single head). |
| 31 | The Sun Barque of Ra | `0540e531-9a81-4bd9-98b1-6d3deb1d4ec4` | recast | The falcon-headed steersman rides the barque under the star river — the card is the CROSSING, not a god. |
| 32 | The Serpent Gate | `3f5534a8-8566-4469-a064-2f79d02c6014` | was "Wadjet the Serpent Gate"; kind resolved | CSV said "creature/place": she is a CREATURE (bronze gate-idol), the Empire's. |

All ten are brought in and printed (the Ascendant's face reprinted
with the new artwork and text).

## The cards, in full

| # | Card | Faction · Type | Cost | Rarity | Body | Text |
|---|------|----------------|------|--------|------|------|
| 23 | The Pharaoh Ascendant | Empire · Creature — Pharaoh | 5 | rare | 4/4 | Flying. · Afterlife. · Arrival: Your host gets +1/+1 today. |
| 24 | The Sphinx of the Twin Horizons | Empire · Creature — Sphinx | 6 | rare | 5/6 | Fatigue. |
| 25 | The Devourer of Hearts | Dark Legion · Creature — Devourer | 5 | rare | 4/4 | Breach: Deal 2 damage to the enemy castle. |
| 26 | The World Serpent | Dark Legion · Creature — World Serpent | 6 | rare | 9/9 | Indestructible. · Fatigue. |
| 27 | Champion of the Desert | Red Banner · Creature — Champion | 4 | rare | 3/3 | Dual attack. · Afterlife. |
| 28 | The Crowned Crocodile | House of Nobles · Creature — Crocodile | 6 | rare | 4/6 | Afterlife. · Fatigue. · Wounded: Put a +1/+1 counter on me. |
| 29 | The Star Scribe | House of Nobles · Creature — Human | 4 | rare | 2/2 | Arrival: Neutralise the next spell your opponent casts. |
| 30 | The Ba-Bird of the West | Dark Legion · Creature — Bird | 3 | uncommon | 1/2 | Flying. · Once: Return target fallen creature to the board. |
| 31 | The Sun Barque of Ra | Dark Legion · Spell | 6 | rare | — | Your host hits the castle now. |
| 32 | The Serpent Gate | Empire · Creature — Idol | 4 | uncommon | 3/4 | Bodyguard. |

## The decisions, for the record

- **Not one god on a card.** The CSV named Sekhmet, Sobek, Thoth and
  Ra; the set's rule is that no divinity shows itself (card-sets.md
  "Saffron") — and the instruction for this wave was explicit about
  Sekhmet: the Red Banner's champion, called CHAMPION OF THE DESERT.
  The same recast ran down the row: mortals, beasts, an idol, and the
  barque as the crossing itself. The card-set test now asserts no
  Saffron name or type line says "god" or "goddess".
- **Thoth is House of Nobles, not Empire.** The counterspell is that
  faction's tool ("House of Nobles; a spell line or an Arrival only",
  card-script.md); the star scribe writes it down.
- **The Sun Barque is a SPELL, and Dark Legion's.** The CSV realm is
  shadow: the barque sails the Duat's night river. Its effect is the
  charge — the host rides the crossing and hits at once — which is a
  spell line only, rare, and never cheap (6).
- **The Ascendant pays for his wings.** Same guid, new artwork and
  name; Flying for 4/5 → 4/4, the defence the terrace king kept.
- **Creatures are named by epithet, never by personal name.** The
  standing rule from this wave on: a creature's card name describes —
  it does not name an individual. The CSV's myth names (Ammit, Apep,
  Sobek, Thoth, Wadjet, Sekhmet) were the artworks' titles; the cards
  print The Devourer of Hearts, The World Serpent, The Crowned
  Crocodile, The Star Scribe, The Serpent Gate and Champion of the
  Desert. (The one god's name kept is on a SPELL, the Sun Barque of
  Ra — the card is the crossing, and spells are not creatures.)
- **Creatures are never defending** (siege.md rule 1): every
  creature's line works from the attacker's board — the Sphinx and the
  Crowned Crocodile rest (fatigue), the Devourer bites at each breach,
  the Serpent Gate shields the host from the defender's spells
  (bodyguard).
- **AFTERLIFE is the Two Pharaohs'** (card-script.md 0.63 — the
  keyword, the engine's dawn return and the spec landed together): the
  first time each week they die, they stand again at dawn. Each king
  claims the sun's own trick — and the defender's answers stay real: a
  bounce, or killing twice, or a Sunday kill.
