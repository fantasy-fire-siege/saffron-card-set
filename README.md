# Saffron — a card set for Fantasy Fire Siege

Saffron — ancient Egypt under the Two Pharaohs, a set that stands alone: a king of the day, a king of the night, and no god cards.

Every card is data (`cards.json`), artwork (`art/<guid>.webp`) and a
printed face (`print/`) — one folder, self-contained: the game plays it
by being handed the folder (`pnpm vendor:sets` in the game checkout, or
plain copying — docs/feat/set-repos.md).

## Make a card

The tool is [card-pipeline](https://github.com/addiinnocent/card-pipeline):
**a model proposes, the rules reader checks, a person approves.**

```bash
npm install
npm run check     # the whole set through the gate
npm run design -- --card "A New Card" --dry-run
npm run render    # every face, from cards.json + art/
```

A card's rules text is written in the game's card script — the strict
vocabulary the engine executes literally. What is in the vocabulary and
how it reads: the game's `docs/feat/card-script.md`.

## Licence

The card names, rules texts, artwork and printed faces of this set are
CC BY-SA 4.0 — see `LICENSE`, and `ATTRIBUTION.md` for the artist
credits. The pipeline code behind `game.ts` is MIT (card-pipeline,
ffs-rules).
