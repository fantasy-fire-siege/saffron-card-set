# Saffron — first cards and their artwork

The set's first eleven cards (packages/db/src/data/own-cards.ts, the
SAFFRON block) and the GUID each artwork lands as
(`card-assets/new/saffron-set/<guid>.webp`, then brought in per
card-print.md "Bringing in the artwork": copy to
`card-assets/art/<guid>.webp`, a PNG copy to
`card-assets/originals/<guid>.png`, reprint with
`card-pipeline render --card <guid>`).

**Model:** `zai/glm-image` — one prompt per call, one image per call.
**Deliver:** 800 × 600 WEBP, opaque, named exactly as given.

The three REGEN candidates carry corrected prompts below. Card 12 of the
review has no entry yet — send its name and it files under a new GUID.

| # | Card | GUID | Review verdict |
|---|------|------|----------------|
| 1 | Harvest of Saffron | `4cb9b91f-b681-4697-8072-197f295feb32` | keep (hands close-up later) |
| 2 | The Scribe of the Great House | `359901c8-f4f7-4505-8709-fd85f6580486` | REGEN — reed pen, no floating glyphs |
| 3 | Canopic Ward | `e95a43db-f250-4846-96fe-046c8dc8269e` | REGEN — four different lids, stone window |
| 4 | Obelisk of Dawn | `5ea72a1e-7b38-4835-8360-87c0d25f75eb` | keep |
| 5 | Nilotic Crocodile | `ba0df579-dccd-477c-8c9d-6555ef3b06bd` | keep |
| 6 | Breath of Ammit | `9f92fbc6-9700-44f3-957a-cd89b5a703a6` | REGEN — corrected prompt below |
| 7 | Ka Replica | `8032a94a-2d70-453b-8b11-97909852eb39` | keep |
| 8 | Chariot Vanguard | `9a1aa19f-f95e-4920-8cec-3439d6b6705c` | keep (single crew acceptable) |
| 9 | Falcon of the Morning | `1366a050-7ae4-43af-8e5b-734f5172f239` | keep |
| 10 | Flood Registers | `6cf79beb-1433-4f0e-9b8e-d2946a334d28` | keep |
| 11 | Barge of the Sun | `7b18600b-db0e-4f3d-97bc-c1a79d354091` | keep |
| 12 | Crocodile of the Fire Ring | `8aea766c-8eb4-42eb-8f88-26094cf00373` | the fire-ring crocodile became CARD 12 — a Gaian rare, 5-cost 4/4, Overrun + Wounded growth |

All twelve are brought in and printed. The accepted-as-is files: the
Scribe (golden swirls kept — "the magic of writing"), Canopic Ward (lid
mix and window accepted), Breath of Ammit (the jackal-headed priest
`ed9a8c4e`, not the composite-devourer brief). The unused file: none —
`8aea766c` is card 12.

## The corrected regen prompts

### The Scribe of the Great House (Empire) — REGEN

```
Hand-painted oil painting, ancient Egyptian fantasy, warm limestone, ochre and deep blue palette. A young scribe sits cross-legged on a woven mat in a cool stone hall, a papyrus scroll spread flat across his kilt, writing on it with a cut reed pen held low in his right hand, a wooden palette with two ink wells resting on the scroll before him; his inkwell is black and red, his expression absorbed. No quill feather, no floating symbols, no glowing marks. One scribe, one scroll, one reed pen, one palette. Natural hands with five fingers. Landscape 4:3, full-bleed. The scribe sits in the upper middle of the picture; the top left corner and the bottom edge are plain stone. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### Canopic Ward (Dark Legion) — REGEN

```
Hand-painted oil painting, ancient Egyptian fantasy, alabaster white, cool gold and tomb-shadow palette. Four canopic jars of white alabaster stand in a row on a stone ledge in a torch-lit tomb, each lid carved as a different head in relief — a human head, an ape head, a jackal head and a falcon head — faint gold leaf still in the carved lines; a single broad shaft of warm light falls across the row from a high stone opening with no bars and no frame. Four jars, four carved lids, one shaft of light. Landscape 4:3, full-bleed. The jars sit in the upper middle of the picture; the top left corner and the bottom edge are plain tomb shadow. No text, no letters, no signature, no border, no card frame, no modern objects.
```

### Breath of Ammit (Dark Legion) — REGEN

```
Hand-painted oil painting, ancient Egyptian fantasy, torch amber, black basalt and bone white palette. In the hall of the scales, a great composite beast crouches beside a giant golden balance: it has the long snout and teeth of a crocodile, the mane and forelegs of a lioness and the heavy hindquarters of a hippopotamus, its head lowered toward a small glowing golden shape on the lower pan — a flickering soul-light shaped like a slow flame; the scale's upper pan holds a single white feather and sits level. No horns, no humanoid face, no jewellery, no burning figure. One beast, one balance, one golden light. Landscape 4:3, full-bleed. The beast and the balance fill the upper middle of the picture; the top left corner and the bottom edge are plain darkness. No text, no letters, no signature, no border, no card frame, no modern objects.
```
