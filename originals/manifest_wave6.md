# Saffron — wave six: the manifest (Saffron 44–57)

Fourteen new cards (`own-cards.ts`, the SAFFRON block, the SIXTH
WAVE): the set's first ENCHANTMENTS (one boon per faction, the shadow
court's first curse), its first EQUIPMENT, two more god-pointing
relics, and six curve fillers. No new mechanics — every text is
vocabulary the script already had.

**The artwork is IN** (the `arcmage_artworks_set5_manifest.csv` — its
name says Arcmage, its guids are this wave's). Brought in and printed
per card-print.md; PRINT_EDITION bumped to 17. Each file is
`card-assets/new/saffron-set/<guid>.webp`, copied to
`card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, and the face reprinted with
`--card`.

**Model:** `zai/glm-image` — one prompt per call, one image per call.
**Delivered:** 800 × 600 WEBP, opaque, named exactly as given.

| # | Card | GUID | Type |
|---|------|------|------|
| 44 | The Ankh of the Morning | `8c4e1437-2899-4903-9f08-dc5d19800f9f` | Enchantment (Empire) |
| 45 | The Second Death | `7fcc1cb8-49a1-4dd5-8f79-609653a34ee4` | Enchantment (Dark Legion) |
| 46 | The Shade of the Sycamore | `d0d25820-cf8f-4418-bbfd-0266f440f2d9` | Enchantment (Gaian) |
| 47 | The Red Brand | `62419bb4-c032-4409-bb2d-c4681880fafc` | Enchantment (Red Banner) |
| 48 | The River's Push | `21217e54-1243-4703-907c-78e4b4180e84` | Enchantment (House of Nobles) |
| 49 | The Khopesh | `dadfad54-3f88-47fd-82af-2ffc9678f906` | Relic — Equipment (Neutral) |
| 50 | The Crook of the Shepherd King | `c73457d8-eb84-4cc7-b3f8-3d3be9580abf` | Relic — Equipment (Neutral) |
| 51 | The Jar of the River | `9f4ae538-b740-4bdd-b3cd-1eb3e10e1ea0` | Relic (Neutral) |
| 52 | The Standard of the Dawn | `fe6e39af-c5c4-457a-a50e-ea6dea1e80df` | Relic (Neutral) |
| 53 | The Diver of the Fords | `2636e121-9d53-441f-93c7-9ce6d9491deb` | Creature — Human (House of Nobles) |
| 54 | The Pool Lion | `34ff1a4d-d8e9-4e1a-a4d3-fe0d36e810bf` | Creature — Lion (Gaian) |
| 55 | The Fire Carrier | `75cc9e74-2f2c-4857-8d80-26a891e1287d` | Creature — Human (Red Banner) |
| 56 | The Wrapping Bearer | `af2d05a8-046a-403f-b1d3-85810ab6ce05` | Creature — Human (Dark Legion) |
| 57 | The Papyrus Clerk | `a9e6ef49-f490-4039-a5cf-3aa5c8ba0662` | Creature — Human (Empire) |

## The cards, in full

| # | Card | Faction · Type | Cost | Rarity | Text |
|---|------|----------------|------|--------|------|
| 44 | The Ankh of the Morning | Empire · Enchantment | 3 | uncommon | Enchanted creature gets +2/+2. · Enchanted creature has flying. |
| 45 | The Second Death | Dark Legion · Enchantment | 5 | uncommon | Enchanted creature gets -2/-2. · Enchanted creature cannot attack. |
| 46 | The Shade of the Sycamore | Gaian · Enchantment | 2 | common | Enchanted creature gets +1/+2. · Enchanted creature has ranged. |
| 47 | The Red Brand | Red Banner · Enchantment | 3 | uncommon | Enchanted creature gets +2/+1. · Enchanted creature has deadly. |
| 48 | The River's Push | House of Nobles · Enchantment | 2 | common | Enchanted creature gets +1/+1. · Enchanted creature has overrun. |
| 49 | The Khopesh | Neutral · Relic — Equipment | 2 | common | Equip: Bearer gets +2/+0. · Bearer has overrun. |
| 50 | The Crook of the Shepherd King | Neutral · Relic — Equipment | 3 | uncommon | Equip: Bearer gets +1/+2. · Bearer has ranged. |
| 51 | The Jar of the River | Neutral · Relic | 2 | common | Sacrifice: Gain 2 mana of the battlefield's faction today. |
| 52 | The Standard of the Dawn | Neutral · Relic | 4 | uncommon | Use: Your opponent's spells cost 1 more today. |
| 53 | The Diver of the Fords | House of Nobles · Creature — Human | 2 | common | 1/3 — Infiltrate. |
| 54 | The Pool Lion | Gaian · Creature — Lion | 3 | common | 2/2 — Wounded: I gain overrun today. |
| 55 | The Fire Carrier | Red Banner · Creature — Human | 1 | common | 1/1 — Charge. |
| 56 | The Wrapping Bearer | Dark Legion · Creature — Human | 3 | common | 2/3 — Fallen: Put a 1/1 Shade token onto your board. |
| 57 | The Papyrus Clerk | Empire · Creature — Human | 2 | common | 1/2 — Arrival: Gain 1 Empire mana today. |

## The artwork prompts

### The Ankh of the Morning — Enchantment (Empire)

File: `8c4e1437-2899-4903-9f08-dc5d19800f9f.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, dawn gold, limestone white and pale blue palette. A polished golden ankh on a long staff stands upright before a temple doorway at sunrise, its loop catching the first light as one bright point; dew and small birds sit on the doorsill below it. One ankh, one doorway. Landscape 4:3, full-bleed. The ankh fills the upper middle of the picture; the top left corner and the bottom edge are plain limestone. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Second Death — Enchantment (Dark Legion)

File: `7fcc1cb8-49a1-4dd5-8f79-609653a34ee4.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, basalt black, ember orange and bone white palette. In a dark judgement hall, a single human heart rests alone in one golden pan of a tall balance, the other pan empty and risen high, and beneath the low pan a stone vessel waits, open; one ember-red thread of light crosses the heart. One balance, one heart, one open vessel. Landscape 4:3, full-bleed. The balance sits in the upper middle of the picture; the top left corner and the bottom edge are plain hall darkness. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Shade of the Sycamore — Enchantment (Gaian)

File: `d0d25820-cf8f-4418-bbfd-0266f440f2d9.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, sycamore green, cool shade blue and sun-bleached sand palette. A lone great sycamore on a sandy rise throws a wide pool of shade in which a sleeping ox and a water jar rest; the sunlit dunes beyond burn white-gold. One tree, one shaded ox, one jar. Landscape 4:3, full-bleed. The tree and shade pool sit in the upper middle of the picture; the top left corner and the bottom edge are plain shaded sand. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Red Brand — Enchantment (Red Banner)

File: `62419bb4-c032-4409-bb2d-c4681880fafc.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, hide brown, brand-ember orange and dusk violet palette. Close over a campfire's embers, a broad weathered hand presses a short iron brand into a leather shield strapped flat on a rock, a small curl of smoke rising from the fresh mark; the brand's face is a simple reed-leaf shape. One hand, one brand, one shield. Natural hands with five fingers. Landscape 4:3, full-bleed. The brand and hand fill the upper middle of the picture; the top left corner and the bottom edge are plain night sand. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The River's Push — Enchantment (House of Nobles)

File: `21217e54-1243-4703-907c-78e4b4180e84.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, deep river green, slate grey and pale foam palette. A heavy reed boat rides the top of a smooth standing wave in a river gorge, its prow lifted and spray sheeting off the current beneath it; the wave's crest leans forward like a shoulder about to shove. One boat, one wave. Landscape 4:3, full-bleed. The wave and prow fill the upper middle of the picture; the top left corner and the bottom edge are plain dark water. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Khopesh — Relic — Equipment (Neutral)

File: `dadfad54-3f88-47fd-82af-2ffc9678f906.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, bronze, flax linen and desert dusk palette. A single bronze khopesh with a crescent edge lies flat on a coarse linen cloth on a wooden chest, its handle wrapped in worn leather strips, the light catching the sharpened curve; beside it a small whetstone and one bronze rivet. One sword, one cloth, one whetstone. Landscape 4:3, full-bleed. The sword sits in the upper middle of the picture; the top left corner and the bottom edge are plain linen shadow. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Crook of the Shepherd King — Relic — Equipment (Neutral)

File: `c73457d8-eb84-4cc7-b3f8-3d3be9580abf.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, warm gold, deep indigo and pale barley palette. A tall gilded crook staff with a ribbed grip stands planted in cracked threshing-floor earth at dusk, a strip of cloth tied at its crook; far behind, a line of tiny sheep crosses a pale field under a rising moon. One crook, one distant flock. Landscape 4:3, full-bleed. The crook fills the upper middle of the picture; the top left corner and the bottom edge are plain threshing earth. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Jar of the River — Relic (Neutral)

File: `9f4ae538-b740-4bdd-b3cd-1eb3e10e1ea0.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, clay red, river turquoise and warm sand palette. A round clay jar sealed with a palm-sized clay plug and a strip of grey-green cloth stands on a sandbank at the water's edge, river water still dripping from its wet base; a single reed boat passes far out on the water behind it. One jar, one sandbank, one far boat. Landscape 4:3, full-bleed. The jar sits in the upper middle of the picture; the top left corner and the bottom edge are plain wet sand. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Standard of the Dawn — Relic (Neutral)

File: `fe6e39af-c5c4-457a-a50e-ea6dea1e80df.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, dawn rose, dark bronze and cool indigo palette. A tall bronze standard with a wide disc finial stands on a stone base at a crossroads before first light, a small hanging bell and cloth streamer on its shaft, the horizon behind it just turning rose; the crossroads' four tracks run out of frame. One standard, one crossroads. Landscape 4:3, full-bleed. The standard fills the upper middle of the picture; the top left corner and the bottom edge are plain pre-dawn ground. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Diver of the Fords — Creature — Human (House of Nobles)

File: `2636e121-9d53-441f-93c7-9ce6d9491deb.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, deep water green, slate and pale skin palette. A lean diver breaks the surface at a shallow river ford, one arm up holding a small cloth bundle clear of the water, his head tipped back for air, rings of ripples spreading; the ford's line of stepping stones passes close behind him. One diver, one ford. Natural hands with five fingers. Landscape 4:3, full-bleed. The diver fills the upper middle of the picture; the top left corner and the bottom edge are plain river water. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Pool Lion — Creature — Lion (Gaian)

File: `34ff1a4d-d8e9-4e1a-a4d3-fe0d36e810bf.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, oasis palm green, pool turquoise and tawny gold palette. A lioness drinks low at a small round pool among date palms, her scarred shoulder catching the low sun, her tail curled; one disturbed bird lifts off the water's far edge. One lioness, one pool, one bird. Landscape 4:3, full-bleed. The lioness fills the upper middle of the picture; the top left corner and the bottom edge are plain shaded sand. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Fire Carrier — Creature — Human (Red Banner)

File: `75cc9e74-2f2c-4857-8d80-26a891e1287d.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, night indigo, ember orange and wind-dark palette. A young runner crosses night sand holding a small woven fire-cage ahead of him at arm's length, its embers streaming bright sparks back along his path; his face is lit from below and set. One runner, one fire-cage. Natural hands with five fingers. Landscape 4:3, full-bleed. The runner fills the upper middle of the picture; the top left corner and the bottom edge are plain night sand. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Wrapping Bearer — Creature — Human (Dark Legion)

File: `af2d05a8-046a-403f-b1d3-85810ab6ce05.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, bone white, tomb amber and deep shadow palette. A quiet embalmer's aide in a plain working kilt walks a tomb corridor carrying a long unfolded roll of linen bandaging over both forearms, her eyes down; a single open doorway behind her shows a bier's corner. One aide, one roll of linen, one doorway. Natural hands with five fingers. Landscape 4:3, full-bleed. The aide fills the upper middle of the picture; the top left corner and the bottom edge are plain corridor stone. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### The Papyrus Clerk — Creature — Human (Empire)

File: `a9e6ef49-f490-4039-a5cf-3aa5c8ba0662.webp`

```
Hand-painted oil painting, ancient Egyptian fantasy, warm limestone, ochre and ink black palette. A narrow-shouldered clerk sits cross-legged on a flat rooftop in late sun, a long papyrus roll unrolled across his lap and over one knee, his cut reed pen lifted mid-mark; a small palette with two ink wells rests on the roll's end and a stack of finished rolls leans against his leg. One clerk, one roll, one palette. Natural hands with five fingers. Landscape 4:3, full-bleed. The clerk fills the upper middle of the picture; the top left corner and the bottom edge are plain rooftop plaster. No text, no letters, no signature, no border, no card frame, no modern objects.
```
